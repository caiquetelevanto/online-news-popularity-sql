# O que está associado a mais compartilhamentos? Análise de notícias com SQL

Projeto de portfólio que utiliza **SQL (PostgreSQL)** para investigar o que está associado a mais compartilhamentos em artigos de um site de notícias. Este repositório documenta o processo e as consultas, na ordem em que foram realizadas, e o painel construído em Power BI sobre os resultados.

## Pergunta do projeto

Editoria, dia da semana, tamanho do texto, tom ou subjetividade: o que diferencia os artigos mais compartilhados?

## Dados

- **Fonte:** [Online News Popularity, UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/online+news+popularity) (DOI: https://doi.org/10.24432/C5NS3V).
- Artigos do site Mashable publicados ao longo de dois anos, com dados coletados em janeiro de 2015. A tabela tem **39.644 artigos** e 61 colunas.
- **Medida de audiência:** `shares`, o número de compartilhamentos. Isso **não é o mesmo que visitas**.
- Colunas mais utilizadas: `shares`, `data_channel_is_*` (editoria), `weekday_is_*` e `is_weekend` (dia da publicação), `n_tokens_content` (palavras no texto), `global_sentiment_polarity` (tom do texto, de -1 a 1) e `global_subjectivity` (quão opinativo é o texto, de 0 a 1).

## Escopo da análise

A análise considera dois grupos de variáveis: o **contexto de publicação** (editoria e dia da semana) e o **conteúdo do corpo do artigo** (tamanho do texto, sentimento, subjetividade, imagens e vídeos). As variáveis do **título** (`n_tokens_title`, `title_sentiment_polarity` e `title_subjectivity`) ficaram de fora.

O recorte parte de uma premissa: como a variável-alvo é `shares`, supõe-se que quem compartilha leu o texto, e por isso o foco recai sobre o conteúdo. A premissa é uma simplificação, porque parte das pessoas compartilha um link a partir do título, sem abrir o artigo. Assim, as variáveis do título podem estar relacionadas aos compartilhamentos e não foram avaliadas. As colunas permanecem na view `vw_clean_data` para uma análise futura.

## Estrutura do repositório

```
sql/
  01_importacao_e_limpeza.sql      -- ajuste de nomes e tipos das colunas
  02_exploracao_tabela_crua.sql    -- consultas 1 a 8, direto na tabela original
  03_view_vw_clean_data.sql        -- criação da view e validações
  04_analises_na_view.sql          -- consultas 10 a 16, usando a view
  05_view_spearman.sql             -- correlação de Spearman (view vw_spearman)
powerbi/
  online_news_popularity.pbix      -- painel (opcional; usa o PostgreSQL local)
img/
  painel_powerbi.png               -- print do painel
```

## Processo

### 1. Importação e limpeza

O CSV foi importado pelo DBeaver para a tabela `onlinenewspopularity`, e a importação trouxe dois problemas:

- **Os nomes das colunas vieram com um espaço no começo** (`" shares"`), o que exigia aspas duplas em toda consulta. Todas as colunas foram renomeadas com um bloco `DO $$ ... $$` que aplica `trim()` ao nome.
- **Todas as colunas, menos `url`, vieram como texto (`varchar`).** Isso quebrava somas e tornava `MAX` e `MIN` enganosos, porque em texto o "maior" valor é o último em ordem alfabética. Todas foram convertidas para `double precision` com outro bloco `DO $$ ... $$`.

### 2. Exploração na tabela crua

A análise começou na tabela original. As primeiras consultas serviram para entender os dados antes de comparar qualquer coisa:

| Pergunta | Achado |
|---|---|
| Todo artigo pertence a uma editoria? | **6.134 artigos não pertencem a nenhuma das seis editorias** do dataset. |
| Todo artigo tem um único dia da semana? | Sim, as colunas de dia da semana estão limpas. |
| Há artigos com texto vazio? | Sim: **1.181 artigos** com `n_tokens_content = 0`, com média de cerca de 4,7 mil compartilhamentos, acima do resto (cerca de 3,3 mil). Os artigos foram mantidos na análise, porque conteúdo de mídia também é compartilhado. |
| Publicar no fim de semana muda os compartilhamentos? | Ver a seção de achados. |

**Por que a mediana.** Em todo o dataset a média de `shares` é bem maior que a mediana, porque poucos artigos virais puxam a média para cima. As comparações abaixo usam a **mediana** como medida principal.

### 3. Por que foi criada uma view

Ao longo das consultas, o mesmo trabalho vinha sendo repetido: um `CASE` com seis condições para descobrir a editoria (as colunas são 0/1) e outro com sete para o dia da semana. Para evitar essa repetição, foi criada a view `vw_clean_data`, que:

- reduz as 61 colunas às que são utilizadas;
- transforma as colunas 0/1 de editoria em uma coluna de texto (`section`), com o rótulo `Other` para os artigos fora das seis editorias;
- faz o mesmo com o dia da semana (`weekday`);
- mantém `shares` e as colunas de sentimento e subjetividade.

```sql
CREATE VIEW vw_clean_data AS
SELECT url, timedelta, n_tokens_title, n_tokens_content,
       num_hrefs, num_self_hrefs, num_imgs, num_videos, num_keywords,
  CASE
    WHEN data_channel_is_lifestyle = 1 THEN 'Lifestyle'
    WHEN data_channel_is_entertainment = 1 THEN 'Entertainment'
    WHEN data_channel_is_bus = 1 THEN 'Business'
    WHEN data_channel_is_socmed = 1 THEN 'Social media'
    WHEN data_channel_is_tech = 1 THEN 'Tech'
    WHEN data_channel_is_world = 1 THEN 'World'
    ELSE 'Other'
  END AS section,
  CASE
    WHEN weekday_is_monday = 1 THEN 'Monday'
    WHEN weekday_is_tuesday = 1 THEN 'Tuesday'
    WHEN weekday_is_wednesday = 1 THEN 'Wednesday'
    WHEN weekday_is_thursday = 1 THEN 'Thursday'
    WHEN weekday_is_friday = 1 THEN 'Friday'
    WHEN weekday_is_saturday = 1 THEN 'Saturday'
    WHEN weekday_is_sunday = 1 THEN 'Sunday'
  END AS weekday,
  global_sentiment_polarity, global_subjectivity,
  title_sentiment_polarity, title_subjectivity, shares
FROM onlinenewspopularity;
```

Validações da view: 39.644 linhas, 6.134 artigos em `Other` e nenhum `weekday` vazio. A consulta de fim de semana x dia útil, refeita na view, reproduz os totais da tabela original (5.190 e 34.454).

### 4. Análises na view

Para comparar grupos sem escolher pontos de corte arbitrários, foi utilizada a window function `NTILE(3)`, que divide os artigos em três grupos do mesmo tamanho. Artigos com texto vazio ficam de fora das análises de sentimento e subjetividade (`WHERE n_tokens_content > 0`), porque nesses casos a nota do texto é 0, e esse 0 significa "sem texto" e não "neutro". Restaram **38.463 artigos**.

```sql
WITH grupos AS (
  SELECT shares, section, global_subjectivity,
         NTILE(3) OVER (ORDER BY global_subjectivity) AS grupo
  FROM vw_clean_data
  WHERE n_tokens_content > 0
)
SELECT section, grupo,
       COUNT(*) AS articles,
       MIN(global_subjectivity) AS subjectivity_min,
       MAX(global_subjectivity) AS subjectivity_max,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY shares) AS median_shares
FROM grupos
GROUP BY section, grupo
ORDER BY section, grupo DESC;
```

O `NTILE` foi calculado sobre todos os artigos, e não por editoria, para que os pontos de corte sejam os mesmos em todas as linhas do resultado.

### 5. Painel no Power BI

As views `vw_clean_data` e `vw_spearman` foram carregadas no Power BI (conexão com o PostgreSQL, modo Importar), e o painel foi construído sobre elas. O tipo de dia (fim de semana ou dia útil), a ordem dos dias e as faixas de subjetividade e de sentimento foram criados como colunas calculadas em DAX, usando os mesmos pontos de corte encontrados pelo `NTILE(3)` no SQL. Os valores exibidos foram conferidos contra os resultados das consultas (por exemplo, medianas de 1.300, 1.500 e 1.600 nas faixas de subjetividade).

![Painel no Power BI](img/painel_powerbi.png)

O painel reúne:

- dois cartões, com o total de artigos e a mediana geral de `shares`;
- um filtro de editoria;
- a mediana de `shares` por editoria, separada em fim de semana e dia útil;
- a correlação de Spearman de cada variável de conteúdo com `shares`;
- a mediana por faixa de tamanho do texto;
- a mediana por faixa de subjetividade e por faixa de sentimento.

Todas as comparações usam a mediana, pelo motivo descrito na exploração dos dados.

Divisão de papéis: o SQL ficou responsável pela limpeza, pelas regras de classificação (editoria e dia da semana) e pela exploração; o Power BI, pela visualização e pela interação por meio de filtros.

#### Código DAX

Os pontos de corte das faixas são os valores máximos de cada grupo do `NTILE(3)`, obtidos no SQL. Artigos com texto vazio (`n_tokens_content = 0`) recebem o rótulo `0` nas categorias e valor em branco na ordem, e ficam de fora dos gráficos de sentimento e subjetividade. Na faixa de tamanho do texto, esses artigos formam uma categoria própria (`No text`), porque zero palavras é um valor real de tamanho. Cada categoria é ordenada pela coluna de ordem correspondente (opção **Classificar por coluna**), o que evita que o gráfico use a ordem alfabética ou a do valor da mediana. A mediana de `shares` foi aplicada diretamente como agregação do campo nos visuais.

**Tipo de dia** (coluna calculada)

```dax
Weekday_type = 
IF(
    'online_news_pop vw_clean_data'[weekday] = "Saturday"
        || 'online_news_pop vw_clean_data'[weekday] = "Sunday",
    "Weekend",
    "Business day"
)
```

**Faixas de sentimento** (colunas calculadas)

```dax
Sentiment_Category = 
VAR Tokens = 'online_news_pop vw_clean_data'[n_tokens_content]
VAR Sent = 'online_news_pop vw_clean_data'[global_sentiment_polarity]
RETURN
IF(
    Tokens = 0,
    "0",
    SWITCH(
        TRUE(),
        Sent <= 0.0855555556, "Less positive",
        Sent <= 0.1589452214, "Intermediary",
        "More positive"
    )
)
```

```dax
Sentiment_Order = 
SWITCH(
    TRUE(),
    'online_news_pop vw_clean_data'[n_tokens_content] = 0, BLANK(),
    'online_news_pop vw_clean_data'[global_sentiment_polarity] <= 0.0855555556, 1,
    'online_news_pop vw_clean_data'[global_sentiment_polarity] <= 0.1589452214, 2,
    3
)
```

**Faixas de subjetividade** (colunas calculadas)

```dax
Subjectivity_Category = 
VAR Tokens = 'online_news_pop vw_clean_data'[n_tokens_content]
VAR Subj = 'online_news_pop vw_clean_data'[global_subjectivity]
RETURN
IF(
    Tokens = 0,
    "0",
    SWITCH(
        TRUE(),
        Subj <= 0.4225268817, "More factual",
        Subj <= 0.4901209992, "Intermediary",
        "More opinionated"
    )
)
```

```dax
Subjectivity_Order = 
SWITCH(
    TRUE(),
    'online_news_pop vw_clean_data'[n_tokens_content] = 0, BLANK(),
    'online_news_pop vw_clean_data'[global_subjectivity] <= 0.4225268817, 1,
    'online_news_pop vw_clean_data'[global_subjectivity] <= 0.4901209992, 2,
    3
)
```

**Faixas de tamanho do texto** (colunas calculadas)

Os cortes (306 e 599 palavras) vêm de um `percentile_disc` calculado no SQL sobre os artigos com texto.

```dax
Length_Category = 
VAR Tokens = 'online_news_pop vw_clean_data'[n_tokens_content]
RETURN
SWITCH(
    TRUE(),
    Tokens = 0, "No text",
    Tokens <= 306, "Short",
    Tokens <= 599, "Medium",
    "Long"
)
```

```dax
Length_Order = 
SWITCH(
    TRUE(),
    'online_news_pop vw_clean_data'[n_tokens_content] = 0, 0,
    'online_news_pop vw_clean_data'[n_tokens_content] <= 306, 1,
    'online_news_pop vw_clean_data'[n_tokens_content] <= 599, 2,
    3
)
```

**Total de artigos** (medida)

```dax
Total_articles = COUNT('online_news_pop vw_clean_data'[url])
```

## Principais achados

### Fim de semana x dia útil

| Grupo | Artigos | Média de shares | Mediana de shares |
|---|---|---|---|
| Fim de semana | 5.190 | 3.903 | 1.900 |
| Dia útil | 34.454 | 3.319 | 1.400 |

O site publica pouco no fim de semana (13% dos artigos), mas o que publica rende mais: cerca de 18% a mais pela média e 36% pela mediana.

Para verificar se isso era apenas um efeito de editoria, a comparação foi repetida dentro de cada uma (mediana de `shares`):

| Editoria | Dia útil | Fim de semana | Diferença |
|---|---|---|---|
| Business | 1.300 | 2.400 | +85% |
| Entertainment | 1.100 | 1.650 | +50% |
| Tech | 1.600 | 2.300 | +44% |
| World | 1.100 | 1.500 | +36% |
| Lifestyle | 1.600 | 2.100 | +31% |
| Social media | 2.100 | 2.400 | +14% |
| Other | 1.900 | 2.100 | +11% |

O fim de semana tem mediana maior nas **sete** editorias. Em `Other`, a média cai no fim de semana (de 6.004 para 5.631), provavelmente por causa de poucos artigos muito virais, mas a mediana sobe. O menor grupo de fim de semana tem 317 artigos (`Social media`).

### Editoria

| Editoria | Artigos | Média | Mediana |
|---|---|---|---|
| Social media | 2.323 | 3.629 | 2.100 |
| Other | 6.134 | 5.945 | 1.900 |
| Lifestyle | 2.099 | 3.682 | 1.700 |
| Tech | 7.346 | 3.072 | 1.700 |
| Business | 6.258 | 3.063 | 1.400 |
| Entertainment | 7.057 | 2.970 | 1.200 |
| World | 8.427 | 2.288 | 1.100 |

O artigo típico de `Social media` é compartilhado quase o dobro do de `World`. `Other` tem a maior média, mas uma mediana bem abaixo dela, o que indica poucos artigos muito virais.

### Tamanho do texto

Dividindo os artigos pela mediana de palavras, textos curtos têm média de 3,6 mil compartilhamentos e longos, 3,2 mil, com **a mesma mediana (1,4 mil)** nos dois grupos.

Em três faixas, com cortes em 306 e 599 palavras (terços calculados com `percentile_disc`, entre os artigos com texto), os grupos ficam com cerca de 12,8 mil artigos cada:

| Faixa | Artigos | Mediana de shares |
|---|---|---|
| Curto (até 306 palavras) | 12.849 | 1.400 |
| Médio (307 a 599 palavras) | 12.801 | 1.400 |
| Longo (600 palavras ou mais) | 12.813 | 1.500 |

O texto mais longo tem mediana 7% maior, uma diferença pequena. Os 1.181 artigos sem texto formam uma categoria à parte e têm mediana de 1.600, a maior entre as categorias de tamanho. Não há diferença clara associada ao tamanho do texto.

### Correlação com `shares` (Spearman)

Para comparar o peso das variáveis de conteúdo, foi calculada a **correlação de Spearman** de cada uma com `shares`. Como `shares` tem cauda longa e várias variáveis têm muitos valores repetidos (por exemplo, `num_imgs` e `num_videos`), a correlação de postos é mais adequada que a de Pearson. O PostgreSQL não tem essa função pronta, então ela foi calculada como a correlação de Pearson (`corr`) entre os postos (ranks) das variáveis, com posto médio nos empates. A base são os 38.463 artigos com texto (`n_tokens_content > 0`), para que as notas de sentimento e subjetividade tenham sentido. A consulta foi salva como a view `vw_spearman`, com uma linha por variável, que alimenta o gráfico de correlação do painel.

```sql
CREATE OR REPLACE VIEW vw_spearman AS
WITH dados_filtrados AS (
  SELECT
    shares,
    num_imgs,
    num_videos,
    n_tokens_content,
    global_subjectivity,
    global_sentiment_polarity
  FROM vw_clean_data
  WHERE n_tokens_content > 0
    AND shares IS NOT NULL
    AND num_imgs IS NOT NULL
    AND num_videos IS NOT NULL
    AND global_subjectivity IS NOT NULL
    AND global_sentiment_polarity IS NOT NULL
),
postos AS (
  SELECT
    RANK() OVER (ORDER BY shares)
      + (COUNT(*) OVER (PARTITION BY shares) - 1) / 2.0 AS rank_shares,
    RANK() OVER (ORDER BY num_imgs)
      + (COUNT(*) OVER (PARTITION BY num_imgs) - 1) / 2.0 AS rank_imgs,
    RANK() OVER (ORDER BY num_videos)
      + (COUNT(*) OVER (PARTITION BY num_videos) - 1) / 2.0 AS rank_videos,
    RANK() OVER (ORDER BY n_tokens_content)
      + (COUNT(*) OVER (PARTITION BY n_tokens_content) - 1) / 2.0 AS rank_tokens,
    RANK() OVER (ORDER BY global_subjectivity)
      + (COUNT(*) OVER (PARTITION BY global_subjectivity) - 1) / 2.0 AS rank_subjectivity,
    RANK() OVER (ORDER BY global_sentiment_polarity)
      + (COUNT(*) OVER (PARTITION BY global_sentiment_polarity) - 1) / 2.0 AS rank_sentiment
  FROM dados_filtrados
),
resultado AS (
  SELECT
    ROUND(corr(rank_shares, rank_imgs)::numeric, 4)          AS imgs,
    ROUND(corr(rank_shares, rank_videos)::numeric, 4)        AS videos,
    ROUND(corr(rank_shares, rank_tokens)::numeric, 4)        AS tokens,
    ROUND(corr(rank_shares, rank_subjectivity)::numeric, 4)  AS subjectivity,
    ROUND(corr(rank_shares, rank_sentiment)::numeric, 4)     AS sentiment
  FROM postos
)
SELECT 'Subjetividade' AS variavel, subjectivity AS spearman FROM resultado
UNION ALL SELECT 'Sentimento',       sentiment    FROM resultado
UNION ALL SELECT 'Imagens',          imgs         FROM resultado
UNION ALL SELECT 'Vídeos',           videos       FROM resultado
UNION ALL SELECT 'Tamanho do texto', tokens       FROM resultado;
```

| Variável | Spearman com `shares` |
|---|---|
| Subjetividade (`global_subjectivity`) | 0,129 |
| Sentimento (`global_sentiment_polarity`) | 0,090 |
| Imagens (`num_imgs`) | 0,090 |
| Vídeos (`num_videos`) | 0,047 |
| Tamanho do texto (`n_tokens_content`) | 0,019 |

Todas as associações são fracas: a maior (subjetividade, 0,129) explica menos de 2% da variação nos postos de `shares`. A ordem é coerente com as análises por faixas: a subjetividade lidera, o tom do texto e as imagens têm peso parecido, os vídeos pesam menos, e o tamanho do texto praticamente não tem relação com os compartilhamentos. A correlação não controla a editoria, e a associação da subjetividade diminuiu quando a comparação foi feita dentro de cada editoria.

**Por que o gráfico está no painel.** As comparações por faixas mostram diferenças relevantes entre grupos (por exemplo, +36% de mediana no fim de semana e +23% entre os terços mais factual e mais opinativo). A correlação dá a dimensão dessas diferenças diante da variação total entre os artigos: nenhuma variável de conteúdo, isoladamente, explica bem os compartilhamentos (de 0,02 a 0,13). O resultado funciona como uma calibração para a leitura dos demais gráficos e indica que o desempenho de um artigo pode depender de fatores ausentes do dataset, como a divulgação nas redes. O eixo foi fixado de 0 a 1 de propósito, para que o tamanho das barras corresponda à força real da associação.

### Tom do texto (`global_sentiment_polarity`)

Com pontos de corte em ±0,3, quase tudo (97%) caía em "neutro", e o grupo "negativo" tinha apenas 38 artigos. Isso mostrou que o centro do site não está em zero, e que os textos são, em geral, levemente positivos. Com `NTILE(3)` (cortes em cerca de 0,086 e 0,159), a mediana de `shares` foi **1.300** no terço menos positivo e **1.500** nos outros dois. Dentro de cada editoria, esse padrão desaparece ou fica inconsistente. A editoria `World`, de menor mediana, concentra 35% do terço menos positivo e só 9% do mais positivo, o que explica boa parte da diferença geral.

### Subjetividade (`global_subjectivity`)

Com `NTILE(3)` (cortes em cerca de 0,42 e 0,49), a mediana de `shares` sobe em escada: **1.300** (mais factual), **1.500** e **1.600** (mais opinativo), cerca de 23% de diferença entre as pontas. Dentro das editorias, a diferença encolhe:

| Editoria | Mais factual | Meio | Mais opinativo |
|---|---|---|---|
| Business | 1.200 | 1.500 | 1.650 |
| Entertainment | 1.100 | 1.200 | 1.200 |
| Lifestyle | 1.600 | 1.700 | 1.700 |
| Other | 1.800 | 1.700 | 2.000 |
| Social media | 2.200 | 2.400 | 1.800 |
| Tech | 1.600 | 1.700 | 1.800 |
| World | 1.100 | 1.200 | 1.200 |

Em seis das sete editorias o terço mais opinativo tem mediana igual ou maior que o mais factual, mas na maioria por pouco (de 6% a 12%). `Business` mostra um efeito claro (cerca de 38%) e em `Social media` a relação se inverte. Parte da escada geral vem da composição: `World` é 34% do terço mais factual e 11% do mais opinativo, enquanto `Other` é 27% do mais opinativo e só 6% do mais factual.

### Resumo

- O que mais separa os artigos é a **editoria**.
- O **fim de semana** aparece associado a mais compartilhamentos nas sete editorias (mediana de 11% a 85% maior), então o efeito não se explica só pela editoria.
- A **subjetividade** também aparece associada a mais compartilhamentos, mas perde força quando a comparação é feita dentro de cada editoria.
- Na correlação de Spearman com `shares`, **nenhuma variável de conteúdo tem associação forte** (de 0,02 a 0,13). O tamanho do texto não mostra associação clara, e o tom do texto, as imagens e os vídeos têm associações fracas.

## Limitações

- `shares` mede compartilhamento em redes, **não visitas**, e os dados são de artigos antigos de um único site.
- São **associações**, não relações de causa.
- O efeito do fim de semana não foi controlado por outras variáveis além da editoria, como o tempo desde a publicação (`timedelta`): artigos mais antigos tiveram mais tempo para acumular compartilhamentos.
- Os 6.134 artigos `Other` são artigos que não estão nas seis editorias do dataset. As colunas disponíveis não permitem identificar o que são.
- As variáveis `num_hrefs`, `num_self_hrefs` e `num_keywords` não foram analisadas.
- As correlações de Spearman medem a associação entre pares de variáveis e não controlam o efeito da editoria.
- Sentimento e subjetividade são notas calculadas automaticamente a partir das palavras do texto, e podem errar em ironia, contexto e jargão.
- Algumas comparações dentro de editorias usam grupos de 500 a 4.300 artigos, e diferenças de 100 compartilhamentos são fracas.

## Como reproduzir

1. Baixar o CSV na página do UCI e importar para o PostgreSQL com o nome `onlinenewspopularity` (foi utilizado o DBeaver).
2. Executar os scripts da pasta `sql/` na ordem numérica.

## Próximos passos

- Comparar os 10% de artigos mais compartilhados com os demais (editoria, dia da publicação, subjetividade) e calcular a correlação de cada variável numérica com `shares` (correlação de Spearman, por causa da cauda longa).
- Verificar se o efeito do fim de semana se mantém ao controlar pelo tempo desde a publicação (`timedelta`).
- Avaliar as variáveis do título (tamanho, sentimento e subjetividade), deixadas de fora do escopo atual.
