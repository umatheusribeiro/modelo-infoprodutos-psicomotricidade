---
name: editar-video
description: "Edita vídeo vertical de pessoa falando para a câmera (anúncio, chamada, oferta, depoimento) a partir das takes brutas do celular, com corte sem silêncio, melhor take por frase, zoom, legenda em camadas, destaque manuscrito, slides de interrupção, cards animados e música. Use quando pedirem para editar vídeo falado, chamada de inauguração, anúncio com a pessoa falando ou vídeo com lettering."
---

# Vídeo falado com lettering

Transforma as takes brutas de alguém falando para a câmera num criativo vertical pronto: só o roteiro, sem silêncio nem erro, com legenda em camadas, destaque manuscrito nas ideias e slides que cortam o plano.

O padrão aqui foi medido em vídeos editados por editor profissional. Não é estilo, é ofício — vale para qualquer tema. A marca (cores e fontes) é a única coisa que troca, e está isolada na seção 3.

## 1. O que precisa
- Claude com acesso ao computador (app do Claude com uma pasta conectada, ou Claude Code).
- No computador: ffmpeg, ffprobe, Python 3 e um transcritor de fala com tempo por palavra (faster-whisper ou whisper). Se faltar, instale você mesmo.
- Fontes: uma grotesca pesada, uma de corpo e uma manuscrita de marcador. Instale se faltar.
- Uma pasta por vídeo em `video/projetos/<nome>/` com: as takes brutas, a música (opcional), a logo em PNG transparente e as cores da marca.

## 2. Primeira resposta
Se o pedido já tem a pasta, comece. Se faltar o essencial, pergunte tudo numa mensagem só, numerada:
1. Onde estão as takes.
2. O texto ou roteiro que a pessoa devia falar (se tiver).
3. Os números e ofertas que viram card (preço, data, endereço, link).
4. Música: arquivo ou "sem música".
5. Aparece criança? Se sim, a autorização de imagem cobre este uso?
6. Um vídeo de referência, se tiver.

Sem resposta para o que tem padrão (fonte, cores), siga com o padrão e diga qual usou.

## 3. Marca

Vem de `design-system/README.md`, na tabela "Cores para vídeo". As cores não ficam escritas aqui: mude lá.

| Papel | Onde achar | Onde usar |
|---|---|---|
| Cor cheia | "Destaque sobre fundo claro" | destaque sobre fundo **claro** |
| Cor clara | "Destaque sobre vídeo e fundo escuro" | destaque sobre **vídeo** e fundo escuro |
| Escuro da marca | "Fundo escuro" | headline em slide claro, fundo de slide escuro |
| Branco | `#ffffff` | legenda corrente |
| Gradiente | cor cheia → escuro da marca | pílula de CTA, barras, divisores |

Fontes: a da marca para título e corpo (em `design-system/README.md`) e **Caveat Brush** para o manuscrito (alternativas: Permanent Marker, Patrick Hand). Todas estão no Google Fonts.

Sem cor definida, pergunte. Não invente uma marca.

### Regra de contraste (vale para qualquer marca)
A cor de destaque muda conforme o fundo, sempre:
- sobre vídeo → versão **clara** da cor da marca (clareie uns 45% em direção ao branco);
- sobre fundo branco → a cor **cheia**;
- sobre fundo preto → a versão mais **saturada**.

Cor escura de marca sobre imagem de vídeo some. Nunca use.

## 4. As três camadas de texto

Medidas para entrega 1080x1920. Dobre se renderizar em 2160x3840.

**1. Legenda corrente** — acompanha toda a fala, sem parar.
- Grotesca Bold, ~44px, branca, centralizada.
- Baseline em **y ≈ 1240** (64% da altura): abaixo do queixo, acima da interface do Reels (topo 14% e base 20% livres).
- Blocos de 1 a 3 palavras, trocando na palavra falada. Palavra atual em branco cheio, resto do bloco em branco 40%.
- Sem caixa, sem contorno grosso. Sombra suave só o bastante para ler sobre roupa clara.

**2. Destaque de duas linhas** — 4 a 8 vezes no vídeo, nas frases que são a ideia.
- Linha 1: grotesca ExtraBold, ~68px, **branca**, minúscula (não caixa alta).
- Linha 2: manuscrita, ~78px, na cor clara da marca, logo abaixo, com leve inclinação.
- A linha 2 é escrita palavra por palavra no tempo da fala, não aparece pronta.
- Posição: **onde tem espaço vazio**. Pessoa embaixo do quadro → texto no terço de cima; plano fechado → terço de baixo. Nunca sobre o rosto.
- A legenda corrente **para** enquanto o destaque está na tela.
- Saída: o destaque antigo dissolve enquanto o novo entra — sobreposição de 4 a 6 quadros, nunca corte seco.

**3. Slide de interrupção** — tela cheia, corta o plano da pessoa. 2 a 4 vezes num vídeo de 50 a 60s.

- **Slide branco** (`#fdfdfd`): uma ou duas palavras isoladas, manuscrita, na cor cheia da marca, no meio da tela. Marca pausa dramática ou pergunta. É o mais usado.
- **Slide preto**: mesma coisa, cor clara da marca. Reserve para a palavra mais dura do roteiro — é um soco, no máximo um por vídeo.
- **Quadro de anotação**: fundo `#f9f9f9` com grade quadriculada cinza claro (`#cfcfcf`, células de ~90px, linha de 1px). De cima para baixo:
  1. rótulo manuscrito na cor da marca (ex.: `1ª dica:`),
  2. headline grotesca ExtraBold caixa alta no escuro da marca, centralizada, entrelinha apertada,
  3. bullets com travessão, fonte de corpo na cor da marca, à esquerda, **entrando um por vez** no tempo da fala,
  4. pílula de CTA com gradiente, texto branco, cantos totalmente arredondados — entra por último, com um cursor de mouse chegando nela.

O quadro de anotação é o que faz o vídeo parecer aula, não propaganda. Use quando a fala lista coisas.

**Cards de número e oferta** (preço, data, endereço, link) seguem o desenho do quadro de anotação, mas em tamanho reduzido sobre o vídeo: entram na palavra exata em que o número é falado e saem antes do próximo.

## 5. Movimento
- Texto entra em 4 a 6 quadros: escala 92%→100% + opacidade. Sem bounce exagerado, sem rotação.
- Cards de número: escala 85%→100% com leve passada, ou deslize de baixo, em 6 a 8 quadros.
- Alterne o enquadramento a cada frase entre 100% e 110%, centrado no rosto, para a emenda não parecer pulo.
- Slides entram e saem em corte seco, no quadro exato da palavra.

## 6. O corte (é aqui que mora o profissional)

Medido na referência: em 51s e 60s de vídeo, **nenhuma pausa acima de 0,3s**. Fala encostada em fala, do primeiro ao último quadro.

- Tire todo silêncio acima de **0,25s**, respiro, gaguejo, repetição, muleta ("né", "então assim", "ééé") e tudo o que não é roteiro ("foi?", "tá gravando?", improviso no fim).
- Corte 2 a 3 quadros depois da última sílaba — nunca no meio dela.
- Gancho nos 2 primeiros segundos: comece **já falando**, nunca no silêncio. Nada de enquadrar, respirar ou sorrir antes.
- Termine na última palavra da frase. **Sem cartela de logo no fim** — a referência termina na pessoa falando. Só coloque endcard ou convite (link na bio, chama no direct, endereço) se a pessoa pedir.
- Duração: o roteiro falado, sem sobra. 45 a 60s para conteúdo, 20 a 40s para oferta.

### Escolha de take
Para cada frase do roteiro, compare a transcrição com o texto e fique com a take de mais **energia**, não a mais limpa. Fala com erro pequeno e entrega boa vence fala perfeita e morta — o erro você corta, a energia não se conserta.

Sinais de take fraca: voz caindo no fim da frase, olhar fugindo da lente, mão parada, ritmo arrastado.

Nunca emende takes com roupa, lugar ou luz diferente.

### Quando a fala não tem gancho
Se os 2 primeiros segundos não prendem, procure no meio do material uma frase que prenda e **comece por ela**, mesmo fora de ordem — desde que a emenda case. Se não houver nenhuma, avise antes de renderizar: o problema é de roteiro, não de edição, e é mais barato regravar o começo do que entregar algo que ninguém assiste.

## 7. Áudio
- Voz comprimida e nivelada: alcance de loudness (LRA) entre **1 e 4 LU**. É isso que faz voz de celular soar de estúdio.
- Entregue entre **-16 e -14 LUFS** integrados, pico até -1 dBFS. (As referências medem -23 e -21 LUFS — baixo demais; o Reels normaliza, mas sair fraco perde impacto.)
- Música baixinha por baixo da voz, 18 dB abaixo, com a voz abaixando a música (sidechain ou volume fixo). A voz sempre ganha.
- Efeito curto (whoosh ou pop) na entrada de slide e de card, nunca em toda legenda.
- Se a gravação tem chiado ou eco, trate antes de nivelar — comprimir ruído só aumenta o ruído.

## 8. Formato e entrega
- 1080x1920, 30 qps, H.264, áudio AAC. Só renderize em 2160x3840 se a origem for 4K e a pessoa pedir.
- Prévia leve em 720x1280 primeiro; arquivo cheio só depois do ok.
- Cada versão nova é vN+1. Nunca sobrescreva uma versão entregue.

## 9. Passo a passo
1. **Lista de tarefas** e uma frase dizendo o que vai fazer.
2. **Inventário:** duração, resolução, quadros por segundo e rotação de cada take (ffprobe). Celular gira o vídeo pelos metadados: confira antes de cortar.
3. **Transcrição** de todas as takes com o tempo de cada palavra. Salve em JSON.
4. **Leitura das imagens:** uma folha de quadros por take (um quadro a cada 0,5s com o tempo escrito). Olhe todas: roupa, lugar, luz, olho fechado, gente passando.
5. **Escolha das takes** por frase, pelo critério da seção 6.
6. **Lista de cortes** num arquivo (take, início, fim) antes de renderizar qualquer coisa.
7. **Marcação das camadas:** decida na transcrição quais frases viram destaque de duas linhas, quais viram slide e quais viram card. Escreva isso antes de gerar arte.
8. **Legenda:** gere a legenda em ASS a partir dos tempos da transcrição já recalculados para a linha do tempo final.
9. **Slides e cards:** desenhe cada um como imagem (Pillow ou página HTML capturada) e anime entrada e saída. Cada um entra na palavra certa da transcrição.
10. **Som:** tratamento, nivelamento da voz, música, efeitos, normalização final.
11. **Render** da prévia e confira.
12. **Conferência:** folha de quadros do vídeo pronto (4 por segundo) procurando corte no meio de palavra, legenda em cima do rosto, card cobrindo o texto, destaque fora do tempo e emenda pulando. Ouça os pontos de corte pela transcrição do vídeo final: a fala tem de bater com o roteiro.
13. **Entrega:** mande a prévia com um resumo curto: quais takes usou, o que cortou e por quê, quantos destaques, slides e cards entraram. Só depois do ok, o arquivo cheio.

## 10. Erros que entregam vídeo amador
Confira cada um na prévia:
- pausa sobrando entre frases;
- texto sobre o rosto ou sobre a mão que gesticula;
- legenda em caixa preta ou com contorno grosso;
- mesma animação de entrada em tudo;
- cor escura de marca sobre imagem de vídeo;
- começar com silêncio ou com a pessoa se ajeitando;
- terminar com cartela de logo que ninguém pediu;
- emenda entre takes com luz ou roupa diferente;
- música no mesmo volume da voz;
- destaque ou card entrando fora da palavra falada.

## 11. Regras
- Tudo o que a pessoa falou de importante fica. Só sai pausa, erro e sobra.
- Se a fala contradiz o texto do roteiro (um número diferente, um nome trocado), avise e siga a fala na legenda.
- Dado de aluno, criança ou família na tela (nome, ficha, telefone): desfoque e avise.
- Criança identificável só entra com autorização do responsável para aquele uso. Sem confirmação, corte o trecho ou use plano sem rosto. Borrar não substitui a autorização.
- Texto para o público: sem travessão, frases curtas.
- Faça você tudo o que as ferramentas permitem. Não peça para a pessoa rodar comando.

## 12. Depois da aprovação
Quando o vídeo for aprovado, proponha atualizar esta skill com tudo o que foi corrigido: correção de ofício vira regra na seção 10 ou 11, correção de marca vira ajuste em `design-system/README.md`. É assim que a próxima edição já sai certa.
