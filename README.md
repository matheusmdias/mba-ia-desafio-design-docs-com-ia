# Sistema de Webhooks de Notificação de Pedidos — Design Docs

> O enunciado original deste desafio (MBA Full Cycle — "Da Reunião ao Documento: Design Docs Gerados por IA") está no README do [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o Desafio

Este repositório é a entrega do desafio "Da Reunião ao Documento": transformar a transcrição literal de uma reunião técnica (`TRANSCRICAO.md`) em um pacote completo de design docs para uma feature real — um sistema de webhooks outbound de notificação de mudança de status de pedidos — em nível acionável para o time de engenharia começar a implementação.

A restrição central do desafio não é escrever bonito, é **rastreabilidade**: nada podia entrar em PRD, RFC, FDD, ADR ou Tracker sem uma origem identificável na transcrição (timestamp + falante) ou no código-fonte da aplicação existente (caminho de arquivo real). O trabalho, portanto, foi menos "gerar documentação" e mais "minerar decisões, requisitos e restrições de uma conversa de ~55 minutos e de uma base de código Node.js/TypeScript, e organizá-los na altura certa em cada documento".

## Ferramentas de IA Utilizadas

- **Claude Code** — única ferramenta usada, de ponta a ponta, executando diretamente no terminal com acesso de leitura ao repositório clonado.
  - **Na produção (modelo Claude Sonnet 5):** fazer o fork e clone do repositório base; ler a transcrição completa e os arquivos-fonte relevantes; extrair e classificar decisões, requisitos e restrições; redigir os 8 ADRs, o RFC, o FDD, o PRD e o Tracker; e executar passos de verificação mecânica (grep) contra o próprio repositório para caçar alucinações antes da entrega.
  - **Na revisão final de conformidade (modelo Claude Opus 5.5):** auditar a entrega critério a critério, com scripts Python descartáveis que conferem cada `[hh:mm] Nome` do tracker e dos documentos contra a transcrição e cada caminho citado contra o repositório, e corrigir o que não passou (item 4 de "Iterações e Ajustes").

## Workflow Adotado

Segui a ordem sugerida no enunciado, porque ela reflete uma dependência real entre os documentos — cada um se apoia no anterior:

1. **Fork e setup.** Fork do repositório base para a conta do GitHub e clone local.
2. **Contextualização.** Leitura integral de `TRANSCRICAO.md` e dos arquivos de código relevantes (`order.service.ts`, `order.status.ts`, `schema.prisma`, middlewares de erro/auth/validação, um módulo completo de exemplo — `products` — para entender o padrão controller/service/repository/routes/schemas).
3. **ADRs primeiro.** As 6 decisões arquiteturais centrais da reunião (outbox, worker/polling, retry+DLQ, HMAC, at-least-once, reuso de padrões) mais 2 decisões secundárias fechadas (ordenação por `order_id`, snapshot do payload) foram extraídas e viraram 8 ADRs — o esqueleto de tudo que vem depois.
4. **RFC.** Consolidação da proposta em nível de arquitetura, referenciando os ADRs já escritos, com as alternativas descartadas e as questões deixadas em aberto na reunião.
5. **FDD.** Detalhamento de implementação em cima das decisões já fechadas — fluxos, contratos HTTP, matriz de erros `WEBHOOK_*`, e a seção obrigatória de integração com o código existente.
6. **PRD.** Escrito por último entre os grandes documentos, como consolidação em nível de produto do que já estava decidido em ADRs/RFC/FDD.
7. **Tracker.** Montado depois dos quatro documentos anteriores, varrendo cada um deles e atribuindo um ID + fonte a cada item identificável.
8. **Verificação mecânica.** Antes de considerar a entrega pronta, rodei checagens automatizadas (grep) contra o próprio repositório: todo caminho de arquivo citado como código *existente* precisa de fato existir; nenhum item explicitamente descartado/adiado na reunião podia aparecer fora da seção "fora de escopo"/"questões em aberto"; todos os links entre RFC/PRD/FDD e ADRs precisavam resolver para um arquivo real.
9. **README do processo** — por último, com o processo já fechado.
10. **Revisão final de conformidade.** Passada item a item pelos critérios de aceite do enunciado antes do push, com checagens automatizadas de formato e de origem (ver item 4 abaixo).

## Prompts Customizados

Dois exemplos das instruções dirigidas usadas para conduzir a extração e a verificação (adaptáveis a qualquer transcrição + código nesse mesmo formato):

```text
Leia TRANSCRICAO.md do início ao fim. Para cada decisão técnica que os
participantes fecharam (não sugestões soltas, não ideias descartadas),
produza uma linha com: [timestamp] falante — decisão em uma frase —
alternativa(s) que foi(ram) colocada(s) na mesa e por que foi descartada.
Em seguida, separe em uma segunda lista tudo que foi EXPLICITAMENTE
descartado ("fora de escopo", "não", "não agora") ou adiado ("próxima
fase", "problema do futuro", "observar e decidir depois"), com o mesmo
formato de citação. Não infira decisões que não foram ditas — se não tem
timestamp, não entra.
```

```text
Para cada afirmação factual que você escreveu no FDD/PRD/RFC/ADR, verifique
se ela tem uma citação [hh:mm] Nome da TRANSCRICAO.md ou um caminho de
arquivo real do repositório. Se não tiver, marque como "SEM ORIGEM
IDENTIFICÁVEL" e não a apague sem antes me mostrar — pode ser um requisito
técnico implícito legítimo (ex.: um código de erro adicional sob um prefixo
já decidido) que precisa ser rotulado como inferência, não como fato da
reunião. Rode também uma checagem mecânica: liste todo caminho de arquivo
citado como código existente e confirme, com `test -e`, que ele de fato
existe no repositório clonado.
```

## Iterações e Ajustes

O processo não saiu certo de primeira. Quatro ajustes concretos:

1. **Erro de contagem no Tracker.** Ao escrever o parágrafo de cobertura do `TRACKER.md`, a primeira versão afirmava "60 itens, 12 CODIGO, 48 TRANSCRICAO" — um número estimado de cabeça, sem recontar a tabela real. Uma recontagem mecânica das linhas por seção mostrou o número real: 89 itens, 12 `CODIGO`, 77 `TRANSCRICAO` (≈86,5%). O parágrafo foi corrigido para refletir a tabela de fato escrita, não uma estimativa. (O tracker foi refeito no item 4; os números atuais estão na seção "Cobertura" dele.)
2. **Restrição deliberada na matriz de erros do FDD.** A tentação natural ao escrever a matriz de erros `WEBHOOK_*` era inventar uma lista "completa" (ex.: `WEBHOOK_INVALID_SIGNATURE`, `WEBHOOK_RATE_LIMITED`) para parecer mais robusta. Isso foi descartado: a transcrição só cita três códigos explicitamente (`[09:28] Bruno`) e um "etc." Optei por manter a matriz restrita aos códigos com origem clara (os explícitos + consequências diretas de decisões já fechadas, como o limite de 64KB) e documentar no próprio FDD que códigos adicionais seguem o mesmo prefixo — em vez de fabricar cobertura. (A matriz foi revista mais uma vez no item 4.)
3. **Evitar duplicação de altura entre RFC e ADR.** Uma primeira lista de "alternativas consideradas" do RFC incluía "3 tentativas de retry vs. 5" como alternativa de arquitetura. Na revisão, esse ponto foi removido do RFC e mantido apenas no [ADR-003](./docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dead-letter-queue.md): é uma decisão pontual sobre um parâmetro de uma política já decidida (retry com backoff), não uma alternativa de abordagem arquitetural — a duplicação de detalhe entre documentos era exatamente o cheiro que o enunciado avisa para evitar.
4. **Revisão final de conformidade, com checagem automatizada.** Uma passada critério a critério, feita com o Claude Code (modelo Claude Opus 5.5) e scripts que conferem cada `[hh:mm] Nome` contra a transcrição e cada caminho citado contra o repositório, achou problemas que a leitura não pegava:
   - **Formato do tracker:** as linhas usavam intervalos e vários falantes (ex.: `` `[09:15]`–`[09:17]` Diego `` ou `Sofia/Diego`), então nenhuma das 77 linhas de transcrição estava no formato `[hh:mm] Nome` pedido. O tracker foi refeito com uma fala por linha, e cada uma foi conferida contra o texto dito naquele minuto.
   - **FDD contradizendo o código:** `WebhookNotFoundError extends NotFoundError` não funciona, porque `NotFoundError` fixa o código `NOT_FOUND`; erros de schema Zod nunca saem com prefixo `WEBHOOK_`, porque `validate.middleware.ts` converte todos em `VALIDATION_ERROR`; e chamar `createPrismaClient()` no worker criaria um segundo client, já que `database.ts` instancia o `prisma` ao ser importado.
   - **Retry com off-by-one:** com o contador chegando a 5 na quinta falha, um dos cinco intervalos nunca era usado. A conta da reunião ("quase 15 horas entre primeira falha e última tentativa") só fecha com 5 retentativas depois da entrega inicial, e essa leitura passou a estar explícita no FDD e no ADR-003.
   - **Rotação de secret:** assinar só com a secret nova quebraria o cliente que ainda usa a antiga durante as 24 h; o FDD passou a especificar a dupla assinatura no grace period.
   - **Metas sem origem:** "≤ 10 s em 95% dos casos" e "zero reclamações" não vieram da reunião e foram trocadas por metas rastreáveis.
   - **Contratos incompletos:** só o `POST` tinha exemplo de request e response; todos os endpoints passaram a ter os dois, com status codes, e o histórico de entregas ganhou payload e corpo da resposta, que o Marcos pediu.
   - **Matriz de erros:** `WEBHOOK_SECRET_REQUIRED` saiu, porque a secret é sempre gerada pela plataforma (`[09:31] Marcos`), e entraram os códigos de falha de entrega, que viram o "motivo da falha" da DLQ.

Contando a geração inicial, os três ajustes de produção e esta revisão final, foram cinco iterações principais até o resultado entregue.

## Como Navegar a Entrega

Ordem de leitura sugerida (da decisão mais atômica ao documento mais consolidado):

1. [`TRANSCRICAO.md`](./TRANSCRICAO.md) — fonte primária, não alterada.
2. [`docs/adrs/`](./docs/adrs/) — as 8 decisões arquiteturais isoladas (`ADR-001` a `ADR-008`), o esqueleto de tudo.
3. [`docs/RFC.md`](./docs/RFC.md) — a proposta técnica consolidada, com alternativas descartadas e questões em aberto.
4. [`docs/FDD.md`](./docs/FDD.md) — o "como implementar": fluxos, contratos HTTP, matriz de erros, integração com o código existente.
5. [`docs/PRD.md`](./docs/PRD.md) — a visão de produto/negócio, escrita por último como consolidação.
6. [`docs/TRACKER.md`](./docs/TRACKER.md) — referência cruzada: para qualquer item de qualquer documento acima, mostra de onde ele veio.
7. `src/`, `prisma/`, `tests/` — código-fonte existente, não alterado, usado apenas como contexto e referência.
