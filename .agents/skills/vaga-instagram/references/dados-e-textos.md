# Dados da vaga e redação da arte

## Ficha de entrada

Preencha esta ficha a partir da mensagem do usuário ou de uma vaga anterior que ele tenha indicado como base. Use-a para identificar campos pendentes.

| Dado de entrada | O que registrar |
|---|---|
| Função ou área | Use o cargo informado (por exemplo, “Auxiliar de Sala”) ou, quando a vaga for apresentada por área, use a área no destaque (por exemplo, “Setor Financeiro” ou “Área Contábil”). Registre separadamente do curso exigido. |
| Concedente | Nome oficial da organização que oferece a vaga. |
| Cidade e UF | Local da vaga. Quando houver mais de um local, identifique cada cidade ou unidade. |
| Curso(s) aceito(s) | Nome de cada formação. Normalize “Contabilidade” para “Ciências Contábeis” quando se referir ao curso. |
| Bolsa | Valor confirmado ou indicação de que o valor não será divulgado. |
| Benefício(s) | Nome e valor de cada benefício quando fornecidos. Se vier apenas o valor, registre-o como benefício sem atribuir um tipo. |
| Dias e horário | Dias da semana e horário de início e término. Associe os horários às respectivas unidades quando forem diferentes. |
| Quantidade de vagas | Use singular ou plural conforme a quantidade informada. Evite atribuir uma quantidade que a fonte não declara. |
| Modalidade | Registre presencial, híbrido ou remoto conforme informado. Use na legenda. |
| Link de inscrição | Use o endereço específico da vaga na legenda e no adesivo de Story. Se estiver pendente, use o marcador na legenda. |

### Campos do HTML

| Campo | Preenchimento |
|---|---|
| `{{TITULO}}` | “Vaga de Estágio Remunerado” quando houver bolsa confirmada e divulgável, ou “Vaga de Estágio” quando o valor não for divulgado. Use “Vagas” quando houver mais de uma abertura confirmada. Em adaptações, preserve o título solicitado. Use até duas linhas. |
| `{{FUNCAO}}` | Nome da função ou da área. Quando o pedido nomear uma área e não informar um cargo específico, use a área no destaque. |
| `{{CONCEDENTE}}` | Nome oficial do concedente. |
| `{{LOCAL}}` | Cidade e UF, quando fornecidas. Para vários locais, consulte a seção de cursos e locais do SKILL.md. |
| `{{ROTULO_CURSOS}}`, `{{CURSOS}}` | Use “Curso” ou “Cursos” e escreva os nomes completos das formações aceitas. |
| `{{ROTULO_BOLSA}}`, `{{BOLSA}}` | Informe bolsa e benefícios confirmados. Quando os valores forem separados, mantenha-os em linhas distintas, se necessário. |
| `{{HORARIO}}` | Dias e horários confirmados. Quando precisar quebrar, separe os dias do intervalo de horas. |
| `{{UNIDADES}}` | Bloco opcional de unidades, no mesmo nível de cursos, bolsa e horário. |
| `{{FORMATO}}`, `{{RETRATO}}`, `{{LOGO}}` | Classe do formato e origens das imagens, conforme as instruções de montagem no SKILL.md. |

Normalize abreviaturas informais quando o significado for claro, como “VT” para “vale-transporte”.

### Como preencher função, área e curso

- A regra vale para qualquer área ou formação. Se houver cargo informado, ele ocupa o destaque. Se o pedido nomear uma área e o cargo estiver em aberto, use a área no destaque. O bloco **Curso** ou **Cursos** recebe as formações aceitas.
- Se o pedido mencionar só uma formação no contexto de uma vaga já definida, atualize o curso e preserve a função confirmada. Em uma vaga nova apresentada por área, use a nova área no destaque. Reaproveite a função de outra vaga quando o usuário também a indicar para a nova.
- Aplique a normalização de nomes quando a equivalência for clara. Quando o termo identificar várias formações possíveis, como “TI”, “Engenharia” ou “Saúde”, preserve a redação se foi fornecida como requisito geral. Confirme a formação específica se ela for necessária para divulgar o requisito corretamente.

| Informação recebida | Destaque | Campo Curso ou Cursos |
|---|---|---|
| Vaga na área contábil para Contabilidade | Área Contábil | Ciências Contábeis |
| Vaga na área administrativa para Administração | Área Administrativa | Administração |
| Vaga na área de TI para Sistemas de Informação ou Ciência da Computação | Área de TI | Sistemas de Informação ou Ciência da Computação |
| Auxiliar de Sala para Pedagogia | Auxiliar de Sala | Pedagogia |
| Estágio na área de comunicação para Jornalismo ou Publicidade e Propaganda | Área de Comunicação | Jornalismo ou Publicidade e Propaganda |

Os exemplos demonstram o preenchimento. Use as formações confirmadas para cada vaga, inclusive quando uma área admitir vários cursos.

### Regra geral para todo o texto

1. **Parta dos dados da vaga.** Em cada campo, use primeiro a informação mais recente e explícita. Se o usuário apontar uma vaga anterior como base, reaproveite os campos que ele autorizou e aplique as mudanças pedidas. A imagem de referência orienta o layout. Os textos de exemplo da skill servem para demonstrar o preenchimento.
2. **Mantenha cada dado no campo certo.** Separe cargo ou área de formação, concedente de unidade, bolsa de benefício, dias de faixa horária e link do endereço institucional. Só mostre uma condição como compartilhada quando ela valer para todos os locais listados.
3. **Padronize a escrita em português do Brasil.** Corrija grafia, acentos e espaços sem mudar o sentido. Use singular ou plural conforme a quantidade informada, nomes oficiais de cursos e organizações, cidade/UF quando fornecida, valores como `R$ 1.250,00` e horários como `das 12h às 18h`. Para dias, cursos, locais, condições e valores, preserve a relação indicada na fonte. Use abreviaturas que tenham significado claro ou que o usuário tenha aprovado.
4. **Trate campos ausentes conforme a finalidade.** Confirme o que for essencial para publicar. Oculte os blocos opcionais que não se apliquem. Em rascunhos, identifique explicitamente os campos pendentes. Na legenda, use o marcador previsto enquanto faltar o link.
5. **Ajuste ao espaço preservando o conteúdo.** Use os comprimentos da skill original como referência inicial de revisão: cerca de 22 caracteres para função, 32 para concedente, 18 para localização, 70 para cursos, 70 para bolsa e benefícios e 44 para horário. O encaixe real no HTML é o critério final. Ajuste primeiro as quebras e preserve juntos nomes de cursos e unidades, valores com moeda e intervalos de horário. Mantenha o título em até duas linhas. Se o texto ainda ficar ilegível, encaminhe o detalhamento para uma peça complementar ou proponha uma abreviação para aprovação.
6. **Mantenha coerência entre as peças.** Use os mesmos dados confirmados no Feed, no Story e na legenda. Adapte as quebras ao formato e mantenha o detalhamento na legenda ou no complemento quando precisar de mais espaço. Deixe apenas o logo oficial no rodapé das duas artes.
