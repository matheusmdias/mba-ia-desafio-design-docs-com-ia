# ADR-007: Ordenação de entrega garantida apenas por order_id, com worker único

## Status

Aceito (limitação conhecida e documentada)

## Contexto

Se o pedido X muda para `PAID`, depois `PROCESSING`, depois `SHIPPED` em sequência rápida, é preciso decidir se — e como — o cliente recebe as notificações na ordem correta (`[09:12] Larissa`).

## Decisão

Com um **único worker ativo** processando a outbox em ordem de `created_at` (ver [ADR-002](./ADR-002-worker-dedicado-em-processo-separado-com-polling.md)), a ordenação de entrega é garantida **implicitamente, por `order_id`**, e apenas enquanto houver um único worker rodando (e nenhum evento do pedido estiver em retry — ver Consequências). Escalonamento para múltiplos workers em paralelo fica fora de escopo desta fase; se vier a ser necessário, exigirá particionamento por `order_id` ou lock pessimista (`[09:12]`–`[09:13] Diego`).

## Alternativas Consideradas

- **Já desenhar particionamento por `order_id` ou locking para múltiplos workers desde agora.** Descartada como prematura: "problema do futuro, não agora" (`[09:13] Diego`) — os clientes nunca pediram garantia de ordenação global, apenas que cada pedido deles reflita a mudança de status corretamente (`[09:14] Marcos`).

## Consequências

**Positivas**

- Implementação simples desde já, sem custo de coordenação distribuída.
- Atende exatamente ao requisito real levantado pelos clientes B2B (ordenação por pedido, não ordenação global).

**Negativas**

- Limitação documentada: não há garantia de ordenação global entre pedidos diferentes, e a garantia por `order_id` deixa de existir automaticamente se a operação escalar para múltiplos workers sem o trabalho adicional de particionamento (`[09:13] Larissa`: "Documentamos como limitação conhecida.").
- A ordem também não resiste a retry: se a entrega de `PAID` falha e o evento espera o backoff ([ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md)), o `PROCESSING` seguinte do mesmo pedido pode ser entregue antes. A reunião não tratou esse caso; o desenho não segura os eventos seguintes do pedido (isso atrasaria todos eles pela janela de retry), e o cliente consegue ordenar pelo `timestamp` e pelos `from_status`/`to_status` do payload (`[09:43] Diego`).
