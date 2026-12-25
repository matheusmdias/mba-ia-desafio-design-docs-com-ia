# ADR-002: Worker dedicado em processo separado, com polling de 2 segundos

## Status

Aceito

## Contexto

Uma vez decidido o padrão outbox (ver [ADR-001](./ADR-001-outbox-pattern-no-mysql-existente.md)), era preciso decidir como o worker descobre novos eventos pendentes, e onde esse worker roda.

## Decisão

- O worker roda como **processo Node separado** da API, com seu próprio entry point (um `worker.ts` novo em `src/`, análogo ao `src/server.ts` existente) e script `npm run worker`, para não ser perdido em reinícios da API (`[09:11] Diego`, `[09:11] Larissa`).
- O worker conecta ao **mesmo banco**, com o **mesmo `DATABASE_URL`** e a mesma stack (`[09:11] Bruno`, `[09:11] Diego`), mas com **sua própria instância de `PrismaClient`**, porque `PrismaClient` é por processo (`[09:30] Bruno`). Na prática, importar o `prisma` de `src/config/database.ts` num processo separado já produz essa instância nova, já que o módulo a cria quando é carregado.
- A descoberta de eventos é feita por **polling em loop, a cada 2 segundos**, buscando os eventos pendentes mais antigos em lote pequeno (`[09:09] Diego`).

## Alternativas Consideradas

- **Trigger de banco de dados para notificar o processo externo (estilo reativo).** Descartada: MySQL não tem um mecanismo nativo equivalente ao `LISTEN`/`NOTIFY` do Postgres. Um trigger SQL só executa SQL, não notifica um processo externo; avisar o worker exigiria improvisar algo como escrever em arquivo ou bater num endpoint — "fica esquisito" —, e o polling de 2 s já atende o requisito de latência (`[09:09] Diego`, em resposta à proposta de `[09:09] Bruno`).

## Consequências

**Positivas**

- Implementação simples de operar e depurar.
- 2 segundos de polling atende com folga o requisito de latência "abaixo de 10 segundos" definido pelos clientes (`[09:02] Marcos`, `[09:10] Marcos/Larissa`).
- Isolamento de processo evita que um crash ou deploy da API interrompa o processamento de eventos pendentes.

**Negativas**

- Latência mínima de 2 segundos no pior caso, aceita explicitamente pelo time como trade-off (`[09:10] Larissa`: "A latência mínima vai ser 2 segundos no pior caso. Aceitamos.").
- Um processo adicional precisa de seu próprio ciclo de deploy, observabilidade e alarme de saúde (não coberto nesta decisão).
