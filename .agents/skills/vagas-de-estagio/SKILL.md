---
name: vagas-de-estagio
description: Monta artes originais de vagas de estágio da Fundação FAEPEN para os Stories do Instagram. Entrega PNG, HTML editável, retrato separado e legenda.
---

# Vagas de estágio — FAEPEN

Crie cada vaga a partir dos dados recebidos e da estrutura abaixo. Parta sempre do [modelo HTML oficial](references/modelo-arte.html), que fixa a estrutura visual do Story. Use essa mesma estrutura em todas as vagas, reais ou fictícias, independentemente de área, concedente, localidade ou paleta. O conteúdo, a paleta e o retrato variam por vaga. Gere os arquivos preenchendo o modelo. Em uma revisão da mesma vaga, edite os arquivos da própria vaga e preserve os dados e as escolhas já confirmados.

## 1. Reúna os dados e as cores

- Use a [ficha de entrada e o guia de texto](references/dados-e-textos.md). Para uma vaga real, confirme os dados essenciais ausentes ou ambíguos. Se o valor da bolsa estiver pendente, confirme o valor ou a redação aprovada para divulgação. Registre condições por unidade quando houver diferenças.
- Use somente os campos previstos pelo modelo e informações documentadas na fonte da vaga ou autorizadas pelo solicitante. Se faltar um dado obrigatório, confirme-o antes de exportar. Omitir campos opcionais sem dados é suficiente. Gere dados fictícios somente quando o solicitante pedir um exemplo genérico ou autorizar esses dados.
- Use as cores solicitadas para a vaga. Se ainda não tiverem sido informadas, pergunte antes de definir a paleta. Se forem solicitadas várias cores, use a principal para as formas e os textos da arte. O modelo deriva os tons claros e escuros da mesma cor. Garanta contraste e use a mesma paleta em todas as peças da vaga.

## 2. Monte a composição

| Peça | Dimensões | Proporção |
|---|---|---|
| Story | 1080 × 1920 px | 9:16 |

- Abra o modelo HTML e use sua estrutura e suas formas como base obrigatória. Salve uma cópia como `story.html`. Preencha os campos com os dados documentados ou autorizados. Acrescente selos, avisos, frases extras ou chamadas, inclusive “Exemplo fictício” acima do título, somente quando o solicitante autorizar explicitamente o texto e sua inclusão.
- Preserve o fundo claro contínuo no lado esquerdo. Concentre as diagonais na direita e reserve a grade discreta ao painel escuro do canto superior direito. Mantenha o título e as informações sobre a área clara.
- Alinhe à esquerda o título “Vaga de Estágio” em uma linha (81 px), o traço horizontal curto e a função em negrito (54 px). Deixe a função quebrar naturalmente quando o nome exceder a largura da coluna. Depois, coloque o concedente em negrito (48 px), a cidade/UF com o ícone de localização vazado e outro traço curto. Abaixo, disponha curso, bolsa e horário em três linhas com ícone à esquerda, rótulo em peso regular e valor em negrito.
- Use os quatro SVGs embutidos no modelo e também nas revisões de artes anteriores. Preserve os caminhos, o `viewBox`, as dimensões da classe `.icon` e o traço arredondado de cada ícone. A cor acompanha a paleta por `currentColor`.
- Adapte a paleta pelas variáveis CSS `--hue` e `--saturation`. Preserve as diferenças de luminosidade, as formas, a hierarquia, os contornos e a ordem das camadas. Ao revisar artes antigas, use a composição do modelo atual. Confira o PNG lado a lado com o modelo antes de entregar.
- Preserve a faixa diagonal inferior e o rodapé escuro recortado, com topo horizontal no centro e rampas diagonais nas laterais conforme o modelo. Centralize o [logo oficial da FAEPEN](assets/faepen-logo.png) no centro do trecho horizontal da faixa escura (x = 516 px, y = 1800 px), com 420 px de largura, preservando cores, proporções e o branco interno.
- Use um retrato adulto original em PNG transparente de 1024 × 1536 px, com a cabeça inteira visível, incluindo o cabelo, e margem na borda direita. O enquadramento do personagem é fixo em todas as vagas. As coordenadas abaixo são relativas ao canto superior esquerdo da arte e correspondem à caixa do PNG, incluindo as margens transparentes.

  | Peça | X | Y | Largura | Altura |
  |---|---:|---:|---:|---:|
  | Story | 534 px | 397 px | 720 px | 1080 px |

- Prepare o retrato dentro da tela transparente antes de inseri-lo. Use como referência o topo da cabeça em torno de y = 410 px, o centro do rosto em torno de x = 885 px e a borda esquerda da silhueta do tronco em torno de x = 546 px. O tronco ocupa a lateral direita e é recortado pela borda da arte. Se a cabeça, o cabelo ou as orelhas encostarem na borda do Story, ou se o retrato encobrir o texto, reposicione ou reduza a pessoa proporcionalmente dentro do PNG transparente. Preserve as coordenadas e as dimensões da caixa do retrato e do rodapé no HTML. Exporte novamente e confirme que há espaço visível entre a cabeça inteira e a borda direita e entre a silhueta e o texto. Posicione o retrato à frente das formas superiores e da diagonal inferior colorida. Mantenha a faixa escura do rodapé acima do retrato. Preserve o retrato nas revisões da mesma vaga, salvo pedido de troca.

## 3. Distribua cursos, horários e unidades

- Use **Curso** para uma formação e **Cursos** para mais de uma. Escreva os nomes completos e separe dois ou mais cursos por vírgula e espaço, inclusive antes do último. Se a lista exceder o espaço, use uma peça complementar e inclua a lista completa na legenda.
- Use sempre o rótulo **Bolsa + vale-transporte** na arte e na legenda. Exiba apenas o valor total confirmado da bolsa, no padrão `R$1.300,00`, sem espaço após R$, com ponto como separador de milhar e com vírgula seguida de dois dígitos de centavos, inclusive quando forem zero. Exemplos: `R$1.000,00` e `R$1.000,50`. Exclua benefícios discriminados desse valor. Se a fonte informar apenas um valor combinado, confirme o valor da bolsa antes de preencher o campo.
- Use o título **HORÁRIOS** na arte e na legenda. Na linha abaixo, abrevie os dias da semana com ponto e separe os dias da faixa de horário com dois-pontos e um espaço, como em `Seg. a sex.: 12h às 17h`. Preserve todos os dias e intervalos confirmados.
- Para uma unidade, use o campo de localização. Quando várias unidades compartilharem as condições, mostre os dados comuns uma vez e use um bloco **Unidades** se houver espaço. Quando as condições variarem ou faltar espaço, use peça complementar no mesmo formato e com a mesma paleta. Associe a cada unidade a cidade e UF e as condições correspondentes. Repita essas associações na legenda.

## 4. Escreva, exporte e confira

1. Use a pasta indicada pelo usuário. Como padrão, trabalhe em `docs/vagas/<slug>/`, com nome em minúsculas, sem acentos e com hífens.
2. Crie o HTML editável com texto real, estilos que permitam trocar a paleta e imagens por caminhos relativos. Mantenha o logo e o retrato na pasta de entrega.
3. Escreva a legenda a partir dos mesmos dados confirmados. Use a redação da [ficha de texto](references/dados-e-textos.md).
4. Exporte `story.html` como `story.png` em 1080 × 1920 px. Exporte também as peças complementares, quando houver. Use `scripts/html_to_png.sh <html> <png> <largura> <altura>` com Chrome ou Chromium. No Windows, use um shell compatível com Bash ou o navegador em modo sem interface.
5. Abra as peças exportadas. Confira dimensões, contraste, grafia, campos e alinhamento. Verifique a hierarquia entre título e função, a linha divisória, a posição e a escala fixas do retrato, o enquadramento visível do personagem, o encaixe dos horários e o logo inteiro dentro da faixa. Compare os quatro ícones com o modelo e confira se todos os traços estão completos e proporcionais. Confirme o rótulo literal **Bolsa + vale-transporte** no Story e na legenda. Abra os HTMLs para confirmar que carregam o retrato e o logo. Confira cada texto da arte e da legenda com o modelo e a fonte da vaga ou a autorização do solicitante.
6. Entregue os PNGs, os HTMLs editáveis, o retrato, o logo e `legenda.txt`. Inclua os complementos quando houver.
