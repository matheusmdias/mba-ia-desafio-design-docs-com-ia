# ADR-001: Outbox Pattern no MySQL existente (em vez de fila dedicada ou envio síncrono)

## Status

Aceito

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) pediram para ser notificados em tempo real quando o status de seus pedidos muda; hoje eles fazem polling em `GET /orders`, o que é lento e caro para eles (`[09:00] Marcos`). Para esses clientes, "tempo real" é qualquer coisa abaixo de 10 segundos (`[09:02] Marcos`).

Era preciso decidir onde e como o disparo do evento de notificação nasce. A transação de `changeStatus` já é pesada: atualiza `orders`, insere em `order_status_history` e mexe no estoque dos produtos do pedido (`[09:04] Bruno`) — no código, `OrderService.changeStatus` faz tudo isso dentro de um único `prisma.$transaction`, debitando ou repondo `stockQuantity` em `products` (`src/modules/orders/order.service.ts`).

## Decisão

Adotar o padrão **Outbox**: dentro da mesma transação SQL que já atualiza status, histórico e estoque em `order.service.ts#changeStatus`, inserir também uma linha em uma nova tabela `webhook_outbox` com o evento a ser notificado. Um worker separado lê essa tabela e realiza as chamadas HTTP de forma assíncrona (`[09:06] Diego`, `[09:08] Larissa`).

## Alternativas Consideradas

1. **Envio HTTP síncrono dentro da transação de `changeStatus`.** Descartada: um cliente lento ou fora do ar bloquearia a mudança de status de outros pedidos, e não há como dar rollback em uma chamada HTTP externa já efetivada (`[09:04] Bruno`, `[09:04] Larissa`).
2. **Fila dedicada (ex.: Redis Streams).** Descartada por overengineering: exigiria subir e operar infraestrutura nova para um time pequeno, quando o MySQL já existente resolve o problema (`[09:07] Diego`, `[09:07] Larissa`).

## Consequências

**Positivas**

- Atomicidade garantida: se a transação principal comita, o evento foi registrado; se sofre rollback, o evento não existe — "não tem inconsistência possível" (`[09:06] Diego`).
- Nenhuma infraestrutura nova é introduzida; reaproveita o MySQL e o Prisma já usados pelo restante da aplicação (`prisma/schema.prisma`).

**Negativas**

- Introduz uma tabela adicional (`webhook_outbox`) e um processo (worker) que precisam ser operados e monitorados.
- Exige estratégia futura de arquivamento das linhas já entregues (definida como fora do escopo desta feature, "depois de 30 dias ou assim") (`[09:08] Diego`).
