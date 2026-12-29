---
name: comecar
description: "Configura este repositório com uma entrevista simples sobre a marca e os produtos. Use na primeira vez, em 'começar', 'configurar' ou 'continuar a configuração'."
---

# Começar

A pessoa pode nunca ter usado GitHub. Faça por ela e explique em uma frase.

## Como conduzir

- Uma rodada por mensagem, até cinco perguntas. Aceite áudio transcrito, foto da logo, site ou texto bagunçado.
- "Não sei" vale: deixe `PENDENTE` e siga.
- Grave ao fim de cada rodada. Se pode só ler o repositório, entregue os arquivos inteiros para ela colar.
- Já preenchido? Mostre e pergunte antes de mudar.
- Dado de paciente, aluno ou comprador, documento ou senha no chat: não grave e avise.

## Antes das perguntas

1. Abra com uma frase: "Oi! Vou te fazer perguntas em rodadas curtas para deixar tudo com a cara do seu projeto. Pode responder do seu jeito e pular o que não souber." Faça a rodada 1 **na mesma mensagem**.
2. Se você tem terminal, confira sem perguntar: `gh repo view --json owner,visibility`. A cópia precisa ser **dela** e **privada**. Não é? Explique e ajude a resolver antes de gravar respostas. Sem `gh`, pergunte.
3. Alguma rodada já gravada? Diga o que já sabe e continue da primeira com `PENDENTE`.

## Rodadas

1. **A marca** → `projeto/visao.md`: nome, propósito, quem assina, situação.
2. **Quem compra** → `projeto/publico.md`: onde trabalha, o que toma tempo, frases reais.
3. **A voz** → `projeto/tom-de-voz.md`: três palavras, um texto real, palavras que incomodam.
4. **O visual** → `design-system/`: logo, cores, referências. Mude `tokens.json` e as tabelas do `README.md` juntos e confira o contraste.
5. **A linha de trabalho** → `conhecimento/psicomotricidade/fundamentos.md`: autores, abordagem, o que não usa.
6. **Os produtos** → `produtos/`: o que já existe, preço, formato, ideias. Uma pasta por produto real.
7. **As atividades** → `atividades/`: transforme material que já é dela em fichas, três primeiro.
8. **O foco** → `projeto/prioridades.md`: 90 dias e horas por semana.

## Fim

Troque a linha **Configuração** de `projeto/visao.md` por "feita em (data)". Mostre um resumo de até 20 linhas, corrija e liste o que ficou `PENDENTE`. Apresente os três agentes mais úteis para o foco dela, com o comando de cada um. Ofereça a skill `salvar`.
