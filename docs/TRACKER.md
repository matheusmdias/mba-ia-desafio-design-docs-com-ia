# Tracker de Rastreabilidade

Mapeia cada item registrado no [PRD](./PRD.md), no [RFC](./RFC.md), no [FDD](./FDD.md) e nos [ADRs](./adrs/) à sua origem: na `TRANSCRICAO.md`, pelo timestamp e pelo falante da fala que sustenta o item (`[hh:mm] Nome`); no código-fonte, pelo caminho do arquivo que o sustenta. Quando um item foi discutido por várias pessoas, a linha aponta a fala decisiva; as demais aparecem citadas no próprio documento.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Contexto | Atlas Comercial, MaxDistribuição e Nova Cargo pediram notificação em tempo real; hoje fazem polling em GET /orders, lento e caro | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | docs/PRD.md | Restrição | A Atlas pode migrar para o concorrente se a feature não sair até o fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-03 | docs/PRD.md | Escopo | Webhooks só de saída: os clientes recebem, não enviam | TRANSCRICAO | [09:02] Marcos |
| PRD-CTX-04 | docs/PRD.md | Contexto | O OMS não tem hoje mecanismo de notificação externa, eventos ou filas (nenhuma dependência para isso) | CODIGO | package.json |
| PRD-PUB-01 | docs/PRD.md | Público-alvo | Clientes B2B integrados via API, começando pelos três que fizeram o pedido | TRANSCRICAO | [09:00] Marcos |
| PRD-PUB-02 | docs/PRD.md | Cenário de uso | Cliente inscrito em SHIPPED recebe a notificação quando o pedido muda para esse status | TRANSCRICAO | [09:33] Marcos |
| PRD-PUB-03 | docs/PRD.md | Cenário de uso | Endpoint fora do ar: retentativas com backoff por quase 15 horas antes da DLQ | TRANSCRICAO | [09:17] Diego |
| PRD-PUB-04 | docs/PRD.md | Cenário de uso | Reprocessamento da DLQ feito por ADMIN, não por operador comum | TRANSCRICAO | [09:36] Sofia |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Meta: menos de 10 s entre a mudança de status e a primeira tentativa de entrega | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Meta: 0 mudanças de status sem evento registrado na outbox | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Meta: os 3 clientes solicitantes recebendo webhooks em vez de fazer polling | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Meta: entrega em 3 sprints, com a revisão de segurança incluída | TRANSCRICAO | [09:46] Larissa |
| PRD-OBJ-05 | docs/PRD.md | Restrição | Prazo pedido pela Atlas: fim de novembro | TRANSCRICAO | [09:45] Marcos |
| PRD-SCOPE-IN-01 | docs/PRD.md | Escopo | CRUD de endpoints de webhook com filtro de status por endpoint | TRANSCRICAO | [09:33] Bruno |
| PRD-SCOPE-IN-02 | docs/PRD.md | Escopo | Entrega assíncrona via outbox e worker, com retry e DLQ | TRANSCRICAO | [09:48] Larissa |
| PRD-SCOPE-IN-03 | docs/PRD.md | Escopo | HMAC-SHA256 com secret por endpoint e rotação | TRANSCRICAO | [09:22] Sofia |
| PRD-SCOPE-IN-04 | docs/PRD.md | Escopo | Histórico de entregas consultável pelo cliente (últimas 100) | TRANSCRICAO | [09:34] Marcos |
| PRD-SCOPE-IN-05 | docs/PRD.md | Escopo | Replay manual da DLQ restrito a role ADMIN | TRANSCRICAO | [09:36] Larissa |
| PRD-SCOPE-OUT-01 | docs/PRD.md | Fora de escopo | Aviso por e-mail quando o webhook falha: adiado para a próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-SCOPE-OUT-02 | docs/PRD.md | Fora de escopo | Dashboard visual para o cliente: projeto separado do time de frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-SCOPE-OUT-03 | docs/PRD.md | Fora de escopo | Rate limiting de envio: observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| PRD-SCOPE-OUT-04 | docs/PRD.md | Fora de escopo | Vários workers com garantia de ordenação: problema do futuro | TRANSCRICAO | [09:13] Diego |
| PRD-SCOPE-OUT-05 | docs/PRD.md | Fora de escopo | Arquivamento dos eventos entregues após ~30 dias: fora desta feature | TRANSCRICAO | [09:08] Diego |
| PRD-SCOPE-OUT-06 | docs/PRD.md | Fora de escopo | Endurecer o RBAC do CRUD (hoje qualquer role autenticada): mais pra frente | TRANSCRICAO | [09:37] Sofia |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | POST de cadastro com url e lista de status; secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-RES-01 | docs/PRD.md | Restrição | customerId informado no corpo ou no path, não extraído do JWT | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | PATCH para editar um endpoint de webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | DELETE para remover um endpoint de webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | GET para listar os webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Filtro por status aplicado na inserção na outbox: sem endpoint interessado, nada é inserido | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Histórico das últimas 100 entregas com sucesso/falha, payload, response e tempo de resposta | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Endpoint admin para replay manual de evento da DLQ | TRANSCRICAO | [09:18] Diego |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Rotação de secret via API, com a anterior válida por 24 h em paralelo | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Toda notificação leva X-Signature (HMAC), X-Event-Id e X-Timestamp | TRANSCRICAO | [09:44] Diego |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | At-least-once: o cliente pode receber o mesmo evento duas vezes e precisa estar preparado | TRANSCRICAO | [09:24] Diego |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Cadastro com URL http recusado com erro de validação | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Polling de 2 s atende o requisito de abaixo de 10 s | TRANSCRICAO | [09:09] Diego |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 s por chamada; acima disso é falha e vai para retry | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | 5 retentativas com backoff 1m/5m/30m/2h/12h antes da DLQ | TRANSCRICAO | [09:17] Larissa |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Limite de 64KB por payload; acima disso, erro, sem truncar | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | TLS obrigatório: apenas URLs https | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Worker em processo separado da API para não parar quando ela reinicia | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Replay administrativo registra quem o executou, para auditoria | TRANSCRICAO | [09:36] Sofia |
| PRD-DEC-01 | docs/PRD.md | Trade-off | Outbox no MySQL em vez de fila dedicada: sem infra nova, com tabela e worker a operar | TRANSCRICAO | [09:07] Diego |
| PRD-DEC-02 | docs/PRD.md | Trade-off | At-least-once em vez de exactly-once: simples, mas a deduplicação fica com o cliente | TRANSCRICAO | [09:25] Diego |
| PRD-DEC-03 | docs/PRD.md | Trade-off | 5 retentativas em vez de 3: cobre indisponibilidades de horas sem reter eventos para sempre | TRANSCRICAO | [09:16] Diego |
| PRD-DEC-04 | docs/PRD.md | Trade-off | Secret por endpoint em vez de global: o vazamento de uma não compromete todas | TRANSCRICAO | [09:21] Sofia |
| PRD-DEP-01 | docs/PRD.md | Dependência | changeStatus precisa publicar o evento dentro da transação existente | CODIGO | src/modules/orders/order.service.ts |
| PRD-DEP-02 | docs/PRD.md | Dependência | Reuso de AppError, logger Pino e middleware de erro já existentes | CODIGO | src/shared/errors/app-error.ts |
| PRD-DEP-03 | docs/PRD.md | Dependência | Revisão de segurança da Sofia (HMAC e geração de secret), mínimo de 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-04 | docs/PRD.md | Dependência | Marcos confirma o prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-05 | docs/PRD.md | Dependência | Portal do desenvolvedor documenta em destaque o at-least-once e a deduplicação | TRANSCRICAO | [09:26] Marcos |
| PRD-RISK-01 | docs/PRD.md | Risco | Cliente indisponível por horas (já houve 2 h de manutenção planejada); mitigação: retry, DLQ e replay | TRANSCRICAO | [09:16] Diego |
| PRD-RISK-02 | docs/PRD.md | Risco | Vazamento de secret (já ocorreu em log de cliente); mitigação: secret por endpoint e rotação | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-03 | docs/PRD.md | Risco | Escalar para vários workers perde a garantia de ordenação; mitigação: worker único | TRANSCRICAO | [09:12] Diego |
| PRD-RISK-04 | docs/PRD.md | Risco | Acúmulo de eventos deixando o worker lento; mitigação: índices e arquivamento futuro | TRANSCRICAO | [09:07] Bruno |
| PRD-RISK-05 | docs/PRD.md | Risco | Atraso frente ao prazo, com risco de a Atlas migrar para o concorrente | TRANSCRICAO | [09:00] Marcos |
| PRD-ACEITE-01 | docs/PRD.md | Critério de aceite | Os 3 clientes recebem notificações em menos de 10 s no caso feliz | TRANSCRICAO | [09:02] Marcos |
| PRD-ACEITE-02 | docs/PRD.md | Critério de aceite | Nenhuma mudança de status sem evento: falha na outbox faz rollback | TRANSCRICAO | [09:40] Bruno |
| PRD-ACEITE-03 | docs/PRD.md | Critério de aceite | Um endpoint lento ou fora do ar não trava os demais | TRANSCRICAO | [09:04] Bruno |
| PRD-ACEITE-04 | docs/PRD.md | Critério de aceite | Eventos esgotados ficam na DLQ e são reprocessáveis por endpoint admin | TRANSCRICAO | [09:18] Diego |
| PRD-ACEITE-05 | docs/PRD.md | Critério de aceite | Toda notificação chega assinada e com os headers definidos | TRANSCRICAO | [09:44] Diego |
| PRD-ACEITE-06 | docs/PRD.md | Critério de aceite | Rotação não quebra a validação durante as 24 h de grace period | TRANSCRICAO | [09:21] Sofia |
| PRD-TESTE-01 | docs/PRD.md | Estratégia de teste | Testes de API no estilo dos atuais (Vitest + supertest contra MySQL real) | CODIGO | tests/orders.test.ts |
| PRD-TESTE-02 | docs/PRD.md | Estratégia de teste | Integração com changeStatus: evento na mesma transação e rollback se a outbox falhar | TRANSCRICAO | [09:40] Bruno |
| PRD-TESTE-03 | docs/PRD.md | Estratégia de teste | Testes do worker (headers, HMAC, timeout, backoff, DLQ, replay) no Vitest já configurado | CODIGO | vitest.config.ts |
| PRD-TESTE-04 | docs/PRD.md | Estratégia de teste | Testes ponta a ponta da integração com o order.service | TRANSCRICAO | [09:46] Larissa |
| PRD-TESTE-05 | docs/PRD.md | Estratégia de teste | Revisão de segurança dedicada antes do deploy | TRANSCRICAO | [09:46] Sofia |
| RFC-META-01 | docs/RFC.md | Metadado | Doc de design aberto para revisão; revisores são os participantes da reunião | TRANSCRICAO | [09:50] Larissa |
| RFC-TLDR-01 | docs/RFC.md | Decisão | Resumo: outbox, worker em polling, retry com DLQ, HMAC, at-least-once e reuso de padrões | TRANSCRICAO | [09:48] Larissa |
| RFC-CTX-01 | docs/RFC.md | Contexto | Webhook outbound: só sai da plataforma para os clientes | TRANSCRICAO | [09:03] Sofia |
| RFC-CTX-02 | docs/RFC.md | Contexto | Três clientes B2B fazem polling em GET /orders e pediram notificação em tempo real; a Atlas ameaça migrar | TRANSCRICAO | [09:00] Marcos |
| RFC-PROP-01 | docs/RFC.md | Decisão | Evento inserido na webhook_outbox na mesma transação SQL da mudança de status | TRANSCRICAO | [09:06] Diego |
| RFC-PROP-02 | docs/RFC.md | Decisão | Worker em polling de 2 s, registrado como decisão | TRANSCRICAO | [09:10] Larissa |
| RFC-PROP-03 | docs/RFC.md | Decisão | Retry com 5 retentativas em 1m/5m/30m/2h/12h e DLQ com replay manual | TRANSCRICAO | [09:17] Larissa |
| RFC-PROP-04 | docs/RFC.md | Decisão | CRUD de webhooks (POST, GET, PATCH, DELETE) com escolha de status por endpoint | TRANSCRICAO | [09:33] Bruno |
| RFC-PROP-05 | docs/RFC.md | Decisão | Novo módulo webhooks (pasta a criar em src/modules/) no padrão dos módulos existentes | TRANSCRICAO | [09:27] Bruno |
| RFC-PROP-06 | docs/RFC.md | Decisão | Só entram na outbox os status que algum endpoint do cliente quer receber | TRANSCRICAO | [09:34] Bruno |
| RFC-PROP-07 | docs/RFC.md | Decisão | Payload gravado já renderizado, como snapshot do pedido | TRANSCRICAO | [09:52] Larissa |
| RFC-PROP-08 | docs/RFC.md | Decisão | Entrega at-least-once com deduplicação pelo X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Webhook síncrono na transação: cliente lento travaria a mudança de status de outros pedidos | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams ou similar: exigiria subir mais infraestrutura | TRANSCRICAO | [09:07] Larissa |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger para acordar o worker: MySQL não tem LISTEN/NOTIFY e o polling de 2 s já atende | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Exactly-once: exigiria coordenação dos dois lados; at-least-once resolve 99% dos casos | TRANSCRICAO | [09:25] Diego |
| RFC-OPEN-01 | docs/RFC.md | Questão em aberto | Rate limiting de envio: observar e implementar se virar problema | TRANSCRICAO | [09:39] Diego |
| RFC-OPEN-02 | docs/RFC.md | Questão em aberto | Endurecer a autorização do CRUD de webhooks mais pra frente | TRANSCRICAO | [09:37] Sofia |
| RFC-OPEN-03 | docs/RFC.md | Questão em aberto | Escala com vários workers: particionar por order_id ou lock pessimista, no futuro | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-04 | docs/RFC.md | Questão em aberto | Aviso por e-mail de falhas repetidas: talvez na próxima fase, depois de medir o impacto | TRANSCRICAO | [09:37] Larissa |
| RFC-IMP-01 | docs/RFC.md | Risco | O insert da outbox entra na transação de changeStatus: se falhar, rollback de tudo | TRANSCRICAO | [09:40] Bruno |
| RFC-IMP-02 | docs/RFC.md | Risco | Secret vazada já aconteceu com cliente; mitigada por secret por endpoint e rotação | TRANSCRICAO | [09:22] Diego |
| RFC-IMP-03 | docs/RFC.md | Risco | Acúmulo de eventos entregues; índices em status e created_at, arquivamento futuro | TRANSCRICAO | [09:08] Diego |
| FDD-CTX-01 | docs/FDD.md | Contexto | changeStatus já valida a transição, mexe no estoque, atualiza o status e grava o histórico numa única $transaction | CODIGO | src/modules/orders/order.service.ts |
| FDD-OBJ-01 | docs/FDD.md | Objetivo | Evento persistido de forma atômica com a mudança de status | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-02 | docs/FDD.md | Objetivo | Primeira tentativa em menos de 10 s; o polling de 2 s cabe no orçamento | TRANSCRICAO | [09:09] Diego |
| FDD-OBJ-03 | docs/FDD.md | Objetivo | At-least-once com deduplicação pelo X-Event-Id | TRANSCRICAO | [09:25] Diego |
| FDD-OBJ-04 | docs/FDD.md | Objetivo | Reuso do middleware de erro sem nenhuma alteração | TRANSCRICAO | [09:29] Bruno |
| FDD-SCOPE-OUT-01 | docs/FDD.md | Fora de escopo | E-mail de fallback fora desta fase | TRANSCRICAO | [09:37] Larissa |
| FDD-SCOPE-OUT-02 | docs/FDD.md | Fora de escopo | Dashboard visual: projeto separado do time de frontend | TRANSCRICAO | [09:40] Larissa |
| FDD-SCOPE-OUT-03 | docs/FDD.md | Fora de escopo | Rate limiting: observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| FDD-SCOPE-OUT-04 | docs/FDD.md | Fora de escopo | Vários workers com ordenação: problema do futuro | TRANSCRICAO | [09:13] Diego |
| FDD-SCOPE-OUT-05 | docs/FDD.md | Fora de escopo | Arquivamento após ~30 dias fora desta feature | TRANSCRICAO | [09:08] Diego |
| FDD-SCOPE-OUT-06 | docs/FDD.md | Fora de escopo | Endurecimento do RBAC do CRUD fica para depois | TRANSCRICAO | [09:37] Sofia |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | changeStatus chama publishWebhookEvent(tx, order, from, to) dentro da transação | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Filtro na inserção: sem endpoint inscrito no status, nenhuma linha | TRANSCRICAO | [09:34] Bruno |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Cada evento ganha um UUID ao entrar na outbox, único por evento | TRANSCRICAO | [09:25] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | Falha ao inserir na outbox faz rollback da mudança de status | TRANSCRICAO | [09:40] Bruno |
| FDD-FLUXO-05 | docs/FDD.md | Restrição | PENDING nunca dispara: nenhuma transição leva a ele, e a criação do pedido não passa por changeStatus | CODIGO | src/modules/orders/order.status.ts |
| FDD-FLUXO-06 | docs/FDD.md | Fluxo | No boot, PROCESSING órfão volta a PENDING; reenviar é aceitável porque o cliente deduplica | TRANSCRICAO | [09:24] Diego |
| FDD-FLUXO-07 | docs/FDD.md | Fluxo | Loop de polling a cada 2 s buscando os pendentes mais antigos | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-08 | docs/FDD.md | Fluxo | Lote pequeno de pendentes: processa e marca como entregue | TRANSCRICAO | [09:08] Diego |
| FDD-FLUXO-09 | docs/FDD.md | Fluxo | POST ao cliente com timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| FDD-FLUXO-10 | docs/FDD.md | Fluxo | Falha (timeout, erro de conexão, não-2xx) é registrada e o evento vai para retry | TRANSCRICAO | [09:42] Diego |
| FDD-FLUXO-11 | docs/FDD.md | Decisão | 5 tentativas lidas como retentativas após a entrega inicial: quase 15 h entre a primeira falha e a última tentativa | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-12 | docs/FDD.md | Decisão | Tentativa no sentido de retentativa: com 3, seriam três retentativas em ~30 min | TRANSCRICAO | [09:16] Diego |
| FDD-FLUXO-13 | docs/FDD.md | Fluxo | Tabela de backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| FDD-FLUXO-14 | docs/FDD.md | Fluxo | Esgotadas as retentativas, o evento vai para webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-15 | docs/FDD.md | Fluxo | Replay recoloca o evento na outbox como pendente, com o mesmo event_id e payload | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-16 | docs/FDD.md | Requisito Não Funcional | Replay exige ADMIN e loga quem o executou | TRANSCRICAO | [09:36] Sofia |
| FDD-FLUXO-17 | docs/FDD.md | Restrição | Mudança para o mesmo status e transição inválida lançam erro antes do ponto de publicação | CODIGO | src/modules/orders/order.service.ts |
| FDD-DADOS-01 | docs/FDD.md | Modelo de dados | IDs UUID em todas as tabelas novas, como no resto do projeto | TRANSCRICAO | [09:51] Larissa |
| FDD-DADOS-02 | docs/FDD.md | Modelo de dados | webhook_endpoints guarda url, secret, customer_id e estado ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-03 | docs/FDD.md | Modelo de dados | Secret anterior e sua validade guardadas para o grace period de 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-DADOS-04 | docs/FDD.md | Modelo de dados | statuses: lista dos status que o endpoint quer receber | TRANSCRICAO | [09:33] Marcos |
| FDD-DADOS-05 | docs/FDD.md | Modelo de dados | webhook_outbox com estados pendente, processando, entregue e falhou, e índices em status e created_at | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-06 | docs/FDD.md | Modelo de dados | payload gravado já renderizado (snapshot) | TRANSCRICAO | [09:52] Larissa |
| FDD-DADOS-07 | docs/FDD.md | Modelo de dados | webhook_deliveries com sucesso/falha, payload, response e tempo de resposta | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-08 | docs/FDD.md | Modelo de dados | webhook_dead_letter com payload, motivo da falha e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-09 | docs/FDD.md | Restrição | orderId sem FK: Order apaga filhos em cascata e pedidos CANCELLED podem ser removidos | CODIGO | prisma/schema.prisma |
| FDD-DADOS-10 | docs/FDD.md | Decisão | Cascata das FKs de endpoint proposta, a confirmar na revisão do design com Bruno e Diego | TRANSCRICAO | [09:50] Larissa |
| FDD-DADOS-11 | docs/FDD.md | Integração | Customer ganha a relação inversa webhookEndpoints, exigida pelo Prisma | CODIGO | prisma/schema.prisma |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | Rotas sob /api/v1, com authenticate e o formato de erro do middleware de erro | CODIGO | src/app.ts |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | POST /api/v1/webhooks com url e statuses; secret devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-03 | docs/FDD.md | Restrição | customerId vem no corpo ou na URL, nunca do JWT | TRANSCRICAO | [09:32] Larissa |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | GET /api/v1/webhooks/customers/:customerId lista os webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | page/pageSize na query, no padrão de paginação de GET /orders (listOrdersQuerySchema) | CODIGO | src/modules/orders/order.schemas.ts |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | PATCH /api/v1/webhooks/:id edita url, statuses e active | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | DELETE /api/v1/webhooks/:id remove o endpoint | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | POST /:id/rotate-secret: nova secret e anterior válida por 24 h (dupla assinatura) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-09 | docs/FDD.md | Contrato | GET /:id/deliveries: últimas 100 tentativas com sucesso/falha, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-10 | docs/FDD.md | Contrato | POST /api/v1/admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-11 | docs/FDD.md | Restrição | Replay protegido pelo requireRole já existente | TRANSCRICAO | [09:36] Larissa |
| FDD-CONTRATO-12 | docs/FDD.md | Restrição | CRUD de configuração liberado a qualquer role autenticada, por enquanto | TRANSCRICAO | [09:37] Sofia |
| FDD-CONTRATO-13 | docs/FDD.md | Contrato | Listagem paginada com o paginated existente | CODIGO | src/shared/http/response.ts |
| FDD-CONTRATO-14 | docs/FDD.md | Restrição | Regra https aplicada no service, porque validate() transforma todo ZodError em VALIDATION_ERROR | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-CONTRATO-15 | docs/FDD.md | Restrição | Customer validado antes do insert: violação de FK (P2003) não é tratada e viraria 500 | CODIGO | src/middlewares/error.middleware.ts |
| FDD-CONTRATO-16 | docs/FDD.md | Restrição | A regra https é uma validação em schema Zod | TRANSCRICAO | [09:23] Sofia |
| FDD-HEADER-01 | docs/FDD.md | Contrato | Header Content-Type application/json | TRANSCRICAO | [09:44] Diego |
| FDD-HEADER-02 | docs/FDD.md | Contrato | Header X-Event-Id com o UUID gerado na entrada da outbox | TRANSCRICAO | [09:25] Diego |
| FDD-HEADER-03 | docs/FDD.md | Contrato | Header X-Signature: HMAC-SHA256 sobre o corpo do request | TRANSCRICAO | [09:22] Sofia |
| FDD-HEADER-04 | docs/FDD.md | Contrato | Header X-Timestamp com o momento do envio, para detectar replay attack | TRANSCRICAO | [09:44] Diego |
| FDD-HEADER-05 | docs/FDD.md | Contrato | Header X-Webhook-Id com o id do endpoint cadastrado | TRANSCRICAO | [09:44] Sofia |
| FDD-PAYLOAD-01 | docs/FDD.md | Contrato | Payload JSON com event_id, event_type, timestamp, order_id, order_number, from_status, to_status, customer_id e total_cents | TRANSCRICAO | [09:43] Diego |
| FDD-PAYLOAD-02 | docs/FDD.md | Contrato | Payload mantido enxuto, sem items | TRANSCRICAO | [09:44] Bruno |
| FDD-PAYLOAD-03 | docs/FDD.md | Contrato | Valores do payload vêm do model Order (id, orderNumber, customerId, totalCents) | CODIGO | prisma/schema.prisma |
| FDD-ERRO-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND (404) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Erro | WEBHOOK_CUSTOMER_NOT_FOUND (404), seguindo o prefixo do módulo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-03 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL (400) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-04 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND (404) no replay | TRANSCRICAO | [09:35] Diego |
| FDD-ERRO-05 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT: sem resposta em 10 s, retentável | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-06 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_FAILED: cliente offline ou resposta não-2xx, retentável | TRANSCRICAO | [09:14] Larissa |
| FDD-ERRO-07 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE: não envia e erra em vez de truncar | TRANSCRICAO | [09:23] Sofia |
| FDD-ERRO-08 | docs/FDD.md | Restrição | Os 404 do módulo estendem AppError porque NotFoundError fixa o código NOT_FOUND | CODIGO | src/shared/errors/http-errors.ts |
| FDD-ERRO-09 | docs/FDD.md | Decisão | Prefixo WEBHOOK_ para todos os códigos do módulo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-10 | docs/FDD.md | Decisão | WEBHOOK_SECRET_REQUIRED fora da matriz: a secret é sempre gerada pela plataforma | TRANSCRICAO | [09:31] Marcos |
| FDD-ERRO-11 | docs/FDD.md | Restrição | UNAUTHORIZED e FORBIDDEN continuam vindo dos middlewares compartilhados | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-RESIL-01 | docs/FDD.md | Requisito Não Funcional | Timeout de 10 s por chamada | TRANSCRICAO | [09:42] Diego |
| FDD-RESIL-02 | docs/FDD.md | Requisito Não Funcional | Backoff de 5 retentativas em 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| FDD-RESIL-03 | docs/FDD.md | Restrição | Sem fallback automático por e-mail nesta fase | TRANSCRICAO | [09:37] Larissa |
| FDD-RESIL-04 | docs/FDD.md | Requisito Não Funcional | Limite de 64KB, com erro caso ultrapasse | TRANSCRICAO | [09:24] Larissa |
| FDD-RESIL-05 | docs/FDD.md | Contexto | Nenhum evento deve chegar perto de 64KB | TRANSCRICAO | [09:24] Diego |
| FDD-RESIL-06 | docs/FDD.md | Requisito Não Funcional | Cliente lento não pode travar o processamento dos outros (motivo do assíncrono) | TRANSCRICAO | [09:04] Bruno |
| FDD-RESIL-07 | docs/FDD.md | Resiliência | Shutdown em SIGTERM/SIGINT com prisma.$disconnect, como a API já faz | CODIGO | src/server.ts |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logger Pino já existente, sem ferramenta nova | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Logger com redaction; redactPaths ganha as secrets do webhook | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | Sem biblioteca de métricas ou tracing no projeto: métricas derivadas de logs e consultas | CODIGO | package.json |
| FDD-OBS-04 | docs/FDD.md | Observabilidade | Métrica de latência acompanha a meta de abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-05 | docs/FDD.md | Observabilidade | Tracing por event_id e orderId; o requestId vem do requestLogger | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-06 | docs/FDD.md | Restrição | changeStatus não recebe req.id hoje (só id, input e userId) | CODIGO | src/modules/orders/order.controller.ts |
| FDD-OBS-07 | docs/FDD.md | Requisito Não Funcional | Auditoria: o replay loga quem o executou | TRANSCRICAO | [09:36] Sofia |
| FDD-DEP-01 | docs/FDD.md | Dependência | Tabelas novas entram por migration, com npm run db:migrate | CODIGO | package.json |
| FDD-DEP-02 | docs/FDD.md | Dependência | changeStatus continua sendo o único caminho de mudança de status | CODIGO | src/modules/orders/order.service.ts |
| FDD-DEP-03 | docs/FDD.md | Dependência | Worker no mesmo banco e DATABASE_URL, com PrismaClient próprio por processo | TRANSCRICAO | [09:30] Bruno |
| FDD-DEP-04 | docs/FDD.md | Restrição | env.ts exige JWT_SECRET já no import: o worker carrega o mesmo .env | CODIGO | src/config/env.ts |
| FDD-DEP-05 | docs/FDD.md | Dependência | Sem infraestrutura nova: outbox no MySQL existente | TRANSCRICAO | [09:07] Diego |
| FDD-DEP-06 | docs/FDD.md | Dependência | fetch nativo e node:crypto, disponíveis no Node 20 exigido pelo projeto | CODIGO | package.json |
| FDD-DEP-07 | docs/FDD.md | Restrição | PATCH /orders/:id/status mantém o contrato atual | CODIGO | src/modules/orders/order.routes.ts |
| FDD-INTEG-01 | docs/FDD.md | Integração | changeStatus estendido logo após orderStatusHistory.create | CODIGO | src/modules/orders/order.service.ts |
| FDD-INTEG-02 | docs/FDD.md | Integração | Função pura recebendo o tx, sem injetar repository | TRANSCRICAO | [09:41] Diego |
| FDD-INTEG-03 | docs/FDD.md | Integração | OrderStatus define os valores válidos do filtro | CODIGO | src/modules/orders/order.status.ts |
| FDD-INTEG-04 | docs/FDD.md | Integração | Schemas do módulo no padrão dos schemas de orders | CODIGO | src/modules/orders/order.schemas.ts |
| FDD-INTEG-05 | docs/FDD.md | Integração | Classes Webhook*Error exportadas pelo barrel de erros | CODIGO | src/shared/errors/index.ts |
| FDD-INTEG-06 | docs/FDD.md | Integração | Middleware de erro trata qualquer AppError, sem mudança | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INTEG-07 | docs/FDD.md | Integração | validate() reaproveitado para body, query e params | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INTEG-08 | docs/FDD.md | Integração | requireRole('ADMIN') no replay, como já é usado em user.routes.ts | CODIGO | src/modules/users/user.routes.ts |
| FDD-INTEG-09 | docs/FDD.md | Integração | buildApiRouter monta o router de webhooks e o de replay | CODIGO | src/routes/index.ts |
| FDD-INTEG-10 | docs/FDD.md | Integração | buildControllers instancia repository, service e controller de webhooks | CODIGO | src/app.ts |
| FDD-INTEG-11 | docs/FDD.md | Integração | server.ts como modelo do entry point do worker | CODIGO | src/server.ts |
| FDD-INTEG-12 | docs/FDD.md | Integração | Novo entry point worker.ts (a criar em src/) e script npm run worker, nos moldes do server.ts | TRANSCRICAO | [09:11] Larissa |
| FDD-INTEG-13 | docs/FDD.md | Integração | Worker importa o prisma de database.ts: instância nova por processo | CODIGO | src/config/database.ts |
| FDD-INTEG-14 | docs/FDD.md | Integração | Worker e módulo usam o logger existente | CODIGO | src/shared/logger/index.ts |
| FDD-INTEG-15 | docs/FDD.md | Integração | paginated na listagem de webhooks | CODIGO | src/shared/http/response.ts |
| FDD-INTEG-16 | docs/FDD.md | Integração | Quatro models novos nas convenções atuais do schema | CODIGO | prisma/schema.prisma |
| FDD-INTEG-17 | docs/FDD.md | Integração | Script worker no package.json, análogo a dev e start | CODIGO | package.json |
| FDD-INTEG-18 | docs/FDD.md | Integração | O build atual já compilaria o novo worker.ts de src/ para dist/ | CODIGO | tsconfig.build.json |
| FDD-INTEG-19 | docs/FDD.md | Integração | Limpeza das tabelas webhook_* no setup dos testes e reuso das factories | CODIGO | tests/setup.ts |
| FDD-ACEITE-01 | docs/FDD.md | Critério de aceite | Uma linha de outbox por endpoint elegível; nenhuma sem inscrito | TRANSCRICAO | [09:34] Bruno |
| FDD-ACEITE-02 | docs/FDD.md | Critério de aceite | Falha no insert da outbox reverte a mudança de status | TRANSCRICAO | [09:40] Bruno |
| FDD-ACEITE-03 | docs/FDD.md | Critério de aceite | Reagendamento conforme 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FDD-ACEITE-04 | docs/FDD.md | Critério de aceite | O último envio falho leva o evento à DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-ACEITE-05 | docs/FDD.md | Critério de aceite | Replay só para ADMIN e sempre auditado | TRANSCRICAO | [09:36] Sofia |
| FDD-ACEITE-06 | docs/FDD.md | Critério de aceite | Os 5 headers presentes em toda notificação | TRANSCRICAO | [09:44] Diego |
| FDD-ACEITE-07 | docs/FDD.md | Critério de aceite | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| FDD-ACEITE-08 | docs/FDD.md | Critério de aceite | Corpo acima de 64KB não é enviado | TRANSCRICAO | [09:24] Larissa |
| FDD-ACEITE-09 | docs/FDD.md | Critério de aceite | Evento em PROCESSING de um worker que caiu é reenviado | TRANSCRICAO | [09:24] Diego |
| FDD-RISK-01 | docs/FDD.md | Risco | Worker cai sem ninguém perceber, por rodar fora do processo da API | TRANSCRICAO | [09:11] Diego |
| FDD-RISK-02 | docs/FDD.md | Risco | Secret vazada em log de cliente | TRANSCRICAO | [09:22] Diego |
| FDD-RISK-03 | docs/FDD.md | Risco | Crescimento das tabelas; arquivamento fica para depois | TRANSCRICAO | [09:08] Diego |
| FDD-RISK-04 | docs/FDD.md | Risco | Escalar workers perde a ordenação; particionar ou lock no futuro | TRANSCRICAO | [09:13] Diego |
| FDD-RISK-05 | docs/FDD.md | Risco | Retry pode inverter a ordem de eventos do mesmo pedido | TRANSCRICAO | [09:12] Larissa |
| FDD-RISK-06 | docs/FDD.md | Risco | Endpoint lento atrasa o lote do worker único | TRANSCRICAO | [09:04] Bruno |
| ADR-001 | docs/adrs/ADR-001-outbox-pattern-no-mysql-existente.md | Decisão | Outbox em MySQL, na mesma transação da mudança de status | TRANSCRICAO | [09:08] Larissa |
| ADR-001-CTX-01 | docs/adrs/ADR-001-outbox-pattern-no-mysql-existente.md | Contexto | A transação de mudança de status já é pesada: orders, histórico e estoque | TRANSCRICAO | [09:04] Bruno |
| ADR-001-CTX-02 | docs/adrs/ADR-001-outbox-pattern-no-mysql-existente.md | Contexto | Para os clientes, tempo real é qualquer coisa abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-pattern-no-mysql-existente.md | Alternativa descartada | Envio síncrono: fora de questão | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-pattern-no-mysql-existente.md | Alternativa descartada | Redis Cluster ou fila dedicada: overengineering para um time pequeno | TRANSCRICAO | [09:07] Diego |
| ADR-001-COD-01 | docs/adrs/ADR-001-outbox-pattern-no-mysql-existente.md | Restrição | Transação atual de OrderService.changeStatus em prisma.$transaction, com débito e reposição de stockQuantity | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-CONS-01 | docs/adrs/ADR-001-outbox-pattern-no-mysql-existente.md | Trade-off | Commit garante o evento e rollback o apaga junto: sem inconsistência | TRANSCRICAO | [09:06] Diego |
| ADR-001-CONS-02 | docs/adrs/ADR-001-outbox-pattern-no-mysql-existente.md | Trade-off | Linhas entregues precisarão de arquivamento, fora desta feature | TRANSCRICAO | [09:08] Diego |
| ADR-001-CONS-03 | docs/adrs/ADR-001-outbox-pattern-no-mysql-existente.md | Trade-off | Sem infraestrutura nova: reaproveita o MySQL e o Prisma da aplicação | CODIGO | prisma/schema.prisma |
| ADR-002 | docs/adrs/ADR-002-worker-dedicado-em-processo-separado-com-polling.md | Decisão | Worker em processo separado da API, para não ser perdido quando ela reinicia | TRANSCRICAO | [09:11] Diego |
| ADR-002-DEC-02 | docs/adrs/ADR-002-worker-dedicado-em-processo-separado-com-polling.md | Decisão | Polling a cada 2 s, com até 2 s de latência aceitos | TRANSCRICAO | [09:10] Larissa |
| ADR-002-DEC-03 | docs/adrs/ADR-002-worker-dedicado-em-processo-separado-com-polling.md | Decisão | PrismaClient próprio por processo, mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-dedicado-em-processo-separado-com-polling.md | Alternativa descartada | Trigger do banco para o worker ser mais reativo | TRANSCRICAO | [09:09] Bruno |
| ADR-002-COD-01 | docs/adrs/ADR-002-worker-dedicado-em-processo-separado-com-polling.md | Restrição | Entry point do worker análogo ao server.ts | CODIGO | src/server.ts |
| ADR-002-CONS-01 | docs/adrs/ADR-002-worker-dedicado-em-processo-separado-com-polling.md | Trade-off | Polling de 2 s serve para o requisito de negócio | TRANSCRICAO | [09:10] Marcos |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md | Decisão | 5 retentativas com backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| ADR-003-DEC-02 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md | Decisão | DLQ em tabela separada webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| ADR-003-DEC-03 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md | Decisão | Replay manual via POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| ADR-003-ALT-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md | Alternativa descartada | Retry indefinido: evento pendurado para sempre se o cliente sumir | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md | Alternativa descartada | 3 tentativas, mais agressivo | TRANSCRICAO | [09:16] Bruno |
| ADR-003-ALT-03 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md | Alternativa descartada | Marcar como failed na própria outbox | TRANSCRICAO | [09:17] Larissa |
| ADR-003-CONS-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md | Trade-off | Cliente fora por 15 h já tem um problema sério dele | TRANSCRICAO | [09:17] Marcos |
| ADR-003-CONS-02 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md | Trade-off | Tabela de DLQ separada deixa a outbox limpa e serve de evidência para debug | TRANSCRICAO | [09:18] Diego |
| ADR-003-CONS-03 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md | Trade-off | Janela de quase 15 h entre a primeira falha e a última tentativa | TRANSCRICAO | [09:17] Diego |
| ADR-004 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 sobre o corpo, secret por endpoint, rotação com grace period de 24 h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-CTX-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Contexto | O cliente precisa validar que a requisição veio da plataforma e não foi adulterada | TRANSCRICAO | [09:19] Sofia |
| ADR-004-ALT-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Alternativa descartada | Secret global: se vaza uma, vaza tudo | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CONS-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Motivado por vazamento real de secret em log de cliente | TRANSCRICAO | [09:22] Diego |
| ADR-004-CONS-02 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Revisão de segurança de 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| ADR-004-CONS-03 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Secret antiga válida por 24 h em paralelo obriga a assinar com as duas secrets nesse período | TRANSCRICAO | [09:21] Sofia |
| ADR-005 | docs/adrs/ADR-005-garantia-at-least-once-com-x-event-id.md | Decisão | At-least-once com X-Event-Id para deduplicação no cliente | TRANSCRICAO | [09:26] Larissa |
| ADR-005-CTX-01 | docs/adrs/ADR-005-garantia-at-least-once-com-x-event-id.md | Contexto | O cliente pode receber o mesmo evento duas vezes | TRANSCRICAO | [09:24] Diego |
| ADR-005-ALT-01 | docs/adrs/ADR-005-garantia-at-least-once-com-x-event-id.md | Alternativa descartada | Exactly-once: exigiria coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| ADR-005-CONS-01 | docs/adrs/ADR-005-garantia-at-least-once-com-x-event-id.md | Trade-off | A responsabilidade de deduplicar fica com o cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-005-CONS-02 | docs/adrs/ADR-005-garantia-at-least-once-com-x-event-id.md | Trade-off | O PM documenta o comportamento em destaque no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| ADR-005-CONS-03 | docs/adrs/ADR-005-garantia-at-least-once-com-x-event-id.md | Trade-off | Padrão de mercado, usado por Stripe e GitHub | TRANSCRICAO | [09:25] Diego |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Reuso máximo: AppError, Pino, middleware de erro, módulos, schemas Zod e códigos de erro | TRANSCRICAO | [09:30] Larissa |
| ADR-006-DEC-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Erros no padrão AppError, com códigos prefixados por WEBHOOK_ | TRANSCRICAO | [09:28] Bruno |
| ADR-006-DEC-03 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Logger Pino já existente, sem biblioteca nova | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DEC-04 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Worker com PrismaClient próprio e a mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Alternativa descartada | Estrutura própria para o módulo; o time preferiu seguir o padrão da codebase | TRANSCRICAO | [09:27] Bruno |
| ADR-006-COD-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Restrição | Padrão de módulos montados no router central | CODIGO | src/routes/index.ts |
| ADR-006-COD-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Restrição | AppError com statusCode, errorCode e details | CODIGO | src/shared/errors/app-error.ts |
| ADR-006-CONS-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Trade-off | validate() sempre responde VALIDATION_ERROR, então regras com código WEBHOOK_* vão para o service | CODIGO | src/middlewares/validate.middleware.ts |
| ADR-006-CONS-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Trade-off | O middleware de erro pega os erros do módulo sem mudança | TRANSCRICAO | [09:29] Bruno |
| ADR-006-CONS-03 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Trade-off | NotFoundError fixa o código NOT_FOUND, então os 404 do módulo estendem AppError | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-CONS-04 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Trade-off | Violação de FK (P2003) não é mapeada pelo middleware de erro e vira 500 | CODIGO | src/middlewares/error.middleware.ts |
| ADR-007 | docs/adrs/ADR-007-ordenacao-por-order-id-com-worker-unico.md | Decisão | Ordenação só por order_id e enquanto houver worker único | TRANSCRICAO | [09:13] Larissa |
| ADR-007-CTX-01 | docs/adrs/ADR-007-ordenacao-por-order-id-com-worker-unico.md | Contexto | PAID, PROCESSING e SHIPPED em sequência rápida chegam ao cliente na ordem certa? | TRANSCRICAO | [09:12] Larissa |
| ADR-007-ALT-01 | docs/adrs/ADR-007-ordenacao-por-order-id-com-worker-unico.md | Alternativa descartada | Particionar por order_id ou usar lock pessimista desde já | TRANSCRICAO | [09:13] Diego |
| ADR-007-CONS-01 | docs/adrs/ADR-007-ordenacao-por-order-id-com-worker-unico.md | Trade-off | Os clientes nunca pediram ordenação global | TRANSCRICAO | [09:14] Marcos |
| ADR-007-CONS-02 | docs/adrs/ADR-007-ordenacao-por-order-id-com-worker-unico.md | Trade-off | Retry pode inverter a ordem; o cliente ordena pelo timestamp e por from_status/to_status do payload | TRANSCRICAO | [09:43] Diego |
| ADR-008 | docs/adrs/ADR-008-snapshot-do-payload-na-insercao-do-evento.md | Decisão | Payload renderizado na inserção, refletindo o pedido no momento da mudança | TRANSCRICAO | [09:52] Larissa |
| ADR-008-ALT-01 | docs/adrs/ADR-008-snapshot-do-payload-na-insercao-do-evento.md | Alternativa descartada | Guardar só o order_id e renderizar no envio | TRANSCRICAO | [09:51] Bruno |
| ADR-008-CONS-01 | docs/adrs/ADR-008-snapshot-do-payload-na-insercao-do-evento.md | Decisão | Snapshot na inserção confirmado pelo time | TRANSCRICAO | [09:52] Diego |

## Cobertura

Contagem feita sobre os documentos finais. Conta como **item identificável** cada requisito, objetivo, item de escopo, decisão, alternativa, questão em aberto, risco, dependência, contrato, código de erro, passo de fluxo, elemento do modelo de dados, ponto de integração, critério de aceite e estratégia de teste; nos ADRs, cada afirmação de contexto factual, cada bullet de decisão, cada alternativa e cada consequência.

- **docs/PRD.md:** 67 itens identificáveis, 67 com linha (100%).
- **docs/RFC.md:** 23 itens, 23 com linha (100%).
- **docs/FDD.md:** 120 itens, 120 com linha (100%).
- **docs/adrs/ (8 ADRs):** 73 itens, 61 com linha (84%).
- **Total:** 283 itens, 271 com linha — **96%**, acima do mínimo de 80%.
- **Linhas:** 275, sendo 222 com Fonte = `TRANSCRICAO` (81%), todas no formato `[hh:mm] Nome`, e 53 com Fonte = `CODIGO`, todas com caminho de arquivo existente no repositório. Algumas linhas desdobram um item em duas origens (ex.: `PRD-FR-01` e `PRD-RES-01`), por isso há mais linhas que itens.
- **Sem linha própria (12 itens):** consequências analíticas dos ADRs, que decorrem da própria decisão e não têm fala ou arquivo específico para citar — ADR-001 (tabela e worker a mais para operar), ADR-002 (simples de operar; o processo extra exige deploy e alarme próprios), ADR-003 (o evento só chega à DLQ depois de ~15 h; mais uma tabela e um endpoint a proteger), ADR-004 (mais segredos a armazenar), ADR-005 (cliente que deduplica errado processa duas vezes), ADR-006 (curva de aprendizado menor), ADR-007 (implementação simples, sem coordenação), ADR-008 (worker só lê e envia; linha maior na outbox; snapshot errado não se corrige sozinho).
- **Escolhas de implementação do FDD sem fala correspondente** (nomes de tabelas e campos, formato `sha256=<hex>` do `X-Signature`, `setTimeout` recursivo, `fetch` nativo, cascata das FKs de endpoint) estão rastreadas pela decisão que implementam e ficam sujeitas à revisão do design marcada em `[09:50] Larissa`.
