---
tipo: recurso
tags: [tasknotes, migracao, clickup]
atualizado: 2026-12-15
---
# TaskNotes · migração do ClickUp (15/12/2026)

Cada tarefa virou uma nota em `TaskNotes/Tasks/<frente>/<lista do ClickUp>/`, com frontmatter do plugin TaskNotes (title, status, priority, due, scheduled, contexts, projects, tags com `task`) e os campos `source`, `clickup_id`, `clickup_url`, `clickup_list` e `clickup_status`. **O ClickUp ficou intacto** (só leitura): nada foi apagado, arquivado ou editado lá. Export bruto fora do repo, na box: `/workspace/opera-migracao/clickup-export-2026-12-15.json`.

Volta para o [[HOME]] · Views: [[TaskNotes/Views/crm-pipeline.base|CRM por estágio]] · [[TaskNotes/Views/migracao-sem-frente.base|Tarefas sem frente]]

## Números

| Fonte | Qtde |
|---|---|
| ClickUp, total de tarefas visíveis (abertas + fechadas) | 251 |
| ClickUp abertas | 249 |
| ClickUp fechadas (status done) | 2 |
| ClickUp subtarefas | 1 |
| Registros de CRM (tag `crm` + `deal`) | 98 |
| Gravações (🎙️, tag `gravacao`) | 24 |
| Tarefas no ClickUp que vieram do Focus To-Do (importação de 13/11, tag `focus-todo-import`) | 42 ativas + 18 arquivadas como duplicata |
| Focus To-Do que faltavam no ClickUp (`source: focus-todo`) | 5 |
| **Notas de tarefa criadas** | **256** |

## Mapa ClickUp → frente

| Espaço › lista no ClickUp | Frente (`projects`) | context |
|---|---|---|
| COMEX › Leads Câmaras / Deals / Fontes / Agenda | [[COMEX-DVCA]] | comex |
| Operação › Club Colombia / COMEX; 🎯 Demandas COMEX | [[COMEX-DVCA]] | comex |
| MONEY (CRM) › Pipeline, MONEY · Private, MONEY · Exóticos | [[Verso]] (CRM do pipeline da [[Verso Capital]]) | crm |
| Real Estate › Real Estate · Deals | [[Verso]] | real-estate |
| Operação › DataVerso | [[Verso]] | dataverso |
| Operação › FIDCs + Consig | [[Verso]] (+ [[VWM]] quando o título cita VWM) | fidc-consig |
| Operação › Pecunia (2 gravações) | [[Verso]] (suposição, confirmar) | pecunia |
| BAMBINI › BAMBINI · Track | [[BAMBINI]] | bambini |
| Operação › Dominus | [[BlackBoar]] | blackboar |
| Operação › Inbox · Focus To-Do | por palavra-chave: tridens → [[COMEX-DVCA]]; propostas da Orquestra → [[ORQUESTRA]] | inbox |
| Gaveta › Pessoal | por palavra-chave: família → [[Familia]]; DVCA/contador → [[COMEX-DVCA]]; Breet → [[Breet]]; Ancord/credit saison/álbum da copa → [[Verso]]; o resto fica em `Sem frente/` com link para a Área quando cabe | pessoal |
| Gaveta › Ideias | Mockup → [[BlackBoar]]; Condomínio Riviera → [[Verso]]; o resto em `Sem frente/` (tag `ideia`) | ideias |
| GGX (5 listas), Operação › GGX + Canada, Storm, Stratos, Bambini, Maurone; Real Estate › Pessoal, Dataverso | vazias no ClickUp hoje (GGX foi arquivado em 13/11) | |

## Status e prioridade

- ClickUp → TaskNotes: to do / backlog / mapeado / ideia / Open / a fazer → `open`; fazendo / em conversa / reunião marcada / proposta → `in-progress`; feito / complete → `done`. O status original fica em `clickup_status` e, no CRM, em `crm_stage`.
- Prioridade: urgent → `high` (o original fica em `clickup_priority`), high/normal/low iguais, sem prioridade → `none`.
- CRM: notas `Deal - Nome`, com `crm_pipeline` e `crm_stage`; ligadas à nota da pessoa ou empresa.

## Pessoas e organizações novas (notas mínimas, a confirmar)

Pessoas (61): [[Guilherme Meibak (vizinho e2M)]] · [[Mirela Volpe]] · [[Mauricio Filho]] · [[Eduardo Moreno]] · [[Olga Monroy]] · [[Wanderlei (indicação Salvador)]] · [[Lucas Batistela (CEO Belt)]] · [[Mercio (CEO Bluechumbers)]] · [[Marcelo (financeiro HCI)]] · [[Márcia Cury]] · [[Thalita Cefali Zaher Dryzun]] · [[Mate Pencz]] · [[Renato Zogbi]] · [[Haroldo Barbosa Leite]] · [[Ricardo Kurtz]] · [[Graziela (sobrinha da Inaya)]] · [[Luís Gennari]] · [[Rafael Rebouças]] · [[Marina Becker]] · [[Lígia Guimarães Mendes]] · [[Fernando Rocha (OW)]] · [[Milton Aguiar Neto]] · [[Wagner Peres Lopes]] · [[Arthur Diegues Vasconcellos Filho]] · [[Gustavo Ferraz (Arco-Íris)]] · [[Alfredo (Land Rover Discovery Sport)]] · [[Rafael Portilho (Tekmodas)]] · [[Arnaldo Stembaum]] · [[Pedro Wagner Pereira Coelho]] · [[Jorge Yamaniski Filho]] · [[Roberto Russo]] · [[Humberto Folegatti]] · [[Koa Jiann Jong]] · [[Xavier]] · [[Jose Roberto Goncalves]] · [[Sergio Mituo Ikarimoto]] · [[Luiz Fellipe Abreu (iCarros)]] · [[Ricardo Bonzo Filho]] · [[Carlos Eduardo Padovan]] · [[Lindalva Barbosa de Lima]] · [[Pollyana Bitencourt de Alcântara]] · [[Galid Osman Didi]] · [[Mauricio Goncalves Ramazini]] · [[Antonio Branco (Psychemedics)]] · [[Danilo Luiz Iasi Moura]] · [[Édison (Jaguar XE)]] · [[Felipe Forson]] · [[Hector Fleury]] · [[Marina Medeiros]] · [[Ostilo (galpão Guarulhos)]] · [[Jose Oliver]] · [[Dimitrios Nikolaos Gereopoulos]] · [[João Flaifel]] · [[Irmão Luis Floriano]] · [[Eizi]] · [[João Fortes]] · [[Pedro Salvi]] · [[Gabio (advogado, Schoueri)]] · [[Bruno (sobrinho Schoueri)]] · [[Maria Alice Pikielny]] · [[Ezequiel (Agroterenas)]]

Organizações (11): [[AGE do Brasil (Dubai)]] · [[Ctrade]] · [[Eloy Sintequimica]] · [[FIM 95 (Saco Preto)]] · [[Crédito Master (Paulo Lemitt)]] · [[Alfa Pec]] · [[Schoueri]] · [[Sucos Goes]] · [[Lactosuero]] · [[DIBRACAM]] · [[Blau]]

## Inconsistências e pendências

- **68 tarefas sem descrição** (Club Colombia / COMEX 28, Gaveta › Pessoal 32, Ideias 8): o limite diário da API do ClickUp (300 chamadas) acabou no meio do export. Essas notas têm `migracao_pendente` no frontmatter e o link do card. Completar depois que o limite renovar.
- **Fechadas:** só 2 tarefas fechadas aparecem no ClickUp. As arquivadas (18 duplicatas do Focus To-Do, o espaço GGX arquivado em 13/11) não saem pela API e não foram migradas.
- **27 sem frente** (pasta `Sem frente/`): itens pessoais, ideias, gravações da Gaveta e os 4 do Focus To-Do "Maurone Project".
- **192 abertas sem data** (`due`) e **58 abertas com data vencida** (antes de 15/12).
- **CRM ambíguo** (sem nota criada): "Thiago" (pode ser [[Thiago Signori Barreiros]]), "Igor" (pode ser [[Iggor Ramos]]), "HUNTER" (pode ser [[myHunter]]), "Silvoca" (pessoa ou empresa?).
- **Ligações possíveis a confirmar:** "Jefferson apolice" e "Rebalanceamento de carteira Jefferson" → [[Jefferson Santos]]; "Retomar conversa com Thiago (IG4)" → [[Thiago Signori Barreiros]].
- **Focus To-Do:** a extensão do Chrome no PC não guarda as tarefas localmente (sem IndexedDB). A conferência usou a foto da lista de 13/11 (`/workspace/focustodo/tasks.json`, 65 tarefas): 42 estão ativas no ClickUp, 18 foram arquivadas lá como duplicata e 5 faltavam (Negocios Lucas (Maurone Project); Negocios Mauro (Maurone Project); Budget M e L (Maurone Project); Ata 1 (Maurone Project); Dudu (GGX)). Essas 5 entraram com `source: focus-todo`. O que entrou no Focus To-Do depois de 13/11 só aparece com o app web logado.
- O ClickUp não tem campo de data de início preenchido, então `scheduled` ficou vazio.
