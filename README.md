# NovaDrive Motors — Pipeline ELT

Pipeline de Engenharia de Dados desenvolvido para ingestão, orquestração, armazenamento e modelagem analítica de dados de vendas automotivas da **NovaDrive Motors (empresa fictícia)** (vendas, clientes, veículos, concessionárias, vendedores, cidades e estados).

## Arquitetura do Projeto

```text
PostgreSQL (Origem Transacional)
       │
       ▼  (Extração e carga incremental via Python / PostgresHook & SnowflakeHook)
Apache Airflow (Docker em AWS EC2 - Ubuntu)
       │
       ▼
Snowflake (Camada STAGE - Dados Brutos)
       │
       ▼  (Transformações SQL e Modelagem Dimensional)
dbt (Stage Views → Dimensions & Facts Tables → Analysis)
```

## Stack Tecnológica
* Origem de Dados: PostgreSQL

* Orquestração: Apache Airflow (em containers Docker)

* Cloud & Infraestrutura: AWS EC2 (Ubuntu)

* Data Warehouse: Snowflake

* Transformação & Modelagem: dbt (Data Build Tool)

* Linguagens: Python, SQL, YAML

```text
novadrive-elt-pipeline/
├── dags/
│   └── dag.py                  # DAG incremental PostgreSQL -> Snowflake (NOVADRIVE.STAGE)
├── dbt/
│   └── models/
│       ├── source.yml
│       ├── stage/
│       ├── dimensions/
│       ├── facts/
│       └── analysis/
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## Camadas de Transformação no dbt
* Source (source.yml): Declara as 7 tabelas brutas carregadas no schema NOVADRIVE.STAGE do Snowflake, garantindo linhagem (DAG) e centralização das referências.
  
* Stage (models/stage/): Materializadas como views para economizar armazenamento. Fazem limpeza leve, padronização de texto (ex.: INITCAP) e tratamento de nulos (ex.: COALESCE(data_atualizacao, data_inclusao)).

  
* Dimensions & Facts (models/dimensions/, models/facts/): Materializadas como tables no Snowflake formando um Star Schema (fct_vendas + 6 dimensões), padronizando chaves no formato `<entidade>_id`.

  
* Analysis (models/analysis/): Modelos analíticos agregados respondendo a perguntas de negócio por concessionária, período temporal, veículo e vendedor.

## Segurança
Nenhuma senha, token ou chave de acesso está versionada neste repositório.
Utilize o arquivo .env.example como referência para configurar suas próprias variáveis de ambiente e configure as credenciais do Snowflake diretamente no ambiente de execução (Airflow Connections / dbt Cloud).

## Autor

**Rafael Bettencourt Carvalho**

Engenheiro de Produção | Pós-graduando em Ciência de Dados e Big Data Analytics (FMU)

Foco em Engenharia de Dados, Analytics & BI
