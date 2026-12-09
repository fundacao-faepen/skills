---
name: vaga-instagram
description: Cria e adapta artes de vagas de estágio da Fundação FAEPEN para Feed e Stories no Instagram. Use para montar o modelo HTML com retrato recortado e faixas diagonais e entregar os PNGs, HTMLs editáveis e a legenda.
---

# Vaga de estágio no Instagram — FAEPEN

Use esta skill para transformar os dados de uma vaga, recebidos por e-mail, WhatsApp ou texto livre, em artes de Feed (1080 × 1350), Story (1080 × 1920) e legenda. O fluxo usa como base a [skill oficial da FAEPEN](https://github.com/fundacao-faepen/skills/blob/main/.agents/skills/vaga-instagram/SKILL.md), com um modelo HTML próprio para a composição com retrato.

## Formatos fixos do Instagram

| Peça | Dimensões | Proporção | Classe do HTML |
|---|---|---|---|
| Feed | 1080 × 1350 px | 4:5 | `feed` |
| Story | 1080 × 1920 px | 9:16 | `story` |

O fluxo padrão gera os dois PNGs e a legenda. As peças complementares usam as mesmas dimensões do formato correspondente. Exporte cada versão a partir do seu HTML, com a área reservada ao adesivo no Story. Estes são os formatos previstos pela skill.

## Regras da arte

- Use [o modelo HTML](assets/vaga.html). A composição reúne a coluna de informações à esquerda, o retrato à direita, as faixas diagonais com cantos arredondados, a grade discreta e o rodapé.
- Preserve a ordem: título do estágio, função em destaque, concedente, cidade com ícone de localização, cursos, bolsa e benefícios, horário e, quando necessário, unidades.
- Use [o logo oficial](assets/faepen-logo.png) em suas cores originais como único elemento do rodapé do Feed e do Story. Identifique o concedente pelo nome na coluna de informações.
- Atribua uma paleta à vaga. Use os mesmos valores de cor no Feed, no Story e nas peças complementares da mesma vaga. Escolha outra paleta para diferenciar outra vaga.
- Use uma pessoa adulta diferente em cada peça que tiver retrato, inclusive entre Feed e Story. O retrato deve ser um PNG transparente, separado e substituível no HTML como um elemento `img`.
- Reserve espaço para o adesivo de link no Story. Deixe o endereço específico da vaga, as hashtags e a modalidade na legenda. O modelo mantém a área livre de botão de inscrição e do selo “Programa de Estágio”.

## 1. Extraia os dados

Use a [ficha de entrada e o guia de redação](references/dados-e-textos.md) para preencher os campos do HTML. Identifique função ou área, concedente, cidade e UF, cursos, bolsa, benefícios, dias e horários. Registre modalidade, quantidade e link quando informados.

Quando o pedido informar uma área e o cargo estiver em aberto, use a área no destaque. Use o bloco Curso ou Cursos para as formações aceitas. Em adaptações, aplique os dados mais recentes e preserve os demais campos confirmados conforme a vaga indicada como base.

## 2. Confirme os dados essenciais

Pergunte pelos dados essenciais que faltarem e pelos pontos ambíguos que afetem a divulgação. Se a bolsa não tiver valor informado, confirme se o concedente vai fornecer o valor ou se a publicação deve sair com uma descrição genérica aprovada pelo usuário. Confirme a associação de cada horário, curso e benefício à unidade correspondente. Use informações parciais sobre benefícios sem atribuir um tipo que o usuário não informou.

Se o link da vaga ainda estiver pendente, use `[INSERIR LINK DA VAGA NA PUBLICAÇÃO]` na legenda.

## 3. Distribua cursos e locais

- Para vários cursos, organize os nomes completos em linhas legíveis. Use “ou” quando a vaga indicar que as formações são alternativas. Se a lista não couber, direcione para a próxima peça e repita a lista completa na legenda.
- Para uma unidade, use o campo de localização. Para duas ou três unidades com condições compartilhadas, use o bloco **Unidades** se os nomes couberem com boa leitura. Mostre os dados compartilhados uma vez.
- Para várias cidades, mais de três unidades ou condições diferentes por local, use uma peça complementar sempre que necessário. Identifique a vaga e escreva cada unidade com cidade/UF, cursos, horário, bolsa ou benefícios que se apliquem a ela. Repita as associações na legenda.
- Use o mesmo HTML e a mesma paleta na peça complementar. A classe `lista` amplia a coluna e oculta o retrato quando o espaço for necessário. Organize os complementos em sequência nos Stories e no carrossel do Feed.

## 4. Monte e renderize o HTML

1. Trabalhe em `docs/vagas/<slug>/` — use um nome em minúsculas, sem acentos e com hífens — ou na pasta que o usuário indicar. Copie `assets/vaga.html` para `feed.html` e `story.html` e selecione as classes `feed` e `story`.
2. Preencha os campos com texto escapado para HTML. Use `<br>` para as quebras intencionais e remova o bloco opcional se estiver vazio.
3. Prepare cada retrato em PNG, preferencialmente em uma tela 4:5 com a pessoa na faixa direita e o restante transparente. Verifique o enquadramento no Feed e no Story. Coloque as imagens na pasta dos HTMLs e use caminhos relativos.
4. Use as variáveis CSS para editar a paleta e os elementos SVG para editar as formas. Os textos, o retrato e o logo devem permanecer acessíveis no HTML.

```bash
scripts/html_to_png.sh <pasta>/feed.html <pasta>/feed.png 1080 1350
scripts/html_to_png.sh <pasta>/story.html <pasta>/story.png 1080 1920
```

O script usa Chrome ou Chromium. No Windows, use um shell compatível com Bash ou renderize com o navegador em modo sem interface, nas mesmas dimensões.

## 5. Confira cada peça

Abra os PNGs e confira dimensões, valores, horários, grafia, contraste e logo. Verifique se título, cursos e demais dados cabem sem cortes e se o Story tem espaço para o adesivo. Confirme que as peças da vaga compartilham a paleta, que os personagens são diferentes e que os PNGs de retrato têm transparência real. Abra os HTMLs de entrega para validar que as imagens carregam separadamente.

## 6. Escreva a legenda

```text
📢 {TITULO} | {FUNCAO}

A Fundação FAEPEN divulga {vaga/vagas} de estágio em {CONCEDENTE}, em {LOCAL}.

🎓 {Curso ou Cursos}: {CURSOS}
💰 {Bolsa e benefícios}: {BOLSA}
🕐 Horário: {HORARIO}
📍 {LOCAL}

👉 Inscreva-se: {LINK ou [INSERIR LINK DA VAGA NA PUBLICAÇÃO]}

#estagio #vagadeestagio #estagiario #faepen #{cidade} #estagio{cidade}
```

Inclua as unidades e suas condições quando houver mais de uma. Indique a peça complementar quando ela existir. Inclua modalidade somente quando fornecida. Use hashtags em minúsculas e sem acentos e acrescente de duas a quatro relacionadas à área. Mencione o adesivo do Story como disponível só depois de confirmar que foi aplicado.

## 7. Entregue os arquivos

Entregue `feed.png`, `story.png` e `legenda.txt`, junto com os HTMLs editáveis e seus retratos em PNG separado. Inclua os complementos quando houver e o logo se for usado por caminho relativo. Quando o usuário pedir apenas Feed ou Story, entregue apenas o formato solicitado. Mantenha juntos os HTMLs e os arquivos que eles referenciam. No Story, indique onde inserir o adesivo de link na publicação.

## Casos para validar

- Vaga com um curso: o rótulo fica no singular e todos os dados cabem no modelo.
- Vaga com vários cursos e locais: os nomes aparecem completos, e cada unidade mantém seus próprios horários e benefícios.
- Feed e Story da mesma vaga: mesma paleta e personagens diferentes, com arquivos transparentes e substituíveis.
- Vagas diferentes: cada conjunto pode ter uma paleta própria, preservando a composição e o logo oficial.
