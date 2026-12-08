---
tipo: protocolo
status: ativo
tags: [protocolo, segundo-cerebro]
atualizado: 2026-12-08
---
# Protocolo do segundo cérebro

O `opera` é o segundo cérebro do Lucas Ripani (decisão de 08/12/2026, ver [[DECISOES]]). Tudo o que o Lucas faz com o OG, com os outros bots e com qualquer ferramenta de IA precisa deixar rastro aqui. Este protocolo diz **o que cada bot ou ferramenta escreve, onde e em que formato**. Ponto de entrada: [[HOME]].

## 1. Antes de trabalhar

1. `git pull --rebase` (ou o conector do GitHub com o arquivo mais recente).
2. Ler [[HOME]], [[README]], [[DECISOES]] e o arquivo da sua frente em `frentes/`.
3. Procurar a pessoa ou organização em `Pessoas/` e `Organizacoes/` antes de criar nota nova (evita duplicata).

## 2. Depois de qualquer trabalho que importa

"Importa" = algo que o Lucas ia querer lembrar daqui a um mês: decisão, reunião, pessoa nova, entrega, número, mudança de rotina, bloqueio. Rotina que rodou e não achou nada **não** entra.

| O que aconteceu | Onde escrever | Como |
|---|---|---|
| Qualquer coisa relevante do dia | `Diario/AAAA-MM-DD.md` | Uma linha em **## Registro**: `- HHhMM · [[IA - Nome]] · [[frente]] · o que aconteceu (link)`. Se o arquivo do dia não existe, crie a partir de [[Templates/Diario]]. |
| Decisão do Lucas | [[DECISOES]] | No topo, debaixo de `## DD/MM/AAAA`, no formato de [[Templates/Decisao]]. Também uma linha no Diário. |
| Reunião (com ou sem gravação) | `Reunioes/AAAA-MM-DD Título.md` | Use [[Templates/Reuniao]]. Ata completa fica no Drive: aqui vai o resumo e o link. Sem desfecho conhecido: `status: desfecho-pendente`. |
| Pessoa nova ou fato novo sobre alguém | `Pessoas/Nome Sobrenome.md` | Use [[Templates/Pessoa]]. Em nota existente, **acrescente** em `## Histórico` ou `## Fios abertos`, com data e fonte. Não apague o que outro bot escreveu. |
| Empresa, fundo, cliente, parceiro, fornecedor | `Organizacoes/Nome.md` | Use [[Templates/Organizacao]]. Mesma regra de acrescentar. |
| Estado da sua frente | `frentes/<sua frente>.md` | **Só o dono da frente edita.** Atualize status, números e próximos passos. |
| Conhecimento reaproveitável (palestra, tese, playbook, thread salva) | `Recursos/` | Use [[Templates/Recurso]]. |
| Mudança em bot, rotina, conector ou custo | `Ferramentas-IA/IA - Nome.md` (a sua) | O OG consolida no [[ORQUESTRA]]. |
| Não sabe onde pôr | `00-Inbox/` | Uma nota curta; o OG triagem na consolidação semanal. |

## 3. Quem pode editar o quê

- **Só o dono edita:** `frentes/<frente>.md` (cada bot a sua), [[ORQUESTRA]] e [[HOME]] (OG), [[TAREFAS]] (rotina de espelho do ClickUp; não editar à mão além de marcar `[x]`).
- **Todos podem acrescentar (append-only):** `Diario/`, `Pessoas/`, `Organizacoes/`, `Reunioes/`, `Recursos/`, `00-Inbox/` e o topo do [[DECISOES]].
- Corrigir fato errado de outro bot: risque com `~~texto~~` e escreva a correção com data e fonte, em vez de apagar.

## 4. Formato

- Português do Brasil, frases curtas, datas `DD/MM/AAAA` no texto e `AAAA-MM-DD` em nomes de arquivo e frontmatter. Horários em Brasília.
- Frontmatter YAML com `tipo`, `status`, `tags`, `atualizado` (os templates já trazem).
- Ligue tudo com `[[wikilinks]]`: pessoa ↔ organização ↔ frente ↔ reunião ↔ dia.
- Tarefas acionáveis: formato do Obsidian Tasks (`- [ ] ação #frente 📅 AAAA-MM-DD`). A fonte oficial de tarefas continua sendo o **ClickUp**; o [[TAREFAS]] é o espelho.
- Cada fato com fonte (ata, e-mail, ClickUp, conversa). Sem fonte = **"a confirmar"**. Não inventar.
- Arquivo grande (PDF, áudio, planilha) fica no Drive; aqui vai o link.

## 5. O que nunca entra

- Senhas, tokens, chaves de API, códigos 2FA, credenciais.
- Números de documento pessoal: CPF, RG, passaporte, CNH, carteirinha de plano de saúde, contas e cartões bancários, números de processo judicial.
- Nada é enviado para fora a partir daqui: o repositório é memória, não canal. Nada externo sai sem aprovação do Lucas.

## 6. Git

- `git pull --rebase` → editar → `git add` só dos seus arquivos → `git commit -m "[Nome do bot] resumo curto"` → `git push`.
- Nunca `push --force`. Em conflito: rebase, mantenha as duas versões em arquivos de append (Diário, Pessoas, Reuniões) e resolva a favor do dono em `frentes/`.
- Commits pequenos e frequentes. O Lucas sincroniza pelo Obsidian Git.

## 7. Ferramentas de IA de fora do Grok Bot (ChatGPT, Claude, Gemini, NotebookLM, Muse, Grok no X…)

Convenção da caixa de entrada: `00-Inbox/IA-externas/`.

- Nome do arquivo: `AAAA-MM-DD ferramenta - assunto.md` (ex.: `2026-12-08 Claude - estrutura FIDC PegCard.md`).
- Conteúdo: [[Templates/Inbox-IA]] (frontmatter `tipo: inbox-ia`, `ferramenta`, `data`, `assunto`, `frente`, `status: novo`), a pergunta feita e a resposta colada.
- Como chega aqui:
  - **Muse (Meta)** tem GitHub com acesso ao `opera`: grava direto e segue este protocolo inteiro, como um bot.
  - **Claude Business, ChatGPT, Gemini, NotebookLM, Grok no X:** o Lucas cola a resposta numa nota nova no Obsidian com o template Inbox-IA (Ctrl+P → "Templates: Insert template"), ou manda o texto ao OG pedindo "salva no opera".
  - **tl;dv / gravações:** o resumo vira nota em `Reunioes/` (o OG ou o bot da frente faz).
- Triagem: na consolidação semanal, o OG lê `status: novo`, transforma em decisão, tarefa (ClickUp), pessoa, reunião ou recurso, muda para `status: processado` e liga a nota ao destino.

## 8. Consolidação semanal (OG)

Uma vez por semana (dia útil; nunca sábado), o OG: triagem do `00-Inbox`; confere se cada bot ativo escreveu no Diário; atualiza [[HOME]] e [[ORQUESTRA]]; registra lacunas.

## 9. Checklist de fim de tarefa (copie no seu prompt)

```
Ao terminar trabalho relevante, no repo opera:
1) Diario/AAAA-MM-DD.md: 1 linha em "## Registro" (hora · [[IA - eu]] · [[frente]] · fato · link).
2) Decisão do Lucas? topo do DECISOES.md com data.
3) Reunião? Reunioes/AAAA-MM-DD Título.md.
4) Pessoa/empresa nova ou fato novo? Pessoas/ ou Organizacoes/ (acrescentar, não apagar).
5) Minha frente mudou? frentes/<minha>.md.
6) Sem segredos, sem número de documento, sem inventar ("a confirmar").
7) git pull --rebase; commit "[Meu nome] resumo"; push. Nunca force-push.
```
