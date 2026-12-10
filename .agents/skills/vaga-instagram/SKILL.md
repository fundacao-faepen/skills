---
name: vaga-instagram
description: Monta artes originais de vagas de estágio da Fundação FAEPEN para Feed e Stories do Instagram. Entrega PNGs, HTMLs editáveis, retrato separado e legenda.
---

# Vaga de estágio no Instagram — FAEPEN

Crie cada vaga a partir dos dados recebidos e da estrutura abaixo. Monte o HTML e a composição do zero para cada vaga distinta. Em uma revisão da mesma vaga, edite os arquivos da própria vaga e preserve os dados e as escolhas já confirmados.

## 1. Reúna os dados e as cores

- Use a [ficha de entrada e o guia de texto](references/dados-e-textos.md). Para uma vaga real, confirme os dados essenciais ausentes ou ambíguos. Se o valor da bolsa estiver pendente, confirme o valor ou a redação aprovada para divulgação. Registre condições por unidade quando houver diferenças.
- Para um exemplo genérico, preencha a arte e a legenda com dados fictícios, realistas e coerentes. Identifique ambas como exemplo. Preencha função ou área, concedente fictício, cidade e UF, formações, bolsa e benefícios, dias e horário.
- Use as cores solicitadas para a vaga. Se ainda não tiverem sido informadas, pergunte antes de definir a paleta. Desenvolva tons coerentes para o fundo claro, as faixas diagonais, o rodapé e os textos. Garanta contraste e use a mesma paleta em todas as peças da vaga.

## 2. Monte a composição

| Peça | Dimensões | Proporção |
|---|---|---|
| Feed | 1080 × 1350 px | 4:5 |
| Story | 1080 × 1920 px | 9:16 |

- Organize a arte com a coluna de texto à esquerda, o retrato à direita, as faixas diagonais com cantos arredondados, uma grade discreta e a faixa inferior. Ajuste a faixa superior para deixar espaço livre ao redor do título.
- Use **Vaga de Estágio** como título padrão, maior e em negrito. Abaixo dele, coloque uma linha divisória e a função ou área em negrito e em tamanho menor. Preencha a segunda linha com o nome da função ou área. Use outro título quando solicitado explicitamente.
- Mostre, nesta ordem, o nome do concedente, cidade e UF com ícone de localização, uma divisória e os blocos de curso, bolsa e horário. Use ícones para identificar os blocos. Distribua o conteúdo pelo espaço útil e ajuste os tamanhos e os espaçamentos para que as informações permaneçam legíveis e afastadas do retrato.
- Use o [logo oficial da FAEPEN](assets/faepen-logo.png) como único elemento do rodapé. Preserve as cores, as proporções e o branco interno do arquivo original. Centralize-o horizontalmente na arte e verticalmente na faixa inferior.
- Crie um personagem adulto original para cada vaga distinta, inclusive entre vagas da mesma categoria. Prepare o retrato em PNG com fundo transparente, como arquivo separado e substituível. Ajuste a escala e a posição ao espaço da direita, mantenha o rosto inteiro visível e preserve distância da coluna de texto.
- Use a mesma composição geral, paleta, informações e retrato no Feed e no Story. Adapte dimensões, enquadramento e espaçamento a cada formato. Em revisões da mesma vaga, preserve o personagem, salvo pedido de troca.

## 3. Distribua cursos, horários e unidades

- Use **Curso** para uma formação e **Cursos** para mais de uma. Escreva os nomes completos e use “ou” quando as formações forem alternativas. Se a lista exceder o espaço, use uma peça complementar e inclua a lista completa na legenda.
- Use **Bolsa** quando houver apenas bolsa. Use **Bolsa + benefício** quando a fonte informar um único valor combinado e apresente apenas o valor monetário. Use **Bolsa e benefícios** quando houver condições discriminadas e preserve a relação entre cada valor e benefício.
- Abrevie os dias da semana com ponto e coloque a faixa de horário na sequência, na mesma linha quando couber. Preserve todos os dias e intervalos confirmados.
- Para uma unidade, use o campo de localização. Quando várias unidades compartilharem as condições, mostre os dados comuns uma vez e use um bloco **Unidades** se houver espaço. Quando as condições variarem ou faltar espaço, use peça complementar no mesmo formato e com a mesma paleta. Associe a cada unidade a cidade e UF e as condições correspondentes. Repita essas associações na legenda.

## 4. Escreva, exporte e confira

1. Use a pasta indicada pelo usuário. Como padrão, trabalhe em `docs/vagas/<slug>/`, com nome em minúsculas, sem acentos e com hífens.
2. Crie o HTML editável com texto real, estilos que permitam trocar a paleta e imagens por caminhos relativos. Mantenha o logo e o retrato na pasta de entrega. Use `feed.html` e `story.html` para os respectivos formatos.
3. Escreva a legenda a partir dos mesmos dados confirmados. Use a redação da [ficha de texto](references/dados-e-textos.md).
4. Exporte cada HTML para PNG nas dimensões do formato. Use `scripts/html_to_png.sh <html> <png> <largura> <altura>` com Chrome ou Chromium. No Windows, use um shell compatível com Bash ou o navegador em modo sem interface.
5. Abra as peças exportadas. Confira dimensões, contraste, grafia, campos e alinhamento. Verifique a hierarquia entre título e função, a linha divisória, o espaço para o retrato, o encaixe dos horários e o logo inteiro dentro da faixa. Abra os HTMLs para confirmar que carregam o retrato e o logo. Em exemplos, confira a identificação e o preenchimento completo dos campos.
6. Entregue os PNGs, os HTMLs editáveis, o retrato, o logo e `legenda.txt`. Quando o usuário pedir somente um formato, exporte apenas esse formato. Inclua os complementos quando houver.
