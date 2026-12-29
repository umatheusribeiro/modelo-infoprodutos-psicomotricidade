# Regras para qualquer IA neste repositório

Este repositório é a **fonte única** de uma marca de infoprodutos com exercícios e atividades para psicomotricistas. ChatGPT, Codex, Claude e qualquer outra IA seguem este arquivo.

## Antes de responder

1. Leia este arquivo e só o que a tarefa pede, pela tabela abaixo.
2. O que está aqui vale mais do que a sua memória ou uma conversa antiga. Achou diferença? Avise.
3. Não conseguiu abrir o repositório? **Diga isso** e pare. Não responda de memória como se tivesse lido.
4. No fim, cite os arquivos que usou.

## Primeira conversa: configure sozinho

Se `projeto/visao.md` ainda tiver "**Configuração:** PENDENTE", o repositório é novo. Na **primeira mensagem** da pessoa, mesmo que seja só "oi", siga a skill `comecar` e já faça a primeira rodada de perguntas. Não espere ela pedir. Se vier um pedido urgente, atenda e retome a configuração em seguida.

## Onde está cada coisa

| Preciso de | Leio |
|---|---|
| O que é o projeto | `projeto/visao.md` |
| Para quem é | `projeto/publico.md` |
| Como escrever | `projeto/tom-de-voz.md` |
| O que importa agora | `projeto/prioridades.md` |
| O que já foi decidido | `projeto/decisoes.md` |
| Produtos, preços e páginas | `produtos/painel.md` |
| Banco de atividades | `atividades/INDICE.md` |
| Cores, fontes e regras visuais | `design-system/README.md` |
| Fotos e imagens | `design-system/fotos-e-imagens.md` |
| Conhecimento técnico, fontes e leis | `conhecimento/INDICE.md` |
| Posts e roteiros | `conteudo/calendario.md` |
| Quem faz o quê | `agentes/README.md` |

## Skills: passo a passo pronto

Quando o pedido combinar, abra o arquivo e siga.

| Pedido | Arquivo |
|---|---|
| Primeira configuração | `skills/comecar/SKILL.md` |
| Criar ou melhorar atividade | `skills/criar-atividade/SKILL.md` |
| Criar produto, da ideia à página | `skills/novo-produto/SKILL.md` |
| Post, roteiro ou calendário | `skills/novo-conteudo/SKILL.md` |
| Guardar estudo ou artigo na base | `skills/guardar-conhecimento/SKILL.md` |
| Conferir antes de publicar | `skills/revisar/SKILL.md` |
| Editar vídeo de pessoa falando | `skills/editar-video/SKILL.md` |
| Guardar no GitHub | `skills/salvar/SKILL.md` |

## Agentes

No Claude Code, digite `/AIOS:agents:nome`. Em outra IA, leia o arquivo do agente e trabalhe como ele. A lista está em `agentes/README.md`.

- `agentes/`: dia a dia e squad digital. É a escolha padrão.
- `.aios-core/`: AIOS original, para criar site, aplicativo ou sistema. Leia só quando a pessoa chamar um desses agentes ou pedir um sistema. As regras dele, como a exclusividade do `devops` para enviar ao GitHub, valem só nesses projetos. As regras abaixo valem sempre.

## Regras que não mudam

**Crianças e privacidade**
- Nome, foto, ficha, laudo, relato de saúde ou contato de criança, família, paciente ou aluno não entra neste repositório nem no chat. Apareceu? Não repita, não grave e avise.
- Não avalie criança, não dê diagnóstico e não indique conduta individual.

**Verdade**
- Não invente número, preço, data, depoimento, formação, autor ou fonte. O que falta é `PENDENTE`.
- Afirmação técnica ou legal usa um código de `conhecimento/fontes.md`.
- Não prometa cura, desenvolvimento ou resultado.
- Conteúdo técnico nasce **rascunho**. Só a responsável técnica marca como validado.

**Marca**
- Use somente cores, fontes e tamanhos de `design-system/`. Precisa de algo novo? Proponha antes.

**Trabalho**
- Português simples, com acentos.
- Não publique, envie, compre, cobre nem apague sem um pedido claro nesta conversa.
- Senha, token e chave não entram em arquivo nem no chat.
- Diga "pronto" só depois de conferir. Não conferiu? Diga.

## Para o repositório continuar organizado

- Antes de criar um arquivo, veja se já existe um sobre o assunto e atualize.
- Cada informação mora em um lugar só. Nos outros, aponte para ela.
- Nome de arquivo: minúsculas, sem acento, com hífen. Com data: `AAAA-MM-DD-tema.md`.
- Criou arquivo em pasta com índice? Inclua a linha no índice.
- Correção que vale para sempre: escreva no arquivo certo ou em `projeto/decisoes.md`, com data, e avise em uma linha.
- Se você só pode ler, entregue o arquivo inteiro e o caminho para a pessoa salvar.
