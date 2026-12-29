# Infoprodutos para Psicomotricistas

Central de uma marca de infoprodutos com exercícios e atividades para psicomotricistas. Tudo o que as IAs precisam saber mora aqui, para o ChatGPT e o Claude trabalharem com as mesmas regras.

## Primeira vez

1. Clique em **Use this template** → **Create a new repository**.
2. Em **Owner**, escolha a **sua** conta. Dê um nome e marque **Private**.
3. Trabalhe só na sua cópia. Este modelo fica como está.
4. Conecte o ChatGPT e o Claude à sua cópia.
5. Abra a pasta no Claude Code ou no Codex e escreva **"oi"**. Ele percebe que é novo e começa a perguntar. No chat, peça: "Leia o AGENTS.md e siga a skill comecar".

Depois, preencha primeiro a linha de trabalho em `conhecimento/psicomotricidade/fundamentos.md`.

## Conectar as IAs

**ChatGPT (chat):** Settings → Plugins → GitHub, autorize e escolha **só este repositório**. O chat **lê**. A disponibilidade depende do plano.

**Codex (da OpenAI):** abre a pasta do repositório, lê e **altera** os arquivos.

**Claude (chat):** em um projeto, clique em **+** no conhecimento do projeto → GitHub → escolha este repositório. Clique em **Sync** quando algo mudar.

**Claude Code:** abre a pasta do repositório, lê e **altera** os arquivos. É onde `/comecar` e os agentes `@nome` funcionam direto.

Cole nas instruções do projeto, no ChatGPT e no Claude:

```
Antes de responder, leia o AGENTS.md do repositório conectado e siga as regras.
Abra os arquivos que ele indicar para a tarefa.
Se não conseguir ler o repositório, avise em vez de responder de memória.
No fim, diga quais arquivos usou.
```

## O que pedir

- "Lê o repositório e me diz o que ainda está PENDENTE."
- "Cria três atividades de lateralidade para 5 e 6 anos, com material barato."
- "Monta o sumário de uma apostila com as atividades validadas."
- "Escreve a página de vendas do produto X."

| Quero | Atalho no Claude Code |
|---|---|
| Primeira configuração | `/comecar` |
| Criar ou melhorar atividade | `/criar-atividade` |
| Criar produto, da ideia à página | `/novo-produto` |
| Post, roteiro ou calendário | `/novo-conteudo` |
| Guardar estudo ou artigo na base | `/guardar-conhecimento` |
| Conferir antes de publicar | `/revisar` |
| Editar vídeo de pessoa falando | `/editar-video` |
| Guardar no GitHub | `/salvar` |

No chat, escreva com suas palavras: "siga a skill revisar". No Codex, digite `$` e escolha a skill.

## O que tem em cada pasta

```
AGENTS.md       regras que toda IA segue
projeto/        visão, público, voz, prioridades, decisões
produtos/       uma pasta por produto
atividades/     banco de atividades reutilizáveis
design-system/  cores, fontes, peças, fotos
conhecimento/   psicomotricidade, estudos, fontes, leis
conteudo/       calendário e roteiros
video/          como editar vídeo
agentes/        dia a dia e squad digital
skills/         passo a passo das tarefas
```

`.claude/` e `.agents/` são atalhos para o Claude e o Codex. `.aios-core/` é o AIOS original. Não precisa mexer em nenhum deles, nem selecionar essas pastas ao conectar o chat.

## Chamar um agente

No Claude Code, digite `/` e o nome: `/AIOS:agents:copywriter`. A lista completa está em [agentes/README.md](agentes/README.md).

## Mudar um arquivo pelo site

Abra o arquivo, clique no **lápis**, altere e clique em **Commit changes**. O GitHub guarda a versão anterior.

## Nunca coloque aqui

- nome, foto, ficha, laudo ou contato de criança, família, paciente ou aluno;
- senha, documento, contrato assinado, dado de pagamento;
- vídeo pesado ou material de outra pessoa sem permissão.

Repositório privado limita quem vê, mas não é lugar para dado sensível. Apagar um arquivo **não** apaga as versões antigas.
