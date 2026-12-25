# ADR-006: Reuso máximo dos padrões arquiteturais existentes do projeto

## Status

Aceito

## Contexto

O projeto já tem convenções estabelecidas: cada domínio é um módulo em `src/modules/<dominio>` com `controller`, `service`, `repository`, `routes` e `schemas` (ver, por exemplo, `src/modules/orders/` e `src/modules/products/`); erros de domínio estendem `AppError` (`src/shared/errors/app-error.ts`) com subclasses como `InsufficientStockError` e `InvalidStatusTransitionError` (`src/shared/errors/http-errors.ts`); há um middleware de erro centralizado (`src/middlewares/error.middleware.ts`) e um logger Pino compartilhado (`src/shared/logger/index.ts`). Era preciso decidir se o módulo de webhooks segue esse padrão ou introduz convenções próprias.

## Decisão

O módulo de webhooks **segue exatamente a mesma estrutura** dos módulos existentes (`[09:27]`–`[09:30] Bruno/Diego/Larissa`):

- Nova pasta `webhooks/` dentro de `src/modules/`, com `controller`, `service`, `repository`, `routes` e `schemas`, no mesmo padrão de `src/modules/orders/` e `src/modules/products/`.
- Erros do domínio herdam de `AppError` (`src/shared/errors/app-error.ts`) e usam o prefixo de código **`WEBHOOK_`** (`[09:28] Bruno`, `[09:29] Larissa` — ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`; a matriz completa está no FDD, seção 6), reaproveitando `src/shared/errors/index.ts` e o `src/middlewares/error.middleware.ts` **sem nenhuma modificação**, já que este último já trata qualquer `AppError` genericamente (`[09:29] Bruno`).
- Logging via o logger Pino já existente em `src/shared/logger/index.ts`; nenhuma biblioteca nova de log é introduzida (`[09:29] Bruno`).
- Validação de entrada via Zod, reaproveitando `src/middlewares/validate.middleware.ts` no mesmo padrão usado por `src/modules/orders/order.schemas.ts` e `src/modules/products/product.schemas.ts`.
- O worker usa o mesmo `src/config/database.ts` e o mesmo `DATABASE_URL` de `src/config/env.ts`; por ser outro processo, ganha um `PrismaClient` próprio — "PrismaClient é por processo" (`[09:30] Bruno`).

## Alternativas Consideradas

- **Criar uma estrutura de pastas ou um padrão de erros próprio para o módulo de webhooks**, dado que ele tem características distintas (worker assíncrono, tabelas de fila). Descartada implicitamente pelo time em favor de consistência total com o restante da base — Larissa resume: "reuso máximo do que já existe" (`[09:30] Larissa`).

## Consequências

**Positivas**

- Curva de aprendizado menor para qualquer desenvolvedor do time, que já conhece o padrão de módulos, erros e validação.
- Zero mudança necessária no middleware de erro genérico ou no logger — reduz risco de regressão nos módulos existentes.

**Negativas**

- As limitações do padrão atual vêm junto, e o FDD precisa contorná-las sem mexer no código compartilhado:
  - `validate()` (`src/middlewares/validate.middleware.ts`) transforma qualquer `ZodError` em `VALIDATION_ERROR`; uma regra que precise sair com código `WEBHOOK_*` (como a de https) tem de ser aplicada no service.
  - `NotFoundError` (`src/shared/errors/http-errors.ts`) fixa o código `NOT_FOUND`; os 404 do módulo estendem `AppError` diretamente.
  - O `error.middleware.ts` só mapeia os erros Prisma `P2002` e `P2025`; uma violação de FK (`P2003`) vira `500`, então o módulo precisa validar referências antes de gravar.
