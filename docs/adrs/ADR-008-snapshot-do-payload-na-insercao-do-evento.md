# ADR-008: Snapshot do payload renderizado no momento da inserção do evento

## Status

Aceito

## Contexto

Era preciso decidir se o evento da outbox guarda apenas o `order_id` (renderizando o payload apenas no momento do envio) ou se guarda o payload já renderizado no momento em que é inserido (`[09:51] Bruno`).

## Decisão

O evento da outbox guarda o **payload já renderizado (snapshot) no momento da inserção**, refletindo o estado do pedido exatamente na transição que motivou a notificação (`[09:52] Larissa/Diego/Bruno`).

## Alternativas Consideradas

- **Guardar apenas `order_id` e renderizar o payload just-in-time no envio.** Descartada: como o retry pode se estender por quase 15 horas (ver [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md)), o pedido pode ter mudado de estado novamente antes do envio efetivo, fazendo o evento entregue refletir um estado diferente do que originou a notificação — um "caso esquisito" que o snapshot evita (`[09:52] Larissa`).

## Consequências

**Positivas**

- O payload entregue é fiel ao estado do pedido no momento exato da transição de status, independentemente de quantas vezes o pedido tenha mudado depois ou de quanto tempo o retry tenha levado.
- Simplifica o processamento do worker: ele apenas lê e envia o que já está gravado, sem precisar buscar o estado atual do pedido a cada tentativa.

**Negativas**

- Aumenta o tamanho de cada linha da tabela `webhook_outbox`, já que o payload fica duplicado por evento em vez de ser derivado sob demanda.
- Um campo calculado incorretamente no momento do snapshot não se autocorrige: nem as retentativas nem o replay manual da DLQ consertam o valor, porque ambos reenviam o mesmo snapshot.
