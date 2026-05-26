# Análise e Predição de Crimes Urbanos na Cidade de Nova York

Este repositório contém o pipeline de engenharia, integração e limpeza de dados de larga escala desenvolvido para analisar o registo histórico de ocorrências criminais da cidade de Nova York (NYPD) e o seu cruzamento com variáveis meteorológicas.

**Aluno:** Josué Modesto da Costa  
**RA:** 2304376  
**Repositório Git:** [https://github.com/JosueModesto/NY-analise-dos-dados-criminais.git]

---

## Visão Geral do Projeto

O projeto visa ir além da análise estatística descritiva tradicional. Através da integração de dados espaciais, temporais e demográficos com dados ambientais externos, o objetivo é aplicar modelos de Machine Learning (*Ensembles* de árvores como Random Forest e XGBoost) para avaliar o peso real de cada variável e prever tendências criminais de forma precisa na cidade de Nova York.

---

## Estrutura do Repositório

├── data/                    # Diretório local para os datasets brutos (Ignorado no Git)
├── .temp/                   # Arquivos temporários de paginação do DuckDB (Ignorado no Git)
├── notebook.ipynb
└── README.md

## Como Executar o Projeto Localmente
Devido à volumetria massiva do projeto (mais de 10 milhões de registos), os conjuntos de dados brutos e o produto final em Parquet não estão incluídos no repositório do GitHub para respeitar os limites de armazenamento. Siga as etapas abaixo para configurar o ambiente de forma reprodutível:

1. Clonar o Repositório
Abra o seu terminal e clone o projeto utilizando o comando:

Bash
git clone [https://github.com/JosueModesto/NY-analise-dos-dados-criminais.git](https://github.com/JosueModesto/NY-analise-dos-dados-criminais.git)
cd NY-analise-dos-dados-criminais

2. Criar a Estrutura de Pastas
Crie a pasta data na raiz do projeto onde os ficheiros brutos devem ser armazenados:

Bash
mkdir data

3. Baixar os Conjuntos de Dados (Links Oficiais)
Ficheiro 1: Dataset Principal de Ocorrências (NYPD)
Fonte: NYC Open Data

Link Direto: [NYPD Complaint Data (Historic)](https://data.cityofnewyork.us/Public-Safety/NYPD-Complaint-Data-Historic/qgea-i56i)

Instruções: Acesse o link, clique no botão Export no canto superior direito e selecione a opção CSV. Salve o arquivo baixado dentro da pasta data/ com o nome exato de nypd_crimes.csv.

Ficheiro 2: Dataset Externo Meteorológico (NOAA)
Fonte: National Oceanic and Atmospheric Administration (NOAA)

Link Direto: [NOAA Climate Data Online (CDO)](https://www.ncei.noaa.gov/cdo-web/)

Instruções: 1. Acesse à ferramenta de pesquisa (Search Tool) e selecione Daily Summaries (Resumos Diários).
2. Adicione ao carrinho a estação meteorológica NY CITY CENTRAL PARK, NY US (Station ID: GHCND:USW00094728).
3. No menu Custom Options, selecione o sistema Metric e marque apenas as variáveis básicas de precipitação e temperatura: PRCP (Chuva), SNOW (Neve), TMAX (Temp. Máxima) e TMIN (Temp. Mínima) para evitar arquivos redundantes de centenas de gigabytes.
4. Salve o arquivo CSV recebido por e-mail dentro da pasta data/ com o nome exato de clima_central_park.csv.

🛠️ Tecnologias e Dependências
Para garantir que o processamento de mais de 10 milhões de linhas ocorra sem travamentos na sua máquina local, o pipeline utiliza a arquitetura do DuckDB, um banco de dados focado em análise analítica que executa consultas SQL em alta performance diretamente sobre ficheiros CSV.

Para instalar todas as dependências necessárias no seu ambiente Python, execute:

Bash
pip install duckdb pandas pyarrow jupyter

## O Pipeline de Integração e Limpeza 
Ao executar todas as células do notebook notebook.ipynb, as seguintes etapas automáticas de Engenharia e Limpeza de Dados serão processadas:

Integração Temporal (Matching por Data): Realiza um LEFT JOIN utilizando strings de data padronizadas (YYYY-MM-DD), acoplando com sucesso os fatores climáticos diários a 69.09% de todas as ocorrências criminais históricas.

Tratamento de Missing Values Informativos: Campos demográficos nulos referentes ao sexo e faixa etária de suspeitos e vítimas são tratados via função COALESCE e convertidos para a string 'UNKNOWN', preservando o registo de crimes não solucionados imediatamente em flagrante.

Filtro de Outliers Geográficos: Aplica uma máscara de coordenadas reais (Bounding Box) para eliminar erros humanos de digitação nas esquadras policiais. São removidos registos fora das delimitações estritas de Nova York (Latitude fora de 40.49 a 40.92; Longitude fora de −74.26 a −73.70).

Padronização Textual: Aplicação das funções UPPER(TRIM()) para neutralizar inconsistências semânticas artificiais de caixa alta/baixa ou espaços residuais.

Persistência Otimizada (Apache Parquet): Exporta o conjunto final consolidado para o formato colunar binário nypd_clima_final.parquet. O formato Parquet reduz em até 80% o tamanho em disco, preserva a tipagem rígida definida e otimiza a leitura em até 100x para as próximas etapas de análise exploratória e modelagem preditiva.
