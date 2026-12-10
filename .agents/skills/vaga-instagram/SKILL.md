---
name: vaga-instagram
description: Monta artes originais de vagas de estágio da Fundação FAEPEN para Feed e Stories do Instagram. Entrega PNGs, HTMLs editáveis, retrato separado e legenda.
---

# Vaga de estágio no Instagram — FAEPEN

Crie cada vaga a partir dos dados recebidos e da estrutura abaixo. Parta sempre do [modelo HTML oficial](references/modelo-arte.html), que fixa a estrutura visual do Feed e do Story. Use essa mesma estrutura em todas as vagas, reais ou fictícias, independentemente de área, concedente, localidade ou paleta. O conteúdo, a paleta e o retrato variam por vaga. Gere os arquivos preenchendo o modelo. Em uma revisão da mesma vaga, edite os arquivos da própria vaga e preserve os dados e as escolhas já confirmados.

## 1. Reúna os dados e as cores

- Use a [ficha de entrada e o guia de texto](references/dados-e-textos.md). Para uma vaga real, confirme os dados essenciais ausentes ou ambíguos. Se o valor da bolsa estiver pendente, confirme o valor ou a redação aprovada para divulgação. Registre condições por unidade quando houver diferenças.
- Use somente os campos previstos pelo modelo e informações documentadas na fonte da vaga ou autorizadas pelo solicitante. Se faltar um dado obrigatório, confirme-o antes de exportar. Omitir campos opcionais sem dados é suficiente. Gere dados fictícios somente quando o solicitante pedir um exemplo genérico ou autorizar esses dados.
- Use as cores solicitadas para a vaga. Se ainda não tiverem sido informadas, pergunte antes de definir a paleta. Se forem solicitadas várias cores, use a principal para as formas e os textos da arte. O modelo deriva os tons claros e escuros da mesma cor. Garanta contraste e use a mesma paleta em todas as peças da vaga.

## 2. Monte a composição

| Peça | Dimensões | Proporção |
|---|---|---|
| Feed | 1080 × 1350 px | 4:5 |
| Story | 1080 × 1920 px | 9:16 |

- Abra o modelo HTML e use sua estrutura e suas formas como base obrigatória. Salve duas cópias com `{{FORMATO}}` preenchido como `feed` e `story`. Preencha os campos com os dados documentados ou autorizados. Acrescente selos, avisos, frases extras ou chamadas, inclusive “Exemplo fictício” acima do título, somente quando o solicitante autorizar explicitamente o texto e sua inclusão.
- Preserve o fundo claro contínuo no lado esquerdo. Concentre as diagonais na direita e reserve a grade discreta ao painel escuro do canto superior direito. Mantenha o título e as informações sobre a área clara.
- Alinhe à esquerda o título “Vaga de Estágio” em uma linha (72 px), o traço horizontal curto e a função em negrito (46 px). Deixe a função quebrar naturalmente quando o nome exceder a largura da coluna. Depois, coloque o concedente em negrito (42 px), a cidade/UF com o ícone de localização vazado e outro traço curto. Abaixo, disponha curso, bolsa e horário em três linhas com ícone à esquerda, rótulo em peso regular e valor em negrito.
- Use os quatro SVGs embutidos no modelo nos dois formatos e também nas revisões de artes anteriores. Preserve os caminhos, o `viewBox`, as dimensões da classe `.icon` e o traço arredondado de cada ícone. A cor acompanha a paleta por `currentColor`.
- Adapte a paleta pelas variáveis CSS `--hue` e `--saturation`. Preserve as diferenças de luminosidade, as formas, a hierarquia, os contornos e a ordem das camadas nos dois formatos. Ao revisar artes antigas, use a composição do modelo atual. Confira o PNG lado a lado com o modelo antes de entregar.
- Preserve a faixa diagonal inferior e o rodapé escuro recortado, com topo horizontal no centro e rampas diagonais nas laterais conforme o modelo. Centralize o [logo oficial da FAEPEN](assets/faepen-logo.png) na faixa, preservando cores, proporções e o branco interno.
- Use um retrato adulto original em PNG transparente de 1024 × 1536 px, com o rosto inteiro visível. O enquadramento do personagem é fixo em todas as vagas. As coordenadas abaixo são relativas ao canto superior esquerdo da arte e correspondem à caixa do PNG, incluindo as margens transparentes.

  | Peça | X | Y | Largura | Altura |
  |---|---:|---:|---:|---:|
  | Feed | 542 px | 182 px | 642 px | 963 px |
  | Story | 542 px | 348 px | 642 px | 963 px |

- Prepare o retrato dentro da tela transparente antes de inseri-lo. Use como referência o topo da cabeça em torno de y = 192 px no Feed e y = 358 px no Story, o centro do rosto em torno de x = 855 px e a borda esquerda da silhueta do tronco em torno de x = 546 px. O tronco ocupa a lateral direita e é recortado pela borda da arte e pela diagonal inferior. Use o mesmo PNG nos dois formatos. Se o personagem sair desse enquadramento ou encobrir texto, corrija a escala e o recorte no PNG, mantendo a proporção, e preserve as coordenadas e dimensões do modelo. Posicione o retrato à frente das formas superiores e atrás da diagonal inferior. Preserve o retrato nas revisões da mesma vaga, salvo pedido de troca.

## 3. Distribua cursos, horários e unidades

- Use **Curso** para uma formação e **Cursos** para mais de uma. Escreva os nomes completos e separe dois ou mais cursos por vírgula e espaço, inclusive antes do último. Se a lista exceder o espaço, use uma peça complementar e inclua a lista completa na legenda.
- Use sempre o rótulo **Bolsa + vale-transporte** na arte e na legenda. Exiba apenas o valor total confirmado da bolsa, sem espaço após R$, sem separador de milhar e sem centavos quando forem zero. Exemplos: `R$1000` e `R$1000,50`. Exclua benefícios discriminados desse valor. Se a fonte informar apenas um valor combinado, confirme o valor da bolsa antes de preencher o campo.
- Abrevie os dias da semana com ponto e coloque a faixa de horário na sequência, na mesma linha quando couber. Preserve todos os dias e intervalos confirmados.
- Para uma unidade, use o campo de localização. Quando várias unidades compartilharem as condições, mostre os dados comuns uma vez e use um bloco **Unidades** se houver espaço. Quando as condições variarem ou faltar espaço, use peça complementar no mesmo formato e com a mesma paleta. Associe a cada unidade a cidade e UF e as condições correspondentes. Repita essas associações na legenda.

## 4. Escreva, exporte e confira

1. Use a pasta indicada pelo usuário. Como padrão, trabalhe em `docs/vagas/<slug>/`, com nome em minúsculas, sem acentos e com hífens.
2. Crie o HTML editável com texto real, estilos que permitam trocar a paleta e imagens por caminhos relativos. Mantenha o logo e o retrato na pasta de entrega. Use `feed.html` e `story.html` para os respectivos formatos.
3. Escreva a legenda a partir dos mesmos dados confirmados. Use a redação da [ficha de texto](references/dados-e-textos.md).
4. Exporte cada HTML para PNG nas dimensões do formato. Use `scripts/html_to_png.sh <html> <png> <largura> <altura>` com Chrome ou Chromium. No Windows, use um shell compatível com Bash ou o navegador em modo sem interface.
5. Abra as peças exportadas. Confira dimensões, contraste, grafia, campos e alinhamento. Verifique a hierarquia entre título e função, a linha divisória, a posição e a escala fixas do retrato, o enquadramento visível do personagem, o encaixe dos horários e o logo inteiro dentro da faixa. Compare os quatro ícones com o modelo e confira se todos os traços estão completos e proporcionais. Confirme o rótulo literal **Bolsa + vale-transporte** no Feed, no Story e na legenda. Abra os HTMLs para confirmar que carregam o retrato e o logo. Confira cada texto da arte e da legenda com o modelo e a fonte da vaga ou a autorização do solicitante.
6. Entregue os PNGs, os HTMLs editáveis, o retrato, o logo e `legenda.txt`. Quando o usuário pedir somente um formato, exporte apenas esse formato. Inclua os complementos quando houver.
