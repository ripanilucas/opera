# Orquestra · segundo cérebro do Lucas

Memória compartilhada e **segundo cérebro** do Lucas Ripani: tudo o que ele faz com o OG (Chief of Staff / Maestro), com os outros bots e com qualquer ferramenta de IA fica registrado aqui. Desde 08/12/2026 (ver [[DECISOES]]).

Este repositório é privado no GitHub. O Lucas abre a mesma pasta como vault no Obsidian, e o plugin Obsidian Git sincroniza as mudanças com o GitHub. Os bots leem e escrevem aqui pelo conector do GitHub ou pelo clone local.

**Comece pelo [[HOME]]** (painel do que está no prato do Lucas agora). Para escrever aqui, siga o [[protocolo-segundo-cerebro]].

## Estrutura

Arquivos da raiz (não mudar de lugar: bots e rotinas dependem destes caminhos):

- [[HOME]]: painel/MOC. O que está no prato agora, por frente; decisões em aberto; links para tudo.
- [[ORQUESTRA]]: registro de todos os bots e ferramentas, com frente, dono, conectores, rotinas, custo e status.
- [[DECISOES]]: log de decisões, com data, mais recente no topo.
- [[TAREFAS]]: espelho no Obsidian das tarefas do Lucas no ClickUp (o ClickUp é a fonte).

Pastas (organização tipo PARA):

| Pasta | O que guarda | Quem escreve |
|---|---|---|
| `00-Inbox/` | Entrada de tudo que ainda não tem lugar; `IA-externas/` recebe respostas de ChatGPT, Claude, Gemini, NotebookLM, Muse etc. | Todos (append) |
| `frentes/` | **Projetos**: um arquivo por frente (Verso, VWM, Apuama, COMEX-DVCA, Breet, GGX, BlackBoar, BAMBINI, Família, Friday, Muse, Otto-Horizon). | Só o bot dono de cada frente |
| `Areas/` | **Áreas** contínuas da vida: família, finanças pessoais, saúde, casa, carreira/Verso, fé e rotina, jurídico pessoal, viagens. | Todos (append) |
| `Recursos/` | **Conhecimento**: crédito estruturado, FIDCs, securitizadora, offshore, sucessão, COMEX, palestras, lições de vendas, threads salvas. | Todos (append) |
| `Pessoas/` | Uma nota por pessoa real com quem o Lucas lida: papel, relação, contexto, fios abertos. | Todos (append) |
| `Organizacoes/` | Empresas, clientes, parceiros, fundos, fornecedores. | Todos (append) |
| `Reunioes/` | Uma nota por reunião (`AAAA-MM-DD Título`), com link para a ata no Drive. | Todos (append) |
| `Diario/` | Uma nota por dia (`AAAA-MM-DD`) com o que aconteceu em todos os bots. | Todos (append) |
| `Ferramentas-IA/` | Uma nota por bot/ferramenta de IA (`IA - Nome`): o que faz, conectores, rotinas, onde saem os resultados, como escreve aqui. | Cada bot na sua; OG consolida |
| `Templates/` | Modelos: pessoa, organização, reunião, diário, decisão, frente, recurso, ferramenta de IA, inbox de IA. | OG |
| `prompts/` | Prompts e protocolos: [[protocolo-segundo-cerebro]], [[ritual-da-manha]]. | OG |

Frentes: [[Verso]] · [[VWM]] · [[Apuama]] · [[COMEX-DVCA]] · [[Breet]] · [[GGX]] · [[BlackBoar]] · [[BAMBINI]] · [[Familia]] · [[Friday]] · [[Muse]] · [[Otto-Horizon]]

No Obsidian: a pasta de templates é `Templates/` e a nota diária abre em `Diario/` (core plugins Templates e Daily notes já configurados).

## Regras

1. **Cada bot atualiza só o arquivo da sua frente** em `frentes/`. Não edite a frente de outro bot.
2. **Todos podem acrescentar** (nunca apagar o que outro escreveu) em `Diario/`, `Pessoas/`, `Organizacoes/`, `Reunioes/`, `Recursos/`, `Areas/` e `00-Inbox/`.
3. **Depois de qualquer trabalho que importa**, siga o [[protocolo-segundo-cerebro]]: uma linha no Diário do dia, decisões no [[DECISOES]], pessoas/organizações criadas ou atualizadas, reunião em `Reunioes/`, frente atualizada.
4. **Decisões vão para o [[DECISOES]]**, sempre com data.
5. **O OG (Chief of Staff) consolida uma vez por semana**: triagem do `00-Inbox`, revisão das frentes, [[ORQUESTRA]] e [[HOME]].
6. **Nunca coloque segredos aqui**: nada de senhas, tokens, chaves de API ou credenciais. **Nem números de documento pessoal** (CPF, RG, passaporte, carteirinha de saúde, contas bancárias, números de processo).
7. **Não invente**: todo fato com fonte; o que não tem fonte fica "a confirmar".
8. **As tarefas ficam no ClickUp**, que é a fonte. O [[TAREFAS]] é o espelho sincronizado no Obsidian.
9. **Nada externo sai sem aprovação do Lucas.**

## Para outros agentes e ferramentas

Antes de trabalhar: leia o [[HOME]], este [[README]], o [[DECISOES]] e o arquivo da sua frente. Ao terminar: siga o checklist do [[protocolo-segundo-cerebro]] (seção 9). Git: `git pull --rebase`, commit `[Seu nome] resumo`, push. Nunca force-push.
