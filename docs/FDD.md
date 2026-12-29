# FDD — Sistema de Webhooks de Notificação de Pedidos

> Nível: implementação. Para o "porquê" de cada decisão isolada, ver os [ADRs](./adrs/). Para a proposta em nível de arquitetura, ver o [RFC](./RFC.md). Caminhos marcados com **(novo)** ainda não existem: são os arquivos que esta feature cria. Todos os outros caminhos citados existem hoje no código base.

## 1. Contexto e Motivação Técnica

O `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) já executa, dentro de uma única transação Prisma (`this.prisma.$transaction(async (tx) => ...)`), a validação da transição (`canTransition`, em `src/modules/orders/order.status.ts`), o débito/reposição de estoque, a atualização do `status` do pedido e a criação de uma linha em `order_status_history`. O módulo de webhooks se conecta exatamente nesse ponto: precisa registrar um evento de notificação **na mesma transação**, sem chamar sincronamente o cliente externo (ver [ADR-001](./adrs/ADR-001-outbox-pattern-no-mysql-existente.md)).

## 2. Objetivos Técnicos

- Persistir todo evento de mudança de status elegível de forma atômica com a própria mudança: nenhum caso de "status mudou e o evento não foi registrado" (`[09:40] Bruno`).
- Primeira tentativa de entrega em menos de 10 segundos após a mudança de status, no caso feliz (`[09:02] Marcos`); o polling de 2 s consome no máximo 2 s desse orçamento (`[09:09] Diego`).
- Garantir at-least-once com deduplicação no cliente via `X-Event-Id` (`[09:25] Diego`).
- Reaproveitar a infraestrutura de erro, log e validação já existente, sem nenhuma mudança em `src/middlewares/error.middleware.ts` (ver [ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).

## 3. Escopo e Exclusões

**Dentro do escopo:** CRUD de configuração de webhook, filtro de eventos por endpoint, outbox + worker + retry + DLQ, HMAC-SHA256 com rotação de secret, histórico de entregas, replay administrativo de DLQ.

**Fora do escopo desta fase** (explicitamente descartado ou adiado na reunião):

- Notificação de fallback por e-mail quando um webhook falha repetidamente (`[09:37] Larissa`: "Não. Email tá fora de escopo dessa fase.").
- Dashboard visual para o cliente acompanhar seus webhooks — é projeto separado do time de frontend (`[09:39]`–`[09:40] Larissa`).
- Rate limiting de envio para clientes de alto volume — apenas observar e decidir depois (`[09:38]`–`[09:39] Diego/Larissa`).
- Escalonamento para múltiplos workers com ordenação global (`[09:12]`–`[09:13] Diego`).
- Arquivamento de eventos entregues após 30 dias (`[09:08] Diego`).
- Hardening do RBAC do CRUD de configuração de webhook (hoje qualquer role autenticada) (`[09:36]`–`[09:37] Sofia/Marcos`).

## 4. Fluxos Detalhados

### 4.1 Criação do evento na outbox (dentro de `changeStatus`)

1. `OrderService.changeStatus` executa a transação já existente: valida a transição (`canTransition`), debita/repõe estoque, atualiza `orders.status` e insere em `order_status_history`.
2. Imediatamente depois de `tx.orderStatusHistory.create(...)` e **dentro da mesma transação**, o service chama `publishWebhookEvent(tx, order, from, to)` — função exportada pelo novo módulo de webhooks (pasta `webhooks/` a criar dentro de `src/modules/`), que recebe o client da transação corrente em vez de um repository injetado (proposta em `[09:41] Bruno`, aprovada em `[09:41] Diego`).
3. `publishWebhookEvent` busca, via `tx`, os endpoints de webhook ativos do `customerId` do pedido cujo filtro (`statuses`) inclua `to`. Se **nenhum** endpoint estiver inscrito naquele status, **nada é inserido** — o filtro acontece na inserção, para economizar linhas (`[09:34] Bruno`, `[09:34] Diego`).
4. Para cada endpoint elegível, gera um UUID (`event_id`), renderiza o payload (seção 5.9) com o estado do pedido **naquele momento** e insere uma linha em `webhook_outbox` com `status = PENDING`, `attemptCount = 0` e `nextAttemptAt = now()` (snapshot — ver [ADR-008](./adrs/ADR-008-snapshot-do-payload-na-insercao-do-evento.md)). Como há uma linha por endpoint, cada endpoint recebe o seu próprio `event_id`.
5. Se a inserção na outbox falhar, a exceção propaga e toda a transação (incluindo a mudança de status) sofre rollback — "se ficar fora da transação, perde a garantia toda" (`[09:41] Diego`).

O que o código atual já determina sobre este fluxo:

- O status inicial `PENDING` nunca dispara notificação: nenhuma transição leva a `PENDING` (mapa `transitions` em `src/modules/orders/order.status.ts`), e a criação do pedido (`OrderService.create`, que grava o histórico `null → PENDING`) não passa por `changeStatus`, o ponto de integração decidido em `[09:40] Bruno`.
- Mudança para o mesmo status e transições inválidas já lançam erro antes do ponto de publicação, então não geram evento.

### 4.2 Processamento pelo worker

0. Na inicialização, o worker devolve para `PENDING` os eventos que ficaram em `PROCESSING` (processo interrompido no meio de um envio). Com um único worker ativo ([ADR-007](./adrs/ADR-007-ordenacao-por-order-id-com-worker-unico.md)), todo `PROCESSING` encontrado no boot é órfão. É isso que sustenta o at-least-once: o evento pode ser reenviado, e o cliente deduplica pelo `X-Event-Id` ([ADR-005](./adrs/ADR-005-garantia-at-least-once-com-x-event-id.md)).
1. O novo entry point do worker (arquivo `worker.ts`, a criar em `src/`) executa um loop de polling de 2 segundos (`[09:09] Diego`) com `setTimeout` recursivo: o próximo ciclo só é agendado quando o lote atual termina, sem ciclos sobrepostos.
2. A cada ciclo, busca um lote pequeno de eventos com `status = PENDING` e `nextAttemptAt <= now()`, ordenados por `createdAt` (índices em `status` e `createdAt`, `[09:08] Diego`).
3. Para cada evento: marca como `PROCESSING`; confere o tamanho do corpo serializado — acima de 64KB, não envia e o evento vai direto para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE` (seção 7); monta os headers (seção 5.8); assina o corpo em HMAC-SHA256 com a secret vigente do endpoint — e também com a anterior, se ela ainda estiver no grace period de 24h (seção 5.5, [ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md)); e faz o `POST` com timeout de **10 segundos** (`[09:42] Diego`).
4. Sucesso (2xx): marca o evento como `DELIVERED` e grava a tentativa em `webhook_deliveries`, com status HTTP, corpo da resposta e tempo de resposta (`[09:34] Marcos`).
5. Falha (timeout, erro de conexão ou status não-2xx): grava a tentativa em `webhook_deliveries` com o código de erro (`WEBHOOK_DELIVERY_TIMEOUT` ou `WEBHOOK_DELIVERY_FAILED`, seção 6) e segue para o retry (4.3).

### 4.3 Retry com backoff exponencial

Leitura adotada da decisão "5 tentativas, backoff 1m/5m/30m/2h/12h" (`[09:17] Larissa`): são **5 retentativas depois da entrega inicial**, uma para cada intervalo, ou seja, no máximo 6 envios. É a única leitura em que os cinco intervalos são usados e em que a soma (1 + 5 + 30 + 120 + 720 min = 14h36min) bate com o "quase 15 horas entre primeira falha e última tentativa" (`[09:17] Diego`). O "retentaria três vezes em 30 minutos" (`[09:16] Diego`) confirma que, ali, "tentativa" quer dizer retentativa, e o resumo final (`[09:48] Larissa`: "total 5 tentativas") usa a mesma contagem: as 5 retentativas, depois das quais o evento vai para a DLQ.

| Envio | Quando acontece | Se falhar |
| --- | --- | --- |
| 1 (entrega inicial) | primeiro ciclo de polling após o commit (≤ ~2 s) | agenda o envio 2 para +1 min |
| 2 (1ª retentativa) | 1 min após a falha do envio 1 | agenda +5 min |
| 3 (2ª retentativa) | +5 min | agenda +30 min |
| 4 (3ª retentativa) | +30 min | agenda +2 h |
| 5 (4ª retentativa) | +2 h | agenda +12 h |
| 6 (5ª retentativa) | +12 h (≈ 14h36min após a primeira falha) | move para a DLQ (4.4) |

Implementação: `attemptCount` conta os envios já feitos. Ao registrar uma falha, `attemptCount += 1`; se `attemptCount <= 5`, o evento volta para `PENDING` com `nextAttemptAt = now() + BACKOFF[attemptCount - 1]`, onde `BACKOFF = [1m, 5m, 30m, 2h, 12h]`; se `attemptCount == 6`, segue para a DLQ. O polling de 2 s continua, mas um evento em espera simplesmente não é selecionado antes de `nextAttemptAt` (ver [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md)).

### 4.4 Dead Letter Queue e replay manual

1. Esgotadas as retentativas (ou numa falha não retentável, como `WEBHOOK_PAYLOAD_TOO_LARGE`), o evento é marcado como `FAILED` em `webhook_outbox` — o estado "falhou" de `[09:08] Diego` — e sai da leitura de pendentes; uma linha é criada em `webhook_dead_letter` com payload, motivo da falha (código e mensagem do último erro) e timestamp (`[09:18] Diego`).
2. O reprocessamento é manual, via `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, restrito a `role = ADMIN` (`[09:36] Sofia`, `[09:36] Larissa`). O endpoint recoloca o evento na outbox como pendente (`[09:18] Diego`): a linha original volta para `PENDING` com `attemptCount = 0` e `nextAttemptAt = now()`, **mantendo o mesmo `event_id` e o mesmo payload** — é o mesmo evento, e o cliente que já o tiver recebido deduplica ([ADR-005](./adrs/ADR-005-garantia-at-least-once-com-x-event-id.md)). A linha da DLQ é mantida como evidência e marcada com `replayedAt`/`replayedById`, e o replay é logado com o id do ADMIN que o executou, para auditoria (`[09:36] Sofia`).

### 4.5 Modelo de dados (novas tabelas em `prisma/schema.prisma`)

Convenções do schema atual: `id String @id @default(uuid()) @db.Char(36)` (`[09:51] Larissa`: "Tudo é uuid."), `createdAt`/`updatedAt`, `@@index` nas colunas de filtro e `@@map` com nome de tabela em snake_case.

| Model → tabela | Campos | Origem |
| --- | --- | --- |
| `WebhookEndpoint` → `webhook_endpoints` | `id`; `customerId` (FK `customers`, indexado); `url`; `secret`; `previousSecret` e `previousSecretExpiresAt` (anuláveis, para o grace period); `statuses` (`Json`, lista de `OrderStatus`); `active`; `createdAt`; `updatedAt` | `[09:21] Bruno` (url + secret + customer_id + estado ativo), `[09:21] Sofia` (rotação), `[09:33] Marcos` (filtro por status) |
| `WebhookOutboxEvent` → `webhook_outbox` | `id` (é o `event_id` enviado em `X-Event-Id`); `webhookEndpointId` (FK); `orderId` (sem FK, ver nota); `payload` (`Json`, snapshot); `status` (enum `PENDING`, `PROCESSING`, `DELIVERED`, `FAILED`); `attemptCount`; `nextAttemptAt`; `lastError`; `createdAt`; `updatedAt`; índices em (`status`, `nextAttemptAt`) e em `createdAt` | `[09:06] Diego` (tabela de outbox), `[09:08] Diego` (estados e índices), `[09:25] Diego` (UUID por evento), `[09:52] Larissa` (snapshot) |
| `WebhookDelivery` → `webhook_deliveries` | `id`; `outboxEventId` (FK); `webhookEndpointId` (índice com `createdAt`, para o histórico); `attempt`; `success`; `httpStatus`; `responseBody`; `responseTimeMs`; `errorCode`; `createdAt` | `[09:34] Marcos` (sucesso/falha, payload, response, tempo de resposta) |
| `WebhookDeadLetter` → `webhook_dead_letter` | `id`; `outboxEventId` (FK); `webhookEndpointId`; `payload`; `failureReason`; `failedAt`; `replayedAt` e `replayedById` (FK `users`, anuláveis) | `[09:18] Diego` (payload, motivo, timestamp), `[09:36] Sofia` (quem fez o replay) |

Notas de modelagem:

- **`orderId` sem FK.** `Order` usa `onDelete: Cascade` para itens e histórico, e `OrderService.delete` permite apagar pedidos `CANCELLED`. Uma FK em cascata apagaria da outbox a notificação de cancelamento ainda não entregue; como o payload já é snapshot ([ADR-008](./adrs/ADR-008-snapshot-do-payload-na-insercao-do-evento.md)), a outbox não precisa dela.
- **FKs para `webhook_endpoints` com `onDelete: Cascade`.** Com a ação padrão (restrict), um `DELETE /webhooks/:id` de endpoint com histórico violaria a FK (Prisma `P2003`), que o `error.middleware.ts` não trata e viraria `500`. O custo da cascata é perder os eventos pendentes e o histórico do endpoint removido — proposta a confirmar na revisão do design com Bruno e Diego (`[09:50] Larissa`). Desativar (`active = false`) só impede eventos novos (filtro da 4.1); o que já está na fila segue o fluxo normal.
- `Customer` ganha a relação inversa `webhookEndpoints WebhookEndpoint[]`, exigida pelo Prisma.
- `User` ganha a relação inversa `replayedDeadLetters WebhookDeadLetter[]`, do FK `replayedById`, também exigida pelo Prisma.

## 5. Contratos Públicos

Todos os endpoints ficam sob o prefixo `/api/v1`, que `src/app.ts` monta para o `buildApiRouter` de `src/routes/index.ts`, exigem `Authorization: Bearer <JWT>` (`authenticate`, de `src/middlewares/auth.middleware.ts`) e devolvem erros no formato que `src/middlewares/error.middleware.ts` já produz: `{ "error": { "code", "message", "details"? } }`. O CRUD de configuração aceita qualquer role autenticada (`[09:37] Sofia`); o replay exige `ADMIN` (`[09:36] Sofia`). O `customerId` é informado explicitamente no corpo ou na URL — **não** vem do JWT, que autentica o usuário operador, não o cliente B2B (`[09:32] Larissa`).

Erros comuns a todos os endpoints, produzidos pelos middlewares compartilhados sem alteração: `400 VALIDATION_ERROR` (corpo, query ou params fora do schema Zod, via `src/middlewares/validate.middleware.ts`) e `401 UNAUTHORIZED` (token ausente, inválido ou expirado).

### 5.1 `POST /api/v1/webhooks` — cadastrar endpoint de webhook

Request:

```http
POST /api/v1/webhooks
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "customerId": "8f14e45f-ceea-4b76-95a5-2fbcfa9d4c3f",
  "url": "https://atlas-comercial.example.com/hooks/orders",
  "statuses": ["PROCESSING", "SHIPPED", "DELIVERED"]
}
```

Response `201 Created` — a secret é gerada pela plataforma e devolvida na criação (`[09:31] Marcos`); as respostas de listagem e edição não a expõem:

```json
{
  "id": "3b1e6c2a-5d1f-4c8e-9a7b-0f2d4e6a8c10",
  "customerId": "8f14e45f-ceea-4b76-95a5-2fbcfa9d4c3f",
  "url": "https://atlas-comercial.example.com/hooks/orders",
  "statuses": ["PROCESSING", "SHIPPED", "DELIVERED"],
  "secret": "3f9a1c...d27e",
  "active": true,
  "createdAt": "2026-08-23T12:00:00.000Z"
}
```

Status codes: `201`; `400 WEBHOOK_INVALID_URL` (URL não é `https://`); `400 VALIDATION_ERROR` (ex.: `statuses` vazio ou com valor fora de `OrderStatus`); `401 UNAUTHORIZED`; `404 WEBHOOK_CUSTOMER_NOT_FOUND`.

Validação: o schema do corpo em `webhook.schemas.ts` **(novo)** segue `src/modules/orders/order.schemas.ts` — `customerId: z.string().uuid()`, `statuses: z.array(z.nativeEnum(OrderStatus)).min(1)`, `url: z.string().url()`. A regra "só https" é um schema Zod do módulo (`[09:23] Sofia`), mas aplicado pelo service, que lança `WebhookInvalidUrlError`: o `validate()` converte qualquer `ZodError` em `ValidationError`, de código fixo `VALIDATION_ERROR`, então, se a regra ficasse no schema do corpo, o código do módulo nunca chegaria ao cliente. O service também confere se o customer existe antes do insert, pela razão da nota de FK da seção 4.5 (`P2003` viraria `500`).

### 5.2 `GET /api/v1/webhooks/customers/:customerId` — listar endpoints de um customer

Request:

```http
GET /api/v1/webhooks/customers/8f14e45f-ceea-4b76-95a5-2fbcfa9d4c3f?page=1&pageSize=20
Authorization: Bearer <jwt>
```

O `customerId` vai no path, como decidido em `[09:32] Larissa` ("no body ou no path", nunca do JWT); um `GET` não leva corpo. `page`/`pageSize` vão na query, no mesmo padrão de paginação de `GET /orders` (`listOrdersQuerySchema`, em `src/modules/orders/order.schemas.ts`).

Response `200 OK` (paginação de `paginated`, em `src/shared/http/response.ts`, a mesma de `orders`, `products` e `customers`):

```json
{
  "data": [
    {
      "id": "3b1e6c2a-5d1f-4c8e-9a7b-0f2d4e6a8c10",
      "customerId": "8f14e45f-ceea-4b76-95a5-2fbcfa9d4c3f",
      "url": "https://atlas-comercial.example.com/hooks/orders",
      "statuses": ["PROCESSING", "SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-08-23T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

Status codes: `200`; `400 VALIDATION_ERROR` (`customerId` do path não-UUID ou `page`/`pageSize` inválidos); `401 UNAUTHORIZED`.

### 5.3 `PATCH /api/v1/webhooks/:id` — editar endpoint

Request (campos editáveis: `url`, `statuses` e `active`, todos opcionais, no padrão `createCustomerSchema.partial()` de `src/modules/customers/customer.schemas.ts`; a secret não muda por aqui, só pela rotação da seção 5.5):

```http
PATCH /api/v1/webhooks/3b1e6c2a-5d1f-4c8e-9a7b-0f2d4e6a8c10
Authorization: Bearer <jwt>
Content-Type: application/json

{ "statuses": ["SHIPPED", "DELIVERED"], "active": true }
```

Response `200 OK`:

```json
{
  "id": "3b1e6c2a-5d1f-4c8e-9a7b-0f2d4e6a8c10",
  "customerId": "8f14e45f-ceea-4b76-95a5-2fbcfa9d4c3f",
  "url": "https://atlas-comercial.example.com/hooks/orders",
  "statuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-08-23T12:00:00.000Z",
  "updatedAt": "2026-08-23T15:30:00.000Z"
}
```

Status codes: `200`; `400 WEBHOOK_INVALID_URL` (se `url` vier sem https); `400 VALIDATION_ERROR`; `401 UNAUTHORIZED`; `404 WEBHOOK_NOT_FOUND`.

### 5.4 `DELETE /api/v1/webhooks/:id` — remover endpoint

Request:

```http
DELETE /api/v1/webhooks/3b1e6c2a-5d1f-4c8e-9a7b-0f2d4e6a8c10
Authorization: Bearer <jwt>
```

Response `204 No Content`, sem corpo. Status codes: `204`; `401 UNAUTHORIZED`; `404 WEBHOOK_NOT_FOUND`.

### 5.5 `POST /api/v1/webhooks/:id/rotate-secret` — rotacionar secret

Request (sem corpo):

```http
POST /api/v1/webhooks/3b1e6c2a-5d1f-4c8e-9a7b-0f2d4e6a8c10/rotate-secret
Authorization: Bearer <jwt>
```

Response `200 OK`:

```json
{
  "id": "3b1e6c2a-5d1f-4c8e-9a7b-0f2d4e6a8c10",
  "secret": "9a20b4...c4f1",
  "previousSecretValidUntil": "2026-08-24T12:00:00.000Z"
}
```

Status codes: `200`; `401 UNAUTHORIZED`; `404 WEBHOOK_NOT_FOUND`.

Semântica: a nova secret passa a assinar todos os envios imediatamente, e a anterior continua válida por 24 horas em paralelo (`[09:21] Sofia`). Como quem verifica a assinatura é o cliente, "continuar válida" significa que, até `previousSecretValidUntil`, o worker envia em `X-Signature` duas assinaturas — com a secret nova e com a anterior (5.8) —, e o cliente que ainda não migrou continua validando normalmente. Depois disso, só a nova. O modelo guarda uma única secret anterior (4.5): uma nova rotação dentro do grace period descarta a mais antiga.

### 5.6 `GET /api/v1/webhooks/:id/deliveries` — histórico de entregas

Request:

```http
GET /api/v1/webhooks/3b1e6c2a-5d1f-4c8e-9a7b-0f2d4e6a8c10/deliveries
Authorization: Bearer <jwt>
```

Response `200 OK` — as últimas 100 tentativas de envio para aquele endpoint, da mais recente para a mais antiga, com sucesso/falha, payload, resposta e tempo de resposta (`[09:34] Marcos`). O corte é fixo em 100, sem paginação:

```json
{
  "data": [
    {
      "id": "a7c3e9d2-1b4f-4e6a-8c0d-2f5b7a9c1e3d",
      "eventId": "c4a1e5c0-7d2b-4f8e-a1c3-5e7d9b2f4a6c",
      "attempt": 1,
      "success": true,
      "httpStatus": 200,
      "responseTimeMs": 184,
      "responseBody": "{\"received\":true}",
      "errorCode": null,
      "payload": { "event_id": "c4a1e5c0-7d2b-4f8e-a1c3-5e7d9b2f4a6c", "event_type": "order.status_changed", "to_status": "SHIPPED" },
      "createdAt": "2026-08-23T12:00:02.100Z"
    },
    {
      "id": "b81d4f6a-3c5e-4a7b-9d1f-6e8a0c2b4d5f",
      "eventId": "d91b2c4e-6f8a-4b1d-9e3c-7a5f1d3b8e2a",
      "attempt": 6,
      "success": false,
      "httpStatus": null,
      "responseTimeMs": null,
      "responseBody": null,
      "errorCode": "WEBHOOK_DELIVERY_TIMEOUT",
      "payload": { "event_id": "d91b2c4e-6f8a-4b1d-9e3c-7a5f1d3b8e2a", "event_type": "order.status_changed", "to_status": "DELIVERED" },
      "createdAt": "2026-08-24T02:36:02.000Z"
    }
  ]
}
```

(`payload` aparece abreviado; na resposta real é o snapshot completo da seção 5.9.)

Status codes: `200`; `401 UNAUTHORIZED`; `404 WEBHOOK_NOT_FOUND`.

### 5.7 `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — replay manual de DLQ (ADMIN)

Request (sem corpo):

```http
POST /api/v1/admin/webhooks/dead-letter/5e0f8a2c-4b6d-4e1f-a3c5-7d9b1f3e5a7c/replay
Authorization: Bearer <jwt de um usuário ADMIN>
```

Protegido por `authenticate` + `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`), reaproveitados sem modificação (`[09:36] Larissa`).

Response `202 Accepted` — o evento volta para a fila e a entrega acontece de forma assíncrona, no worker:

```json
{
  "deadLetterId": "5e0f8a2c-4b6d-4e1f-a3c5-7d9b1f3e5a7c",
  "eventId": "d91b2c4e-6f8a-4b1d-9e3c-7a5f1d3b8e2a",
  "status": "PENDING",
  "replayedBy": "<id do usuário ADMIN>",
  "replayedAt": "2026-08-24T09:00:00.000Z"
}
```

Status codes: `202`; `401 UNAUTHORIZED`; `403 FORBIDDEN` (role diferente de `ADMIN`, `ForbiddenError` lançado pelo `requireRole`); `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`.

### 5.8 Headers enviados ao cliente em toda notificação

| Header | Conteúdo | Origem |
| --- | --- | --- |
| `Content-Type` | `application/json` | `[09:44] Diego` |
| `X-Event-Id` | UUID do evento, gerado na inserção na outbox; é o mesmo em retentativas e replays | `[09:25] Diego` |
| `X-Signature` | `sha256=<hex>`: HMAC-SHA256 do corpo exato enviado, com a secret do endpoint; durante o grace period de uma rotação, duas assinaturas separadas por vírgula, a da secret nova primeiro | `[09:20] Sofia`, `[09:22] Sofia` |
| `X-Timestamp` | momento do envio, em ISO 8601 (permite ao cliente detectar replay attack) | `[09:44] Diego` |
| `X-Webhook-Id` | id do endpoint de webhook cadastrado que originou o envio | `[09:44] Sofia`, `[09:45] Diego` |

### 5.9 Payload do evento

```json
{
  "event_id": "c4a1e5c0-7d2b-4f8e-a1c3-5e7d9b2f4a6c",
  "event_type": "order.status_changed",
  "timestamp": "2026-08-23T12:00:00.000Z",
  "order_id": "e2f3a4b5-c6d7-4e8f-9a0b-1c2d3e4f5a6b",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "8f14e45f-ceea-4b76-95a5-2fbcfa9d4c3f",
  "total_cents": 15990
}
```

Deliberadamente enxuto — não inclui `items`; se o cliente quiser o detalhe completo, consulta `GET /orders/:id` (`[09:43] Diego`, `[09:44] Bruno`). `timestamp` é o momento da mudança de status, fixado no snapshot; `X-Timestamp` é o momento de cada envio. Os valores vêm do pedido (`id`, `orderNumber`, `customerId`, `totalCents` em `prisma/schema.prisma`), nos nomes em snake_case definidos na reunião.

## 6. Matriz de Erros (prefixo `WEBHOOK_`)

As classes de erro de API ficam em `src/shared/errors/http-errors.ts` e são exportadas por `src/shared/errors/index.ts`, no mesmo padrão de `InvalidStatusTransitionError extends ConflictError` e `InsufficientStockError extends UnprocessableEntityError`. Os erros 404 estendem `AppError` diretamente, porque `NotFoundError` fixa o código `NOT_FOUND` no construtor e não aceita código customizado.

| Código | HTTP | Onde | Quando ocorre | Implementação / tratamento | Origem |
| --- | --- | --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | API | `:id` de webhook inexistente | `WebhookNotFoundError extends AppError` | `[09:28] Bruno` |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | API | `customerId` do cadastro não existe | `WebhookCustomerNotFoundError extends AppError` | `[09:32] Larissa` (customer no corpo), `[09:29] Larissa` (prefixo) |
| `WEBHOOK_INVALID_URL` | 400 | API | `url` não é `https://` (POST ou PATCH) | `WebhookInvalidUrlError extends BadRequestError` | `[09:28] Bruno`, `[09:23] Sofia` |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | API | `:id` do replay não existe em `webhook_dead_letter` | `WebhookDeadLetterNotFoundError extends AppError` | `[09:35] Diego` (endpoint de replay) |
| `WEBHOOK_DELIVERY_TIMEOUT` | — | worker | endpoint não respondeu em 10 s | gravado em `webhook_deliveries`; retentável (4.3) | `[09:42] Diego` |
| `WEBHOOK_DELIVERY_FAILED` | — | worker | resposta não-2xx ou erro de conexão (cliente fora do ar) | gravado em `webhook_deliveries`; retentável (4.3) | `[09:14] Larissa`, `[09:15] Diego` |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | — | worker | corpo serializado acima de 64KB: não envia e não trunca | falha não retentável: vai direto para a DLQ | `[09:23] Sofia`, `[09:24] Larissa` |

Notas:

- Os erros de API chegam ao cliente pelo `error.middleware.ts` sem alteração, porque ele já serializa qualquer `AppError` por `statusCode`, `errorCode` e `details`. Os erros de worker não são respostas HTTP: viram `errorCode` em `webhook_deliveries` e `failureReason` em `webhook_dead_letter`, e são logados.
- Erros gerados pelos middlewares compartilhados mantêm os códigos atuais (`VALIDATION_ERROR`, `UNAUTHORIZED`, `FORBIDDEN`): trocá-los exigiria alterar `validate.middleware.ts` e `auth.middleware.ts`, o que a decisão de reuso evita (`[09:29] Bruno`).
- `WEBHOOK_SECRET_REQUIRED`, citado como exemplo em `[09:28] Bruno`, não entra na matriz: a secret é sempre gerada pela plataforma (`[09:31] Marcos`), então não há operação desta fase em que o cliente precise fornecê-la. Códigos que surgirem na implementação seguem o prefixo `WEBHOOK_` (`[09:29] Larissa`).

## 7. Estratégias de Resiliência

- **Timeout:** 10 s por chamada HTTP do worker (`[09:42] Diego`); estourou, é falha retentável (`WEBHOOK_DELIVERY_TIMEOUT`).
- **Retry:** backoff exponencial com 5 retentativas, 1m/5m/30m/2h/12h, até ~14h36min após a primeira falha (seção 4.3 e [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md)).
- **Fallback:** esgotado o retry, DLQ + replay manual (seção 4.4); não há fallback automático (ex.: e-mail) nesta fase (`[09:37] Larissa`).
- **Limite de payload:** 64KB, conferido pelo worker antes do envio; acima disso, não envia nem trunca — falha não retentável, direto para a DLQ (`[09:23] Sofia`, `[09:24] Larissa`). Na prática não deve disparar, porque o payload é enxuto, sem `items` (`[09:24] Diego`).
- **Isolamento entre clientes:** uma falha só reagenda o próprio evento (`nextAttemptAt`), e o worker segue para o restante do lote; um endpoint fora do ar não trava a fila nem a mudança de status de outros pedidos, que é o motivo do envio assíncrono (`[09:04] Bruno`). Limite: como o worker único envia em sequência, um endpoint que estoura o timeout atrasa em até 10 s os eventos seguintes do mesmo lote (ver seção 12).
- **Recuperação de queda:** eventos `PROCESSING` órfãos voltam para `PENDING` no boot do worker (4.2, passo 0). No `SIGTERM`/`SIGINT`, o worker para de agendar ciclos, termina o envio em andamento e chama `prisma.$disconnect()`, como `src/server.ts` já faz no shutdown da API.

## 8. Observabilidade

A reunião decidiu não introduzir ferramenta nova (`[09:29] Bruno`), e o projeto não tem biblioteca de métricas nem de tracing (ver `package.json`). Por isso as três frentes se apoiam no logger Pino e no próprio banco:

- **Logs:** o `logger` de `src/shared/logger/index.ts` (JSON com `service`, `env` e timestamp ISO), com um `logger.child({ component: 'webhook-worker' })` no worker para separar suas linhas das da API. Eventos estruturados: `webhook_delivery_attempt` (`eventId`, `orderId`, `webhookEndpointId`, `attempt`, `success`, `httpStatus`, `responseTimeMs`, `errorCode`), `webhook_dead_lettered` e `webhook_replayed` (com o `userId` do ADMIN). A lista `redactPaths` ganha as chaves de secret do webhook (`*.secret`, `*.previousSecret`), no mesmo esquema de `*.password` e `*.token`.
- **Métricas:** derivadas, sem stack nova — (a) dos logs estruturados acima: entregas por resultado e por `errorCode`, distribuição de `responseTimeMs`; (b) de consultas às tabelas novas: profundidade da fila (`PENDING` em `webhook_outbox`), idade do `PENDING` mais antigo, tamanho da `webhook_dead_letter`; (c) da diferença entre o `createdAt` do evento e o da primeira tentativa em `webhook_deliveries`, que é a métrica do objetivo de "abaixo de 10 segundos" (`[09:02] Marcos`).
- **Tracing:** por IDs de correlação nos logs. O `event_id` funciona como trace id do evento: aparece em cada tentativa logada, em `webhook_deliveries` e `webhook_dead_letter`, e chega ao cliente em `X-Event-Id`, que ele pode informar ao suporte. A ponte com a requisição de origem é o `orderId`: o log `http_request` do `requestLogger` (`src/middlewares/request-logger.middleware.ts`) registra `requestId`, método e path (`/api/v1/orders/:id/status`), e os logs do worker registram `orderId` + `eventId`. Gravar o `requestId` na outbox exigiria levar `req.id` até `changeStatus`, que hoje recebe só `id`, `input` e `userId` — fica como melhoria opcional, fora desta fase.
- **Auditoria:** toda execução de `POST /api/v1/admin/webhooks/dead-letter/:id/replay` loga o usuário ADMIN que a executou e grava `replayedById` na DLQ (`[09:36] Sofia`).

## 9. Dependências e Compatibilidade

- Depende do schema atual de `Order` e `Customer` (`prisma/schema.prisma`) para montar o payload e validar o `customerId`; as tabelas novas entram por uma migration gerada com `npm run db:migrate` (`prisma migrate dev`, script já existente no `package.json`).
- Depende de `OrderService.changeStatus` continuar sendo o único caminho de mudança de status (`src/modules/orders/order.service.ts`) — se surgir outro, ele também precisa chamar `publishWebhookEvent`.
- O worker usa o mesmo banco e o mesmo `DATABASE_URL` (`src/config/env.ts`), com um `PrismaClient` próprio por ser outro processo (`[09:11] Bruno`, `[09:30] Bruno`). Ao importar `src/config/database.ts`, ele herda a validação de ambiente de `src/config/env.ts`, que exige também `JWT_SECRET`, mesmo sem o worker usar JWT — por isso o script do worker carrega o mesmo `.env` da API (`--env-file=.env`, como `dev` e `start`).
- Nenhuma infraestrutura nova (sem Redis, sem fila externa — [ADR-001](./adrs/ADR-001-outbox-pattern-no-mysql-existente.md)) e nenhuma dependência npm nova: o worker pode usar o `fetch` nativo do Node 20 (`"engines": { "node": ">=20" }` no `package.json`) com `AbortSignal.timeout(10_000)` para o timeout, e `node:crypto` para o HMAC.
- Compatibilidade: nenhuma rota existente muda de contrato; `PATCH /api/v1/orders/:id/status` mantém request e response e só ganha o insert na outbox dentro da transação.

## 10. Integração com o Sistema Existente

- **`src/modules/orders/order.service.ts`** — o método `changeStatus` é estendido: imediatamente após `tx.orderStatusHistory.create(...)`, dentro da mesma `$transaction`, passa a chamar `publishWebhookEvent(tx, order, from, to)`. `order` é o registro lido no início da transação (`tx.order.findUnique`, ainda com o status anterior) e `from`/`to` são as variáveis que o método já calcula; os campos usados no payload (`id`, `orderNumber`, `customerId`, `totalCents`) não mudam com a transição. Nenhuma outra parte do método muda, e o construtor de `OrderService` continua igual: a função é importada, não injetada (`[09:41] Diego`: "Não precisa injetar repository inteiro").
- **`src/modules/orders/order.status.ts`** — define os valores válidos do filtro (`statuses` aceita `OrderStatus`); como nenhuma transição leva a `PENDING`, inscrever-se nele não produz eventos (4.1).
- **`src/modules/orders/order.schemas.ts`** — modelo para `webhook.schemas.ts` **(novo)**: `z.nativeEnum(OrderStatus)` para `statuses`, `z.string().uuid()` para ids e o esquema de paginação de `listOrdersQuerySchema` na listagem.
- **`src/shared/errors/http-errors.ts` e `src/shared/errors/index.ts`** — recebem as classes `Webhook*Error` da seção 6, no padrão de `InvalidStatusTransitionError`/`InsufficientStockError`: estendem `BadRequestError`, que aceita código customizado, ou, nos 404, `AppError` direto, porque `NotFoundError` fixa o código `NOT_FOUND` (`[09:28] Bruno`, `[09:29] Larissa`).
- **`src/middlewares/error.middleware.ts`** — reaproveitado sem alteração: já trata qualquer `AppError` genericamente, via `err.statusCode`/`err.errorCode`/`err.details` (`[09:29] Bruno`). Único cuidado: ele mapeia só os erros Prisma `P2002` e `P2025`, então uma violação de FK (`P2003`) cairia no `500` genérico — daí a checagem explícita do customer (5.1) e a cascata das FKs de endpoint (4.5).
- **`src/middlewares/validate.middleware.ts`** — reaproveitado sem alteração para body, query e params das rotas novas; como converte qualquer `ZodError` em `VALIDATION_ERROR`, a regra https é aplicada no service para sair com `WEBHOOK_INVALID_URL` (5.1).
- **`src/middlewares/auth.middleware.ts`** — `authenticate` em todas as rotas do módulo (CRUD liberado a qualquer role autenticada, `[09:37] Sofia`) e `requireRole('ADMIN')` no replay, exatamente como já é usado em `src/modules/users/user.routes.ts` (`[09:36] Larissa`).
- **`src/routes/index.ts`** — o tipo `Controllers` ganha `webhooks`, e `buildApiRouter` monta `buildWebhookRouter(controllers.webhooks)` em `/webhooks` e o router de replay em `/admin/webhooks/dead-letter`, no padrão dos routers de `auth`, `users`, `customers`, `products` e `orders`.
- **`src/app.ts`** — `buildControllers` instancia `WebhookRepository`, `WebhookService` e `WebhookController` com o mesmo `prisma` recebido, como já faz com `OrderRepository`/`OrderService`/`OrderController`.
- **`src/server.ts`** — modelo do novo entry point do worker (arquivo `worker.ts`, a criar em `src/`), como sugerido em `[09:11] Larissa`: mesma estrutura de `bootstrap()` com `logger.fatal` em caso de falha e o mesmo tratamento de `SIGINT`/`SIGTERM` com `prisma.$disconnect()`.
- **`src/config/database.ts`** — o worker importa o `prisma` exportado por este arquivo. Como a instância é criada quando o módulo é carregado, num processo Node separado ela já é uma instância nova, com conexões próprias: é o "PrismaClient separado, mesma DATABASE_URL" de `[09:30] Bruno`. Chamar `createPrismaClient()` à parte não é necessário e criaria um segundo client no mesmo processo.
- **`src/shared/logger/index.ts`** — worker e módulo usam o `logger` já configurado; `redactPaths` ganha as chaves de secret do webhook (seção 8, `[09:29] Bruno`).
- **`src/shared/http/response.ts`** — `paginated`/`PaginatedResponse` na listagem de webhooks (5.2).
- **`prisma/schema.prisma`** — recebe os 4 models da seção 4.5 nas convenções atuais (`@id @default(uuid()) @db.Char(36)`, `@@index`, `@@map` em snake_case — `[09:51] Larissa`), além das relações inversas em `Customer` e `User`.
- **`package.json`** — novo script `worker`, análogo a `dev`/`start`, para o `npm run worker` de `[09:11] Larissa`: `tsx --env-file=.env` apontando para o novo `worker.ts` em desenvolvimento e `node --env-file=.env` apontando para o `worker.js` compilado depois do `build` (o `tsconfig.build.json` já compila todo `src/**/*.ts` para `dist/`).
- **`tests/setup.ts` e `tests/helpers/factories.ts`** — os testes de integração atuais limpam as tabelas no `beforeEach`, em ordem de FK; as tabelas `webhook_*` precisam entrar nessa limpeza antes de `customers`, e as factories existentes (`createTestUser({ role: 'ADMIN' })`, `createTestCustomer`) servem aos testes do módulo. Este pacote é só documental e não altera `tests/`: isso fica para a implementação.

## 11. Critérios de Aceite Técnicos

- Uma mudança de status com pelo menos um endpoint ativo inscrito no `toStatus` gera exatamente uma linha nova em `webhook_outbox` por endpoint elegível, dentro da mesma transação de `changeStatus`; sem endpoint inscrito, nenhuma linha.
- Se o insert na outbox falhar, a mudança de status inteira sofre rollback: `orders`, `order_status_history` e estoque ficam como estavam.
- Um endpoint que responde não-2xx ou não responde em 10 s é reagendado conforme a tabela da seção 4.3 (+1m, +5m, +30m, +2h, +12h).
- Se o 6º envio (5ª retentativa) falhar, o evento fica `FAILED` na outbox, aparece em `webhook_dead_letter` e sai da leitura de pendentes.
- `POST /api/v1/admin/webhooks/dead-letter/:id/replay` responde `403` para `OPERATOR`; para `ADMIN`, reenfileira o evento com o mesmo `event_id` e loga quem executou.
- Toda notificação contém os 5 headers da seção 5.8, e `X-Signature` confere com o HMAC-SHA256 do corpo pela secret vigente — e também pela anterior nas 24 h seguintes a uma rotação, nunca depois.
- Cadastro ou edição com URL `http://` retorna `400 WEBHOOK_INVALID_URL`.
- Um corpo acima de 64KB não é enviado e vai para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`.
- Um evento deixado em `PROCESSING` por uma queda do worker é reenviado depois do restart.

## 12. Riscos e Mitigação

| Risco | Mitigação |
| --- | --- |
| Falha silenciosa do worker (o processo cai e ninguém percebe) | Métricas de profundidade da fila e de idade do `PENDING` mais antigo (seção 8), com alarme operacional a configurar |
| Secret vazada em log do lado do cliente (já ocorreu, `[09:22] Diego`) | Secret por endpoint + rotação com grace period de 24h ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md)); do nosso lado, secret fora dos logs via `redactPaths` |
| Crescimento contínuo de `webhook_outbox` e `webhook_deliveries` | Índices em `status`/`createdAt`; arquivamento dos entregues fica para fase futura (`[09:08] Diego`) |
| Perda de ordenação por pedido se o worker escalar para várias instâncias | Limitação conhecida ([ADR-007](./adrs/ADR-007-ordenacao-por-order-id-com-worker-unico.md)); manter worker único até decidir entre particionar por `order_id` ou lock pessimista (`[09:13] Diego`) |
| Entrega fora de ordem por retry: enquanto um evento espera o backoff, um evento posterior do mesmo pedido pode ser entregue antes | Documentado no [ADR-007](./adrs/ADR-007-ordenacao-por-order-id-com-worker-unico.md); o payload traz `from_status`, `to_status` e `timestamp` da transição, o que permite ao cliente descartar uma transição mais antiga que a última aplicada |
| Endpoint lento atrasa o lote do worker único (até 10 s por evento) e pode estourar a meta de 10 s de outros clientes | Lote pequeno (`[09:08] Diego`) e backoff, que tira o endpoint problemático da frente já após a primeira falha; acompanhar pela métrica de latência (seção 8). Controle de envio por cliente é a questão de rate limiting deixada em aberto (`[09:39] Diego`) |
