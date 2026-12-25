# PRD — Sistema de Webhooks de Notificação de Pedidos

## Resumo e Contexto da Feature

O Order Management System hoje não tem nenhum mecanismo de notificação externa de eventos. Clientes B2B que integram com a plataforma descobrem mudanças de status de pedido fazendo polling periódico em `GET /orders`. Esta feature introduz um sistema de **webhooks outbound**: quando o status de um pedido muda, os endpoints de webhook que o cliente cadastrou para aquele status são notificados via HTTP, de forma assíncrona, autenticada e com garantias de entrega. A decisão técnica foi fechada em reunião entre Tech Lead, PM, Engenharia e Segurança (`TRANSCRICAO.md`, `[09:00]`–`[09:53]`).

## Problema e Motivação

Três clientes B2B — Atlas Comercial, MaxDistribuição e Nova Cargo — formalizaram o pedido de notificação em tempo real das mudanças de status de seus pedidos (`[09:00] Marcos`). O polling atual é lento e caro para a integração deles. A Atlas Comercial sinalizou risco real de migrar para um concorrente se a entrega não sair até o fim do trimestre (`[09:00] Marcos`). Para esses clientes, "tempo real" é qualquer coisa abaixo de 10 segundos (`[09:02] Marcos`).

## Público-Alvo e Cenários de Uso

- **Clientes B2B integrados via API** (inicialmente Atlas Comercial, MaxDistribuição, Nova Cargo) que consomem a plataforma programaticamente e precisam reagir a mudanças de status de pedido sem fazer polling.
- **Cenário principal:** o pedido de um cliente muda de `PROCESSING` para `SHIPPED`; o cliente já tinha cadastrado um endpoint de webhook inscrito nesse status; em até ~10 segundos, o sistema do cliente recebe um `POST` autenticado com os dados da mudança.
- **Cenário de falha:** o endpoint do cliente está fora do ar; o sistema tenta novamente com backoff crescente por até ~15 horas antes de desistir e registrar o evento para reprocessamento manual.
- **Cenário administrativo:** um usuário com role `ADMIN` — não um operador comum (`[09:36] Sofia`) — identifica um evento na dead letter queue e o reprocessa manualmente.

## Objetivos e Métricas de Sucesso

| Objetivo | Métrica | Meta | Origem |
| --- | --- | --- | --- |
| Notificar em "tempo real" | Tempo entre a mudança de status e a primeira tentativa de entrega do webhook | **< 10 segundos** no caso feliz; o polling de 2 s do worker consome no máximo 2 s desse orçamento | `[09:02] Marcos`, `[09:09] Diego`, `[09:10] Larissa` |
| Nenhuma mudança de status sem notificação registrada | Mudanças de status com endpoint inscrito e sem evento correspondente na outbox | **0** (o evento nasce na mesma transação da mudança) | `[09:40] Bruno` |
| Tirar os clientes do polling | Clientes que formalizaram o pedido recebendo webhooks em vez de consultar `GET /orders` periodicamente | **3 de 3** (Atlas Comercial, MaxDistribuição, Nova Cargo) | `[09:00] Marcos` |
| Entregar no prazo pedido pela Atlas | Sprints até o deploy, com a revisão de segurança incluída | **3 sprints**, para o fim de novembro | `[09:45] Marcos`, `[09:46] Larissa`, `[09:47] Larissa` |

## Escopo

### Incluso

- CRUD de endpoints de webhook por cliente (cadastro, edição, remoção, listagem), com filtro de quais status de pedido cada endpoint quer receber.
- Entrega assíncrona via outbox + worker dedicado, com retry e dead letter queue.
- Autenticação HMAC-SHA256 por endpoint, com rotação de secret.
- Histórico de entregas consultável pelo cliente (últimas 100).
- Endpoint administrativo de reprocessamento manual de eventos falhos (DLQ), restrito a role `ADMIN`.

### Fora de Escopo

- **Notificação de fallback por e-mail** quando um webhook falha repetidamente — considerado explicitamente e adiado: "Não. Email tá fora de escopo dessa fase. Talvez próxima fase" (`[09:37] Larissa`).
- **Dashboard visual** para o cliente acompanhar seus webhooks pela interface — fica para um projeto separado do time de frontend: "Não, agora não. Só endpoints" (`[09:39]`–`[09:40] Larissa`).
- **Rate limiting de envio** para clientes com alto volume de mudanças de status — ponto levantado e deixado como "observar e decidir depois" (`[09:38]`–`[09:39] Diego/Larissa`).
- **Escalonamento para múltiplos workers** com garantia de ordenação global — tratado como "problema do futuro, não agora" (`[09:13] Diego`).
- **Arquivamento de eventos entregues** após 30 dias — mencionado como necessário, porém fora do escopo desta feature (`[09:08] Diego`).
- **Hardening do RBAC** do CRUD de configuração de webhook (hoje qualquer role autenticada) — sinalizado para revisão futura, sem decisão de prazo (`[09:36]`–`[09:37] Sofia/Marcos`).

## Requisitos Funcionais

1. O cliente autenticado pode cadastrar um novo endpoint de webhook (`POST`), informando `url`, `customerId` e a lista de status de pedido de interesse; a secret é gerada pela plataforma e devolvida na resposta da criação; o `customerId` vai no corpo da requisição, não é extraído do JWT (`[09:31]`–`[09:32] Marcos/Bruno/Larissa`).
2. O cliente autenticado pode editar um endpoint de webhook existente (`PATCH`) (`[09:33] Bruno`).
3. O cliente autenticado pode remover um endpoint de webhook (`DELETE`) (`[09:33] Bruno`).
4. O cliente autenticado pode listar os endpoints de webhook cadastrados de um customer (`GET`) (`[09:33] Bruno`).
5. Cada endpoint de webhook filtra, por lista de status, quais mudanças de pedido deseja receber; a filtragem ocorre no momento da inserção do evento na outbox, não no momento do envio (`[09:33]`–`[09:34] Marcos/Bruno/Diego`).
6. O cliente pode consultar o histórico das últimas 100 entregas de um endpoint de webhook, incluindo sucesso/falha, payload, response e tempo de resposta (`[09:34] Marcos`).
7. Um usuário com role `ADMIN` pode reprocessar manualmente um evento que caiu na dead letter queue, através de um endpoint dedicado (`[09:18]`, `[09:35] Diego/Larissa`).
8. O cliente pode rotacionar a secret de um endpoint de webhook via API; a secret anterior permanece válida por 24 horas em paralelo com a nova (`[09:21] Sofia`).
9. Toda notificação enviada ao cliente é assinada com HMAC-SHA256 e carrega os headers `X-Signature`, `X-Event-Id`, `X-Timestamp` e `X-Webhook-Id` (`[09:20]`, `[09:44]`–`[09:45] Sofia/Diego`).
10. O sistema garante entrega at-least-once; o cliente é responsável por deduplicar eventos repetidos usando o `X-Event-Id` (`[09:24]`–`[09:25] Diego`).
11. O sistema recusa o cadastro de um endpoint de webhook cuja URL não seja `https://` (`[09:23] Sofia`).

## Requisitos Não Funcionais

- **Latência:** primeira tentativa de entrega em menos de 10 segundos após a mudança de status, no caso feliz (`[09:02] Marcos`, `[09:09]`–`[09:10] Diego/Larissa`).
- **Timeout de entrega:** 10 segundos por chamada HTTP ao endpoint do cliente antes de considerar falha (`[09:42] Diego`).
- **Resiliência:** depois de uma entrega que falha, até 5 retentativas com backoff exponencial (1m/5m/30m/2h/12h, quase 15 horas no total) antes de mover o evento para a dead letter queue (`[09:15]`–`[09:17] Diego/Larissa`).
- **Segurança de payload:** tamanho máximo de 64KB por evento; acima disso, o evento não é enviado nem truncado — é tratado como erro (`[09:23]`–`[09:24] Sofia/Diego/Larissa`).
- **Segurança de transporte:** apenas URLs `https://` são aceitas para endpoints de webhook (`[09:23] Sofia`).
- **Isolamento de processo:** o processamento assíncrono roda em um processo separado da API, para não ser interrompido por reinícios da API (`[09:10]`–`[09:11] Diego/Larissa`).
- **Auditabilidade:** toda execução de replay administrativo de DLQ deve registrar o usuário que a executou (`[09:36] Sofia`).

## Decisões e Trade-offs Principais

- Outbox no MySQL existente em vez de fila dedicada — evita nova infraestrutura, ao custo de uma tabela e um worker adicionais para operar (ver [ADR-001](./adrs/ADR-001-outbox-pattern-no-mysql-existente.md)).
- At-least-once em vez de exactly-once — simplicidade de implementação, ao custo de transferir a deduplicação para o cliente (ver [ADR-005](./adrs/ADR-005-garantia-at-least-once-com-x-event-id.md)).
- 5 retentativas (~15h de janela) em vez de 3 (mais agressivo) ou retry indefinido — equilíbrio entre cobrir indisponibilidades reais de cliente e não reter eventos para sempre (ver [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md)).
- Secret por endpoint com rotação, em vez de secret global — reduz o raio de impacto de um vazamento, ao custo de mais segredos para gerenciar (ver [ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md)).
- Detalhamento completo das demais decisões técnicas está registrado nos [ADRs](./adrs/) e no [RFC](./RFC.md).

## Dependências

- `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) precisa ser estendido para publicar o evento de webhook dentro da transação existente.
- Estrutura de módulos, classes de erro (`AppError`), logger Pino e middleware de erro centralizado já existentes (ver [FDD, seção 10](./FDD.md#10-integração-com-o-sistema-existente)).
- Revisão de segurança da Sofia sobre HMAC e geração de secret, com pelo menos 2 dias úteis reservados antes do deploy (`[09:46] Sofia`).
- Confirmação de prazo comercial com a Atlas Comercial, feita pelo Marcos após a reunião (`[09:47] Marcos`).
- Documentação no portal do desenvolvedor, a cargo do Marcos: como integrar via API (`[09:40] Marcos`) e, em destaque, que a entrega é at-least-once e exige deduplicação por `X-Event-Id` do lado do cliente (`[09:26] Marcos`).

## Riscos e Mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Cliente fica indisponível por um período prolongado (já ocorreu: 2h de manutenção planejada) e deixa de receber eventos | Média | Média (evento não entregue automaticamente) | Retry com backoff cobrindo até ~15h + DLQ + replay manual (`[09:16]`–`[09:18] Diego`) |
| Secret de webhook vaza (já ocorreu antes em log de cliente) | Baixa–Média | Alta (compromete autenticidade das notificações daquele cliente) | Secret por endpoint (não global) + rotação com grace period de 24h (`[09:21]`–`[09:22] Sofia/Diego`) |
| Operação escala para múltiplos workers sem trabalho adicional e perde ordenação por pedido | Baixa (curto prazo) | Média (cliente recebe eventos fora de ordem) | Manter single-worker até decisão explícita de particionamento por `order_id` ou lock pessimista (`[09:12]`–`[09:13] Diego`, ver [ADR-007](./adrs/ADR-007-ordenacao-por-order-id-com-worker-unico.md)) |
| Acúmulo de linhas entregues na outbox degrada performance de leitura do worker ao longo do tempo | Média | Baixa no curto prazo | Índices em `status`/`createdAt`; arquivamento após 30 dias planejado para fase futura (`[09:08] Diego`) |
| Entrega atrasa em relação ao prazo da Atlas (fim de novembro) e ela migra para um concorrente (`[09:00] Marcos`, `[09:45] Marcos`) | Média | Alta (perda de cliente) | Escopo enxuto — e-mail, dashboard e rate limiting ficaram de fora (`[09:48] Larissa`) —, estimativa de 3 sprints já com a revisão de segurança (`[09:47] Larissa`) e prazo confirmado com a Atlas (`[09:47] Marcos`) |

## Critérios de Aceitação

- Os 3 clientes que pediram a feature (Atlas Comercial, MaxDistribuição, Nova Cargo) conseguem cadastrar webhooks e recebem notificações de mudança de status em menos de 10 segundos no caso feliz.
- Nenhuma mudança de status é perdida por falha de publicação do evento (rollback atômico garantido).
- Um endpoint indisponível não bloqueia a entrega para os demais endpoints/clientes.
- Eventos não entregues depois das 5 retentativas ficam visíveis na DLQ e são reprocessáveis por um `ADMIN`.
- Toda notificação chega assinada e com os headers definidos no [FDD, seção 5.8](./FDD.md#58-headers-enviados-ao-cliente-em-toda-notificação).
- Rotação de secret não quebra a validação de assinaturas em trânsito durante as 24h de grace period.

## Estratégia de Testes e Validação

- **Testes de API do módulo**, no mesmo estilo dos testes atuais (`tests/orders.test.ts`, `tests/auth.test.ts`: Vitest + supertest contra MySQL real, configurados em `vitest.config.ts`): CRUD de webhooks, recusa de URL sem https e replay negado a `OPERATOR` e permitido a `ADMIN`.
- **Testes de integração com o fluxo de pedidos:** `changeStatus` grava o evento na outbox na mesma transação, só para endpoints inscritos no status, e o rollback acontece quando a inserção na outbox falha (`[09:40] Bruno`).
- **Testes do worker** contra um servidor HTTP falso: headers e assinatura HMAC, timeout de 10 s, sequência de backoff até a 5ª retentativa, ida para a DLQ e replay manual.
- **Testes ponta a ponta** da integração com o `order.service`, previstos na estimativa da Larissa (`[09:46] Larissa`).
- **Revisão de segurança dedicada** pela Sofia sobre HMAC e geração/rotação de secret, com no mínimo 2 dias úteis antes do deploy em produção (`[09:46] Sofia`).
