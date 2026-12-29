# ADR-003: Retry com backoff exponencial (5 retentativas) e Dead Letter Queue em tabela separada

## Status

Aceito

## Contexto

O cliente do webhook pode estar indisponível quando o worker tenta entregar o evento. É preciso decidir por quanto tempo e quantas vezes tentar antes de desistir, e o que fazer com o evento que não pôde ser entregue.

## Decisão

- **Backoff exponencial com 5 tentativas**, nos intervalos 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas (`[09:17] Diego`, decidido em `[09:17] Larissa`). As 5 tentativas são **retentativas depois da entrega inicial**, uma por intervalo (no máximo 6 envios): só assim os cinco intervalos são usados e a soma (14h36min) bate com o "quase 15 horas entre primeira falha e última tentativa" (`[09:17] Diego`); o "retentaria três vezes em 30 minutos" da alternativa de 3 (`[09:16] Diego`) usa "tentativa" no mesmo sentido, e o resumo final (`[09:48] Larissa`: "total 5 tentativas") conta essas mesmas retentativas.
- Se a 5ª retentativa falhar, o evento sai da fila de pendentes (fica com o estado "falhou" da outbox, `[09:08] Diego`) e é registrado numa **tabela separada `webhook_dead_letter`**, com payload, motivo da falha e timestamp (`[09:18] Diego`).
- Reprocessamento é **manual**, via endpoint administrativo `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente (`[09:18] Diego`) — com o mesmo `X-Event-Id`, por ser o mesmo evento ([ADR-005](./ADR-005-garantia-at-least-once-com-x-event-id.md)). O passo a passo está no FDD, seções 4.3 e 4.4.

## Alternativas Consideradas

1. **Retry indefinido com backoff.** Descartada: traz o problema do evento ficar pendurado para sempre se o cliente desapareceu de vez (`[09:15] Diego`).
2. **3 tentativas em vez de 5** (proposta de `[09:16] Bruno`). Descartada como muito agressiva: já houve caso de cliente com indisponibilidade de duas horas em manutenção planejada, e 3 tentativas esgotariam em ~30 minutos, matando o evento antes do cliente voltar (`[09:16] Diego`).
3. **Usar só o estado "failed" da própria outbox como DLQ**, sem tabela separada (opção levantada em `[09:17] Larissa`). Descartada: a tabela separada deixa mais limpa a leitura da outbox principal e fica como evidência para debug e reprocessamento (`[09:18] Diego`).

## Consequências

**Positivas**

- Cobre janelas realistas de indisponibilidade de cliente (até ~15h) sem reter eventos indefinidamente.
- Tabela de DLQ dedicada facilita auditoria, debug e reprocessamento seletivo por evento.
- Marcos considerou aceitável do ponto de vista de negócio: "se um cliente meu cair por 15 horas, ele já tá com problema sério dele" (`[09:17] Marcos`).

**Negativas**

- Um evento legitimamente perdido só cai na DLQ depois de quase 15 horas, o que atrasa a visibilidade operacional do problema.
- Mais uma tabela e mais um endpoint administrativo a proteger, auditar e operar.
