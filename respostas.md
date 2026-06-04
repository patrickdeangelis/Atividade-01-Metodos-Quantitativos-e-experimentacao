# Atividade 1 - Métodos Quantitativos e Experimentação

Análise das bases CAPES/Sucupira de cursos e discentes da pós-graduação stricto sensu brasileira, no período de 2021 a 2024.

## Q1: Qual a proporção de instituições públicas e privadas na pós-graduação stricto sensu brasileira entre 2021 e 2024? Existe variação entre regiões e áreas do conhecimento?

Para responder à Q1, considerei a base de cursos e contei instituições únicas por ano, usando `CD_ENTIDADE_CAPES` como identificador institucional e `DS_DEPENDENCIA_ADMINISTRATIVA` para classificar instituições públicas e privadas.

Entre 2021 e 2024, instituições públicas ficaram ligeiramente acima das privadas na pós-graduação stricto sensu brasileira. A proporção pública passou de aproximadamente 52,0% em 2021 para 53,3% em 2024. No mesmo período, as instituições privadas passaram de cerca de 48,0% para 46,7%.

Há variação regional relevante. Em 2024, a presença pública foi majoritária no Norte, Centro-Oeste e Nordeste. No Sudeste, a distribuição ficou praticamente equilibrada. No Sul, as instituições privadas foram maioria.

Também há variação por grande área do conhecimento. Em 2024, instituições públicas predominaram fortemente em Ciências Biológicas, Linguística, Letras e Artes, Ciências Exatas e da Terra e Ciências Agrárias. A principal exceção foi Ciências Sociais Aplicadas, em que as instituições privadas foram maioria.

![Q1 - Proporção Brasil](outputs/figures/q1_brasil_publica_privada.png)

![Q1 - Região 2024](outputs/figures/q1_regiao_2024_publica_privada.png)

![Q1 - Área 2024](outputs/figures/q1_area_2024_publica_privada.png)

## Q2: Existe relação entre o conceito CAPES dos programas, o tempo médio de titulação e as taxas de evasão discente?

Para a Q2, usei a base de discentes e agreguei os indicadores no nível programa-ano. A evasão foi definida como situação discente igual a `DESLIGADO` ou `ABANDONOU`. O tempo médio de titulação foi calculado apenas para discentes `TITULADO` com `QT_MES_TITULACAO > 0`. Conceitos não numéricos foram excluídos das correlações.

Há associação bivariada entre conceito CAPES, tempo médio de titulação e evasão, mas as magnitudes são diferentes. A relação mais clara é entre conceito CAPES e tempo médio de titulação: programas com conceitos mais altos tendem a apresentar maior tempo médio de titulação. A correlação de Spearman entre conceito e tempo médio foi de 0,528. Essa associação não deve ser interpretada como efeito causal do conceito, pois a análise não controla diferenças de área, modalidade ou composição entre mestrado e doutorado.

A relação entre conceito CAPES e evasão foi negativa, mas fraca. A correlação de Spearman foi de -0,082, indicando que conceitos mais altos tendem a ter evasão menor, mas com associação pequena. A relação entre tempo médio de titulação e evasão também foi muito fraca, com correlação de -0,054.

Assim, a conclusão mais prudente é que o conceito CAPES se associa mais ao tempo de titulação do que à evasão.

![Q2 - Evasão por conceito](outputs/figures/q2_taxa_evasao_por_conceito.png)

![Q2 - Tempo de titulação por conceito](outputs/figures/q2_tempo_titulacao_por_conceito.png)

## Q3: Existe diferença significativa no perfil discente entre programas acadêmicos e profissionais considerando idade média, tempo médio de titulação e situação discente?

Sim. Há diferenças estatisticamente significativas entre programas acadêmicos e profissionais nos três aspectos analisados.

Estudantes de programas profissionais são, em média, mais velhos. A idade média foi de 34,18 anos nos programas acadêmicos e 38,81 anos nos profissionais. A idade foi aproximada por `AN_BASE - AN_NASCIMENTO_DISCENTE`.

O tempo médio de titulação também difere. Entre titulados com tempo positivo registrado, programas acadêmicos tiveram média de 37,24 meses, enquanto programas profissionais tiveram média de 29,26 meses.

Na situação discente, programas profissionais apresentaram proporções maiores de abandono e desligamento. Já a categoria `MUDANÇA DE NÍVEL SEM DEFESA` apareceu quase exclusivamente nos programas acadêmicos. Os testes estatísticos indicaram diferenças significativas, com `p < 0,001`, mas o tamanho de efeito para situação discente foi pequeno; portanto, a diferença existe, mas não deve ser superinterpretada.

![Q3 - Idade por modalidade](outputs/figures/q3_idade_por_modalidade.png)

![Q3 - Tempo de titulação por modalidade](outputs/figures/q3_tempo_titulacao_por_modalidade.png)

![Q3 - Situação por modalidade](outputs/figures/q3_situacao_por_modalidade.png)

## Q4: Como evoluíram, entre 2021 e 2024, o número de cursos, programas e discentes da pós-graduação stricto sensu nas diferentes regiões do Brasil?

Para a Q4, usei a base de cursos para contar cursos e programas e a base de discentes para contar registros discentes por ano e região.

No Brasil, entre 2021 e 2024, o número de cursos cresceu 4,6%, passando de 7.161 para 7.488. O número de registros discentes cresceu 3,1%, passando de 419.905 para 432.888. Já o número de programas caiu 1,6%, de 4.709 para 4.635.

Por região, os cursos cresceram em todas as regiões. O maior crescimento proporcional ocorreu no Norte, com 9,5%. O número de registros discentes cresceu mais fortemente no Norte, Nordeste e Centro-Oeste. O Sudeste ficou praticamente estável e o Sul apresentou leve queda.

O número de programas teve evolução mais estável e, em algumas regiões, caiu levemente. Isso sugere que parte da expansão ocorreu por aumento de cursos e discentes dentro de estruturas de programas já existentes.

![Q4 - Evolução regional](outputs/figures/q4_evolucao_regional_indicadores.png)

![Q4 - Variação percentual](outputs/figures/q4_variacao_percentual_2021_2024.png)

## Q5: Compare cursos/programas de diferentes áreas do conhecimento considerando tempo médio de titulação, taxa de evasão, proporção de estudantes estrangeiros e quantidade média de discentes por programa.

Para a Q5, comparei as grandes áreas do conhecimento usando a base de discentes. A taxa de evasão foi definida como proporção de discentes `DESLIGADO` ou `ABANDONOU`. A proporção de estrangeiros foi calculada com `DS_TIPO_NACIONALIDADE_DISCENTE == "ESTRANGEIRO"`. A média de discentes por programa foi calculada no nível programa-ano.

As áreas com maior tempo médio de titulação foram Ciências Exatas e da Terra, com 39,6 meses, Ciências Biológicas, com 39,2 meses, e Engenharias, com 38,6 meses. As menores médias ficaram em Ciências Sociais Aplicadas, com 33,1 meses, e Multidisciplinar, com 33,3 meses.

As maiores taxas de evasão ocorreram em Ciências Exatas e da Terra, com 7,0%, Engenharias, com 6,5%, e Multidisciplinar, com 4,1%. As menores taxas ficaram em Ciências da Saúde, Linguística, Letras e Artes e Ciências Humanas, todas próximas de 2,5% a 2,6%.

A maior proporção de estudantes estrangeiros apareceu em Ciências Exatas e da Terra, com 2,7%, Ciências Agrárias, com 2,3%, e Ciências Biológicas, com 2,1%.

Na média de discentes por programa, os maiores valores apareceram em Linguística, Letras e Artes, com 120,3 discentes por programa-ano, Ciências Humanas, com 108,5, e Ciências Exatas e da Terra, com 101,4.

![Q5 - Tempo de titulação por área](outputs/figures/q5_tempo_titulacao_por_area.png)

![Q5 - Evasão e estrangeiros por área](outputs/figures/q5_evasao_estrangeiros_por_area.png)

![Q5 - Média de discentes por programa](outputs/figures/q5_media_discentes_programa_por_area.png)

## Observações metodológicas

Os resultados usam registros anuais das bases de 2021 a 2024. Portanto, contagens de discentes representam registros na base em cada ano, não necessariamente pessoas únicas acompanhadas longitudinalmente ao longo de todo o período. Do mesmo modo, as taxas de evasão calculadas aqui são proporções de registros classificados como `DESLIGADO` ou `ABANDONOU`, não taxas longitudinais de evasão por coorte.

As análises estatísticas foram executadas nos notebooks em R disponíveis na pasta `notebooks/`. Os gráficos usados neste relatório estão em `outputs/figures/`; as tabelas de apoio aparecem nos próprios notebooks executados.
