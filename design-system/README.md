# Design system

**Estado:** cores e fontes **provisórias**, só para nada ficar sem padrão. A skill `comecar` troca pelas da marca. Quando aprovar, mude esta linha para "aprovado em (data)".

Os valores também estão em `tokens.json`. Mudou um, mude o outro.

## Cores

| Nome | Código | Usar em |
|---|---|---|
| principal | `#3B4A9C` | títulos, botões, etiquetas |
| clara | `#B4BEF2` | áreas suaves, destaque sobre fundo escuro ou vídeo |
| escura | `#1D2450` | fundos fortes, títulos |
| apoio | `#F08A5D` | detalhe e atenção, no máximo 10% da peça. Nunca para texto |
| fundo | `#FAF9F6` | fundo geral |
| texto | `#23263A` | texto corrido |

### Combinações permitidas para texto

| Combinação | Texto | Fundo | Contraste |
|---|---|---|---|
| Texto | `#23263A` | `#FAF9F6` | 14.1:1 |
| Principal sobre fundo | `#3B4A9C` | `#FAF9F6` | 7.5:1 |
| Branco sobre principal | `#FFFFFF` | `#3B4A9C` | 7.9:1 |
| Clara sobre escura | `#B4BEF2` | `#1D2450` | 8.2:1 |
| Escura sobre apoio | `#1D2450` | `#F08A5D` | 6.0:1 |

Mínimo de 4,5:1. Combinação nova precisa ser calculada antes. Não use cor como único sinal: junte palavra ou ícone.

## Fontes

| Papel | Fonte | Peso |
|---|---|---|
| Títulos | Nunito | 800 |
| Texto | Nunito Sans | 400 e 700 |
| Manuscrita, só em destaque curto | Caveat Brush | 400 |

As três estão no Google Fonts. Sem elas, use Arial.

## Tamanhos

| Onde | Título | Texto | Mínimo |
|---|---|---|---|
| Impresso A4 | 24 pt | 12 pt | 10 pt |
| Post 1080 x 1350 | 72 px | 36 px | 28 px |
| Página no celular | 32 px | 17 px | 15 px |

## Forma e espaço

- Espaços em múltiplos de 8: 8, 16, 24, 32, 48, 64.
- Cantos arredondados: 16 px em cartão, 999 px em botão e etiqueta.
- Alinhamento à esquerda. Centralizado só em frase curta.
- Um destaque por peça. Espaço vazio faz parte.
- Ícones de linha, cantos arredondados, mesma espessura.

## Cores para vídeo

| Papel | Cor |
|---|---|
| Destaque sobre fundo claro | `#3B4A9C` |
| Destaque sobre vídeo e fundo escuro | `#B4BEF2` |
| Fundo escuro | `#1D2450` |
| Legenda corrente | `#FFFFFF` |

## Evitar

Todas as cores do arco-íris na mesma peça, letra infantil em texto longo, texto sobre foto sem fundo, sombra forte, gradiente chamativo e peça de quebra-cabeça como símbolo de autismo.

## Mais

- Peças e formatos: `aplicacoes.md`
- Fotos e imagens: `fotos-e-imagens.md`
- Logo: `logo/LEIA.md`
