# RFC — Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| Autor | Matheus Dias (com apoio de IA — Claude Code) |
| Status | Em revisão |
| Data | 2026-08-23 |
| Revisores | Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, time de Pedidos), Diego (Eng. Sênior, time de Plataforma), Sofia (Eng. de Segurança) |
| Origem | Reunião técnica de `[09:00]` a `[09:53]` (ver `TRANSCRICAO.md`) |

## TL;DR

Vamos notificar os clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) em menos de 10 segundos quando o status de um pedido muda, eliminando a necessidade de polling em `GET /orders`. A entrega é feita por **outbox pattern no MySQL existente** + **worker dedicado em polling**, com **retry exponencial e DLQ**, autenticada por **HMAC-SHA256** com secret por endpoint, e garantindo **at-least-once** com deduplicação por `X-Event-Id` do lado do cliente. O módulo segue os padrões já estabelecidos na base de código (`src/modules/*`, `AppError`, Pino, middleware de erro).

## Contexto e Problema

Três clientes B2B pediram, na semana anterior à reunião, para serem notificados em tempo real das mudanças de status dos próprios pedidos (`[09:00] Marcos`). Hoje eles fazem polling periódico em `GET /orders`, o que é lento e caro para a integração deles; a Atlas Comercial chegou a sinalizar risco de migrar para um concorrente se isso não for entregue até o fim do trimestre (`[09:00] Marcos`). "Tempo real", para esses clientes, é qualquer coisa abaixo de 10 segundos (`[09:02] Marcos`).

A aplicação (Order Management System em Node.js/TypeScript + Prisma/MySQL) hoje não tem nenhum mecanismo de notificação externa, evento ou fila. O que se propõe é um webhook outbound: os clientes só recebem, não enviam nada para nós (`[09:02] Marcos`, `[09:03] Sofia`).

## Proposta Técnica

A mudança de status de um pedido (`src/modules/orders/order.service.ts#changeStatus`) passa a, dentro da mesma transação que já atualiza `orders`, `order_status_history` e estoque, inserir um evento em uma tabela `webhook_outbox` — se a transação principal falhar, o evento nunca existiu; se ela comita, o evento está garantido (ver [ADR-001](./adrs/ADR-001-outbox-pattern-no-mysql-existente.md)).

Só entram na outbox os eventos de status que algum endpoint ativo do cliente quer receber, e o payload é gravado já renderizado, como snapshot do pedido no momento da transição (ver [ADR-008](./adrs/ADR-008-snapshot-do-payload-na-insercao-do-evento.md)). Um processo separado (novo entry point `worker.ts`, a criar em `src/`), com seu próprio `PrismaClient`, faz polling na `webhook_outbox` a cada 2 segundos, assina o payload gravado com HMAC-SHA256 e o envia ao endpoint de webhook correspondente (ver [ADR-002](./adrs/ADR-002-worker-dedicado-em-processo-separado-com-polling.md) e [ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md)).

Falhas de entrega são retentadas com backoff exponencial (5 retentativas após a entrega inicial, em 1m/5m/30m/2h/12h); esgotadas as retentativas, o evento vai para uma tabela de dead letter, reprocessável manualmente por um endpoint administrativo restrito a `ADMIN` (ver [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md)). A garantia de entrega é at-least-once — o cliente deduplica pelo `X-Event-Id` (ver [ADR-005](./adrs/ADR-005-garantia-at-least-once-com-x-event-id.md)).

O cliente gerencia seus próprios endpoints de webhook via um CRUD autenticado (`POST`/`GET`/`PATCH`/`DELETE` em `/webhooks`), escolhendo por endpoint quais status de pedido quer receber, e consulta o histórico das últimas entregas. Toda a nova funcionalidade é implementada como um novo módulo `webhooks/` dentro de `src/modules/`, seguindo exatamente o padrão dos módulos já existentes — mesma estrutura, mesmas classes de erro (`AppError`), mesmo logger, mesmo middleware de erro (ver [ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)). O detalhamento de contratos, fluxos e códigos de erro fica no [FDD](./FDD.md).

## Alternativas Consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Disparar o webhook de forma **síncrona** dentro da própria transação de `changeStatus` | Um cliente lento ou indisponível bloquearia a mudança de status de outros pedidos, e não é possível fazer rollback de uma chamada HTTP externa já realizada (`[09:04] Bruno`, `[09:04] Larissa`) |
| Usar uma **fila dedicada (ex.: Redis Streams)** em vez de outbox no MySQL | Seria overengineering para o tamanho do time — exigiria subir e operar infraestrutura nova quando o MySQL já existente resolve (`[09:07] Diego/Larissa`) |
| Usar **trigger de banco de dados** para notificar o worker de forma reativa, em vez de polling | MySQL não tem um mecanismo nativo equivalente ao `LISTEN`/`NOTIFY` do Postgres; avisar o worker exigiria improvisar (escrever em arquivo, bater num endpoint — "fica esquisito"), e o polling de 2 s já atende os 10 s exigidos (`[09:09] Diego`) |
| Garantir **exactly-once** em vez de at-least-once | Exigiria coordenação entre as duas pontas e complexidade desproporcional ao ganho, frente a um at-least-once com `X-Event-Id` que já "resolve 99% dos casos" (`[09:25] Diego`) |

## Questões em Aberto

1. **Rate limiting de envio para o cliente.** Se um cliente tiver 50 pedidos mudando de status no mesmo minuto, hoje o worker dispararia 50 chamadas sem controle de taxa. Ficou decidido observar o comportamento em produção e decidir depois se isso vira um problema real (`[09:38]`–`[09:39] Diego/Larissa`).
2. **Hardening de autorização no CRUD de configuração de webhook.** Hoje qualquer role autenticada (não só ADMIN) pode gerenciar os próprios endpoints de webhook; Sofia sinalizou que isso pode ser endurecido mais adiante, sem decisão de quando ou como (`[09:36]`–`[09:37] Sofia/Marcos`).
3. **Escalonamento para múltiplos workers.** O desenho atual assume um único worker ativo para preservar a ordenação por `order_id` (ver [ADR-007](./adrs/ADR-007-ordenacao-por-order-id-com-worker-unico.md)). Se a operação precisar escalar, ainda não há decisão entre particionamento por `order_id` ou lock pessimista — ficou registrado como "problema do futuro" (`[09:13] Diego`).
4. **Aviso ao cliente quando o webhook dele falha repetidamente (ex.: e-mail).** Adiado para uma próxima fase, "depois que a gente medir o impacto" (`[09:37] Larissa`); nesta fase, o caminho de falha termina na DLQ com replay manual.

## Impacto e Riscos

- **Impacto na transação de `changeStatus`:** a transação já é pesada (orders + history + estoque, `[09:04] Bruno`); adicionar um insert de outbox aumenta seu escopo, mas não sua natureza transacional — se o insert do outbox falhar, toda a transação (incluindo a mudança de status) sofre rollback (`[09:40]`–`[09:41] Bruno/Diego`).
- **Risco de secret vazada:** já ocorreu antes com outro cliente (`[09:22] Diego`); mitigado por secret por endpoint + rotação com grace period (ver [ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md)).
- **Risco de acúmulo de eventos entregues** na tabela outbox ao longo do tempo, sem impacto imediato no worker (índices em status e `created_at`), mas exigindo arquivamento futuro fora do escopo desta fase (`[09:08] Diego`).
- Ver riscos com probabilidade/impacto/mitigação detalhados no [PRD](./PRD.md#riscos-e-mitigação).

## Decisões Relacionadas

- [ADR-001 — Outbox Pattern no MySQL existente](./adrs/ADR-001-outbox-pattern-no-mysql-existente.md)
- [ADR-002 — Worker dedicado em processo separado, com polling de 2 segundos](./adrs/ADR-002-worker-dedicado-em-processo-separado-com-polling.md)
- [ADR-003 — Retry com backoff exponencial e Dead Letter Queue em tabela separada](./adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md)
- [ADR-004 — Autenticação HMAC-SHA256 com secret por endpoint](./adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005 — Garantia at-least-once via X-Event-Id](./adrs/ADR-005-garantia-at-least-once-com-x-event-id.md)
- [ADR-006 — Reuso dos padrões existentes do projeto](./adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
- [ADR-007 — Ordenação por order_id com worker único](./adrs/ADR-007-ordenacao-por-order-id-com-worker-unico.md)
- [ADR-008 — Snapshot do payload na inserção do evento](./adrs/ADR-008-snapshot-do-payload-na-insercao-do-evento.md)
