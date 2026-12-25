# ADR-004: Autenticação HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h

## Status

Aceito

## Contexto

Passamos a expor dados de pedidos para sistemas fora da nossa infraestrutura. O cliente precisa conseguir validar que a requisição veio realmente da nossa plataforma e que o payload não foi adulterado no caminho (`[09:19] Sofia`).

## Decisão

- Assinar o corpo de cada requisição de webhook com **HMAC-SHA256**, enviando a assinatura no header `X-Signature` (`[09:20] Sofia`).
- Cada **endpoint de webhook cadastrado tem sua própria secret**, gerada pela plataforma — não existe secret global compartilhada entre clientes ou endpoints (`[09:21] Sofia`).
- A secret é **rotacionável via API**. Ao rotacionar, a secret antiga permanece válida por **24 horas em paralelo**, para o cliente ter tempo de migrar seus sistemas; depois disso, a secret antiga é invalidada (`[09:21] Sofia`).

## Alternativas Consideradas

- **Secret global única da plataforma**, compartilhada por todos os endpoints/clientes. Descartada: "se vaza uma, vaza tudo" — um único vazamento comprometeria a autenticidade de todos os webhooks de todos os clientes (`[09:21] Sofia`).

## Consequências

**Positivas**

- Blast radius de um vazamento de secret é limitado a um único endpoint/cliente.
- Rotação com grace period evita downtime de validação para o cliente durante a migração.
- Decisão motivada por um incidente real: um cliente já vazou secret em log de aplicação dele antes (`[09:22] Diego`).

**Negativas**

- Mais um segredo sensível a armazenar, proteger e rotacionar por endpoint (multiplica a superfície de gestão de secrets proporcionalmente ao número de endpoints cadastrados).
- Como quem verifica a assinatura é o cliente, "a antiga continua válida por 24 horas" obriga a plataforma a assinar cada envio com as duas secrets durante o grace period, e o endpoint precisa guardar a secret anterior com a sua validade (FDD, seções 4.5 e 5.5).
- Exige revisão de segurança dedicada antes do deploy — Sofia reservou pelo menos dois dias úteis para revisar especificamente HMAC e geração de secret (`[09:46] Sofia`).
