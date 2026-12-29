# Agentes

Cada agente é um jeito de trabalhar que a IA assume. No Claude Code, digite o comando, com ou sem o pedido junto. No Codex ou no chat: "leia `agentes/copywriter.md` e trabalhe como ela". Para sair, escreva `*exit`.

## Dia a dia

| Comando | Nome | Para quê |
|---|---|---|
| `/AIOS:agents:conteudo` | Sol | conteúdo |
| `/AIOS:agents:copywriter` | Clara | textos que convidam |
| `/AIOS:agents:design` | Uma | design |
| `/AIOS:agents:numeros` | Rex | números |
| `/AIOS:agents:pesquisa` | Alex | pesquisa |
| `/AIOS:agents:planejamento` | Morgan | planejamento |
| `/AIOS:agents:psicomotricidade` | Nina | assistente de psicomotricidade |
| `/AIOS:agents:relacionamento` | Ava | relacionamento |
| `/AIOS:agents:revisao` | Quinn | revisão final |
| `/AIOS:agents:vendas` | Vance | oferta e vendas |

## Squad digital

| Comando | Nome | Para quê |
|---|---|---|
| `/AIOS:agents:construtor` | Construtor | entregável e cadastro |
| `/AIOS:agents:financeiro` | Financeiro | vendas e lucro |
| `/AIOS:agents:metinha` | Metinha | campanha na Meta |
| `/AIOS:agents:minerador` | Minerador | pesquisa de ofertas |
| `/AIOS:agents:moriart` | MoriArt | peças visuais |
| `/AIOS:agents:socialmedia` | SocialMedia | apoio ao lançamento |
| `/AIOS:agents:webdesigner` | Webdesigner | página de vendas |

Para lançar um produto: **minerador → vendas → psicomotricidade → construtor → copywriter → webdesigner → moriart → metinha → socialmedia → financeiro**. Cada etapa espera a aprovação da anterior.

## AIOS original, para criar sistemas

Só para site, aplicativo ou automação. São os agentes nativos, em `.aios-core/`. Para o resto, use os de cima.

| Comando | Nome | Para quê |
|---|---|---|
| `/AIOS:agents:aios-master` | Orion | coordenar e executar qualquer tarefa do AIOS |
| `/AIOS:agents:pm` | Morgan | requisitos do sistema |
| `/AIOS:agents:analyst` | Alex | pesquisa e análise |
| `/AIOS:agents:architect` | Aria | arquitetura |
| `/AIOS:agents:ux-design-expert` | Uma | telas e experiência |
| `/AIOS:agents:data-engineer` | Dara | banco de dados |
| `/AIOS:agents:sm` | River | dividir em histórias |
| `/AIOS:agents:po` | Pax | validar histórias |
| `/AIOS:agents:dev` | Dex | programar |
| `/AIOS:agents:qa` | Quinn | testar |
| `/AIOS:agents:devops` | Gage | publicar e integrar |
| `/AIOS:agents:squad-creator` | Craft | criar novos squads |

Fluxo: `pm` → `architect` → `sm` → `po` → `dev` → `qa` → `devops`. Alguns comandos rodam programas e precisam de Node.js 18 ou mais novo e de `npm install` dentro de `.aios-core/`. A IA faz isso quando for a hora.

## Criar um agente

Copie um arquivo desta pasta, mude o texto e peça: "cria o atalho deste agente em `.claude/commands/AIOS/agents`".

## Autoria

`.aios-core/` e os agentes nativos são do AIOS/AIOX, da SynkraAI, derivado do BMad Method, sob licença MIT: `.aios-core/LICENSE`. Os do dia a dia e do squad digital foram escritos para este modelo.
