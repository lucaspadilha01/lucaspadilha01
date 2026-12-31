# Olá, eu sou o Lucas Padilha 👋

Este é o meu portfólio de **Análise de Dados** e **Engenharia de Dados**: painéis em Power BI, pipelines no Databricks e na AWS e análises em SQL.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat)](https://www.linkedin.com/in/lucas-padilha-pinto/)

**Ir para:** [Análise de Dados](#análise-de-dados) · [Engenharia de Dados](#engenharia-de-dados)

## Ferramentas

- **Análise e BI:** Power BI, DAX, Power Query, Databricks AI/BI
- **Linguagens:** SQL, Python, PySpark
- **Engenharia de dados:** Databricks, Lakeflow, Unity Catalog, AWS (Glue, S3, Athena), Terraform, DuckDB
- **Versionamento e automação:** Git, GitHub Actions, Declarative Automation Bundles

---

## Análise de Dados

### [Golden Labs: painel de gestão em Power BI](https://github.com/lucaspadilha01/Projeto-de-dados-Golden-labs)

Painel único para a diretoria de um laboratório fictício com 9 unidades e 16 convênios, em que cada número tem uma definição por escrito.

- 502.962 linhas de atendimento em esquema estrela, com 81 medidas DAX documentadas
- 5 páginas, cada uma para um público: CEO, CFO, unidades, marketing e operação
- Faturamento de 2025 igual ao fechamento contábil do caso: R$ 4.237.874,85

**Ferramentas:** Power BI (PBIP, TMDL, PBIR), DAX, Power Query, Git

<a href="https://github.com/lucaspadilha01/Projeto-de-dados-Golden-labs"><img src="https://raw.githubusercontent.com/lucaspadilha01/Projeto-de-dados-Golden-labs/main/Docs/imagens/visao-geral.png" width="800" alt="Página Visão Geral do painel Golden Labs"></a>

### [People Analytics](https://github.com/lucaspadilha01/Projeto_People_Analytics)

Indicadores de RH de uma empresa com 249 colaboradores, feitos a partir de um caso de estudo.

- Headcount, turnover, retenção, folha de pagamento, horas extras e absenteísmo
- Design system próprio para manter o visual do painel consistente

**Ferramentas:** Power BI (PBIP, TMDL), DAX

### [Zoop Megastore: dados e IA na decisão](https://github.com/lucaspadilha01/matriz-decisao-zoop)

Análises para um varejista de eletrônicos, em um caso prático da Alura.

- Previsão de vendas com cenários de desconto e causas do estoque parado
- Sentimento dos clientes para 30 produtos e segmentação por RFM e BCG

**Ferramentas:** Python, HTML, IA generativa

---

## Engenharia de Dados

### [Projeto Farol: torre de controle no Databricks](https://github.com/lucaspadilha01/Projeto_Databricks_Torre_de_controle)

Plataforma ponta a ponta que mostra quais projetos estão atrasados e quanto o atraso vai custar. Feita na Imersão Jornada de Dados, com dados sintéticos.

- Integra 60 projetos controlados em Excel, ClickUp e MS Project
- Bronze, silver e gold no Lakeflow, com 10 testes de qualidade e execução semanal
- Entrega em dashboard, agente Genie e aplicativo web, tudo como código

**Ferramentas:** Databricks, Lakeflow, SQL, Python, TypeScript, GitHub Actions

<a href="https://github.com/lucaspadilha01/Projeto_Databricks_Torre_de_controle"><img src="https://raw.githubusercontent.com/lucaspadilha01/Projeto_Databricks_Torre_de_controle/main/torre_de_controle/docs/img/demo-dashboard.gif" width="800" alt="Dashboard da torre de controle"></a>

### [E-commerce: lakehouse no Databricks](https://github.com/lucaspadilha01/E-commerce-Databricks)

Pipeline em camadas que leva os dados de vendas até as diretorias Comercial, Customer Success e Pricing. Dados da Jornada de Dados.

- Silver em Python e gold em SQL, com 19 testes de qualidade
- 3 dashboards e um agente Genie que acertou as 12 perguntas do teste final

**Ferramentas:** Databricks, PySpark, SQL, Declarative Automation Bundles

<a href="https://github.com/lucaspadilha01/E-commerce-Databricks"><img src="https://raw.githubusercontent.com/lucaspadilha01/E-commerce-Databricks/main/docs/img/dashboard_comercial_1.png" width="800" alt="Dashboard da Diretoria Comercial"></a>

### [Vendas do varejo: pipeline na AWS](https://github.com/lucaspadilha01/retail-sales-data-pipeline-aws)

Pipeline em lote que leva os dados de um banco MySQL até um esquema estrela em Parquet, consultável por SQL. Parte de um laboratório da DeepLearning.AI e AWS, depois reestruturado e corrigido.

- Corrigiu uma junção por código postal que inflava as vendas em 18%, com testes para o caso
- Infraestrutura em Terraform e SQL testável fora da nuvem
- A versão reestruturada foi testada localmente; a inicial rodou em um laboratório AWS

**Ferramentas:** AWS Glue, S3, Athena, RDS, PySpark, Terraform

<a href="https://github.com/lucaspadilha01/retail-sales-data-pipeline-aws"><img src="https://raw.githubusercontent.com/lucaspadilha01/retail-sales-data-pipeline-aws/main/docs/img/sales_by_product_line.png" width="700" alt="Vendas por linha de produto"></a>

### [Mercado de trabalho em engenharia de dados com SQL](https://github.com/lucaspadilha01/SQL_DATA_ENGINEERING_PROJECTS)

Análise de vagas em um data warehouse em esquema estrela: quais habilidades são mais pedidas, quais pagam mais e quais equilibram os dois.

**Ferramentas:** SQL, DuckDB

---

## Automação e IoT

### [TCC: controle de um reator CSTR com ESP32](https://github.com/lucaspadilha01/TCC2-CSTR)

Sistema que mede e controla nível, temperatura e agitação de um reator de bancada e envia 10 leituras para a nuvem a cada 3 segundos.

**Ferramentas:** C++, ESP32, PID, MQTT, IBM Cloud
