# Orquestra

Memória compartilhada do Lucas Ripani e de todos os seus bots e ferramentas de IA. O objetivo é que todos estejam sempre na mesma página.

Este repositório é privado no GitHub. O Lucas abre a mesma pasta como vault no Obsidian, e o plugin Obsidian Git sincroniza as mudanças com o GitHub. Os bots leem e escrevem aqui pelo conector do GitHub.

## Estrutura

- [[ORQUESTRA]]: registro de todos os bots e ferramentas, com frente, dono, conectores, rotinas, custo e status.
- [[DECISOES]]: log de decisões, com data.
- [[TAREFAS]]: espelho no Obsidian das tarefas do Lucas no ClickUp (o ClickUp é a fonte).
- `frentes/`: um arquivo por frente.
  - [[Verso]]
  - [[VWM]]
  - [[Apuama]]
  - [[COMEX-DVCA]]
  - [[Breet]]
  - [[GGX]]
  - [[BlackBoar]]
  - [[BAMBINI]]
  - [[Familia]]
- `prompts/`: prompts e rotinas padrão.
  - [[ritual-da-manha]]: Ritual da manhã (terço do dia e Grim Mindset).

## Regras

1. **Cada bot atualiza só o arquivo da sua frente.** Não edite o arquivo de outra frente.
2. **O OG (Chief of Staff) consolida uma vez por semana**: revisa as frentes, atualiza o [[ORQUESTRA]] e registra o que mudou.
3. **Decisões vão para o [[DECISOES]]**, sempre com data.
4. **Nunca coloque segredos aqui**: nada de senhas, tokens, chaves de API ou credenciais.
5. **As tarefas ficam no ClickUp**, que é a fonte. O [[TAREFAS]] é o espelho sincronizado no Obsidian.
6. **Nada externo sai sem aprovação do Lucas.**

## Para outros agentes e ferramentas

Antes de trabalhar numa frente, leia este [[README]], o [[ORQUESTRA]], o [[DECISOES]] e o arquivo da frente. Ao terminar, atualize só o arquivo da sua frente.
