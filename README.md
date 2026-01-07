# SDBD2--Projeto--

Implementação de um Data Warehouse utilizando arquitetura em medalhões (Medallion Architecture).
Trabalho da disciplina de Banco de Dados 2.

O projeto ira processar uma base de dados que ira vir em como um aqruivo em CSV onde tera todos os dados brutos, que consiste em construir um pipeline de dados completo (ETL) e um painel de Business Intelligence (BI). O projeto utilizará Docker (para subir o banco Postgres), Git (controle de versão) e Jupyter Notebook (para rodar os scripts de carga e transformação).

A arquitetura exigida é a Arquitetura Medalhão (Medallion Architecture), dividida em três camadas principais: Bronze, Prata (Silver) e Ouro (Gold).

## Detalhamento das Camadas
### Bronze
1. Camada Bronze (Peso 1)
Definição: É a camada onde residem os dados brutos.

Estrutura: Não possui tabelas de banco de dados, apenas arquivos (ex: CSVs, arquivos brutos).

Conteúdo: Contém os dados originais e metadados (dicionário de dados que explica o dado).

### Silver
2. Camada Prata / Silver (Peso 2)
Transformação (ETL): Os dados são extraídos da Bronze, transformados e carregados na Silver via código (Python/Pandas no Jupyter Notebook).

Estrutura: Transforma os vários arquivos brutos em uma "One Big Table" (uma tabela única e limpa) dentro do banco de dados (Postgres).

Objetivo: Ter os dados tratados e unificados em uma tabela única.

### Gold
3. Camada Ouro / Gold (Peso 3)
Modelagem: É a camada final de Data Warehouse, utilizando a modelagem Star Schema (Esquema Estrela).

Processo: Um script ETL (Extract, Transform, Load) pega a "One Big Table" da camada Silver e a quebra em tabelas Fato e Dimensões.

Script SQL: Nesta etapa, haverá um script SQL contendo pelo menos 10 consultas complexas (utilizando JOINs e CTEs) para validar os dados antes da visualização.

## Tecnologias

* **Docker:** Containerização do ambiente.
* **PostgreSQL:** Banco de dados alvo (Data Warehouse).
* **PgAdmin:** Interface de gerenciamento do banco.
* **Apache Spark (PySpark):** Motor de processamento e ETL.
* **Jupyter Notebook:** Ambiente de desenvolvimento dos scripts.
* **Python:** Linguagem principal.