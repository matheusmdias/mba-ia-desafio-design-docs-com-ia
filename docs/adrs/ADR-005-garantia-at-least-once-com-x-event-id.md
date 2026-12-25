# ADR-005: Garantia de entrega at-least-once via X-Event-Id (não exactly-once)

## Status

Aceito

## Contexto

Com retries (ver [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md)), é possível que o cliente receba o mesmo evento mais de uma vez — por exemplo, se a entrega foi processada pelo cliente mas a resposta não chegou dentro do timeout de 10 s, se o worker caiu depois de enviar e antes de marcar o evento como entregue, ou num replay manual da DLQ. É preciso decidir qual garantia de entrega assumir e como o cliente lida com duplicatas.

## Decisão

Garantir apenas **at-least-once**: o cliente pode receber o mesmo evento mais de uma vez e deve estar preparado para isso. Cada evento carrega um **`X-Event-Id`** (UUID gerado no momento em que o evento entra na outbox) no header do request; o cliente deduplica do lado dele usando esse identificador (`[09:24] Diego`, `[09:25] Diego`; decidido em `[09:26] Larissa`). O `X-Event-Id` é o mesmo em todas as retentativas e no replay manual, porque continua sendo o mesmo evento.

## Alternativas Consideradas

- **Garantia exactly-once.** Descartada: exigiria coordenação entre as duas pontas (nossa plataforma e o sistema do cliente) e complexidade de implementação muito maior para um ganho marginal, já que at-least-once com `X-Event-Id` "resolve 99% dos casos" (`[09:25] Diego`).

## Consequências

**Positivas**

- Simplicidade de implementação, alinhada a padrão de mercado adotado por Stripe e GitHub (`[09:25] Diego`).
- Marcos se compromete a documentar isso de forma destacada no portal do desenvolvedor, reduzindo o risco de surpresa para o cliente (`[09:26] Marcos`).

**Negativas**

- A responsabilidade de deduplicação é transferida para o cliente — Sofia observa explicitamente esse trade-off ("Isso joga responsabilidade pro cliente", `[09:25] Sofia`).
- Um cliente que implemente a deduplicação incorretamente pode processar o mesmo evento de negócio mais de uma vez do lado dele.
