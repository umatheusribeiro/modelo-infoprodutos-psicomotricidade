---
name: salvar
description: "Guarda o trabalho no GitHub com explicação simples. Use em 'salvar', 'guardar', 'mandar para o GitHub' ou 'voltar a versão de antes'."
---

# Salvar no GitHub

Salvar aqui é tirar uma foto da pasta que dá para recuperar depois.

1. Confira de quem é o repositório e se é privado: `gh repo view --json owner,visibility`. Se for público ou de outra pessoa, pare e avise.
2. `git pull --ff-only` para pegar o que mudou em outro lugar. Se der conflito, explique as duas versões em português e pergunte qual vale.
3. `git status --short`. Diga em uma ou duas linhas o que mudou.
4. Procure o que não pode ir: nome ou foto de criança, laudo, ficha, CPF, telefone de família ou aluno, senha, token e vídeo. Achou? Tire e avise.
5. `git add` só dos arquivos certos, `git commit` com frase clara em português e `git push`.
6. Confirme com `git status -sb` e entregue o link.

O pedido para salvar já autoriza este envio. Não envie em outros momentos.

## Sem acesso para escrever

O chat do ChatGPT e o do Claude podem só ler o repositório. Nesse caso, entregue o **arquivo inteiro** e o caminho dele, e explique: abrir o arquivo no GitHub, clicar no lápis, colar e clicar em **Commit changes**.

## Voltar atrás

Mostre as últimas dez versões em português simples. Guarde a atual e recupere só o arquivo pedido com `git restore --source=VERSAO -- arquivo`. Nunca use `reset --hard` nem `push --force`.
