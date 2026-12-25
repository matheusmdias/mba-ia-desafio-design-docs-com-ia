# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) do projeto, um por arquivo, nomeados no formato `ADR-NNN-titulo-em-kebab-case.md` e escritos numa variante do MADR (Status, Contexto, Decisão, Alternativas Consideradas, Consequências).

| ADR | Decisão | Status |
| --- | --- | --- |
| [ADR-001](./ADR-001-outbox-pattern-no-mysql-existente.md) | Outbox pattern no MySQL existente | Aceito |
| [ADR-002](./ADR-002-worker-dedicado-em-processo-separado-com-polling.md) | Worker dedicado em processo separado, com polling de 2 segundos | Aceito |
| [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md) | Retry com backoff exponencial (5 retentativas) e DLQ em tabela separada | Aceito |
| [ADR-004](./ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h | Aceito |
| [ADR-005](./ADR-005-garantia-at-least-once-com-x-event-id.md) | Entrega at-least-once com deduplicação por `X-Event-Id` | Aceito |
| [ADR-006](./ADR-006-reuso-dos-padroes-existentes-do-projeto.md) | Reuso dos padrões existentes do projeto | Aceito |
| [ADR-007](./ADR-007-ordenacao-por-order-id-com-worker-unico.md) | Ordenação apenas por `order_id`, com worker único | Aceito (limitação conhecida) |
| [ADR-008](./ADR-008-snapshot-do-payload-na-insercao-do-evento.md) | Snapshot do payload na inserção do evento | Aceito |
