
# 📊 Comparativo: OLTP vs OLAP

## 📘 Sumário
- [📊 Comparativo: OLTP vs OLAP](#-comparativo-oltp-vs-olap)
  - [📘 Sumário](#-sumário)
  - [1. 🧠 Visão Geral](#1--visão-geral)
  - [2. 🧾 Dicionário de Siglas](#2--dicionário-de-siglas)
  - [3. ⚙️ OLTP — Processamento de Transações Online](#3-️-oltp--processamento-de-transações-online)
    - [Foco](#foco)
  - [4. 📈 OLAP — Processamento Analítico Online (DW)](#4--olap--processamento-analítico-online-dw)
    - [Tabelas](#tabelas)
      - [FactSales](#factsales)
      - [DimCustomer](#dimcustomer)
      - [DimProduct](#dimproduct)
    - [Foco](#foco-1)
  - [5. ↔️ Comparação Conceitual](#5-️-comparação-conceitual)
  - [6. 🧭 Conclusão](#6--conclusão)
    - [Fluxo típico em projetos reais](#fluxo-típico-em-projetos-reais)
    - [Possíveis Cenários:](#possíveis-cenários)
  - [7. 📚 Referências](#7--referências)


## 1. 🧠 Visão Geral
Os bancos de dados podem ser divididos entre `OLTP` (**Online Transaction Processing**) e `OLAP` (**Online Analytical Processing**).  
- `OLTP` foca em **operações diárias**
- `OLAP` é voltado para **análises e decisões estratégicas**, e normalmente chamamos de **data warehouse**, ou `DW`.

## 2. 🧾 Dicionário de Siglas
| Sigla | Significado |
|--------|-------------|
| OLTP | Online Transaction Processing |
| OLAP | Online Analytical Processing |
| DW | Data Warehouse |
| ETL | Extract, Transform, Load |
| ER | Entidade-Relacionamento |
| FK | Foreign Key |
| 3FN | Terceira Forma Normal |

## 3. ⚙️ OLTP — Processamento de Transações Online
Utilizado em bases de dados de aplicações comuns, um modelo `ER` (**Entidade-Relação**), que normalmente reflete as classes de objetos da aplicação.

Por exemplo, sistema de e-commerce:  
```bash
Customer
 ├── Order
 │    ├── OrderItem
 │    └── Payment
 └── Address
```

Cada tabela representa um objeto, com `FK` (**Foreign Keys**) ligandos as entidades.  
O principal objetivo: Evitar redundância e manter integridade de dados.  

➡️ Esta abordagem é excelente para escrita e consulta de registros individuais (como uma “order” ou “customer”). Todavia é ineficiênte para grandes querys analíticas, como:

> Total de faturamento por região nos últimos 6 meses, agrupado pelo seguimento do cliente

Para isso, seriam  necessários dezenas de joins.  

### Foco
- Alta frequência de **inserções e atualizações**
- Estrutura **normalizada** (3FN)
- Garantias **ACID**
- Usuários operacionais (ex: sistemas bancários, e-commerce)

## 4. 📈 OLAP — Processamento Analítico Online (DW)
Um data warehouse é modelado para ler de forma rápida e eficiente, sem lidar com escritas frequêntes ou transactions.

Ele usa um modelo Dimensional, normalmente Start (**Estrela**) ou Snowflake (**Floco de neve**).

Exemplo de `DW` utilizando o modelo Star:
> Este modelo está desnormalizado propositalmente, pois, a funcionalidade de `GROUP BY` através das dimensões é utilizada com frequência em querys analíticas.  

```mermaid
flowchart TB
    DimDate[DimDate]
    DimCustomer[DimCustomer]
    DimProduct[DimProduct]
    DimStore[DimStore]
    FactSales[FactSales]

    DimDate --> FactSales
    DimCustomer --> FactSales
    DimProduct --> FactSales
    DimStore --> FactSales
```

➡️ **Tabelas “Fact”**: Contêm dados numéricos e mensuráveis (total de vendas, quantidade, custo, etc).  
➡️ **Tabelas “Dimensions”**: Contêm dados/ atributos descritivos (Nome do cliente, região, categria do produto, etc).

### Tabelas
#### FactSales  
| DateKey |	CustomerKey |	ProductKey | 	Quantity |	Revenue |   
| --    | --    | --    | --    | -- |

#### DimCustomer  
| CustomerKey | Name | Age | Region |  
| --    | --    | --    | --    |

#### DimProduct  
| ProductKey | Name | Category |  
| --    | --    | --    |

### Foco  
- Dados históricos para **análise e estatísticas**
- Estrutura **desnormalizada** (Star Schema / Snowflake)
- Foco em **consultas complexas e agregações**
- Usuários analistas e gestores

## 5. ↔️ Comparação Conceitual  
| Conceito            | OLTP                  | OLAP                            |
| ------------------ | ---------------------------------- | ----------------------------------------- |
| **Entidade**         | Objeto ou tabela                    | Fato ou Dimensão                         |
| **Relacionamento**  | Many-to-many através de join entre tables       | Simplificado                   |
| **Normalização**  | 3ª Forma Normal para reduzir redundância | Desnormalizada para aumentar a performance da query |
| **Foco**          | Transactions e integridade         | Analytics e agregação                |
| **Dimenção/ Tempo** | Normlamente implicito (campos de created_at) | Explicito, tempo como um **dimenção**          |
| **Updates**        | Frequênte (INSERT, UPDATE, DELETE)  | Raros (append-only, ETL batches)           |

## 6. 🧭 Conclusão
Para foco na performance e base de dados dedicadas para o negócio é muito recomendado fazer uma abordagem mista utilizando `OLTP` para a base comum e processos de `ETL` para geração do `OLAP`. 

### Fluxo típico em projetos reais
1. Sistema OLTP → Database principal do projeto (normalized).
2. Processo ETL (Extract-Transform-Load) → Move e formata os dados periódicamente.
3. Sistema OLAP (DW) → Otimizado para análise.
4. Apresentação dos dashboards → Power BI, Tableau, Looker, etc.
```mermaid
flowchart LR
    A["1. 🧩 App DB (OLTP)"] --> B["2. ⚙️ ETL Job"]
    B --> C["3. 🏗️ Data Warehouse (OLAP)"]
    C --> D["4. 📊 Apresentação dos Dados<br/>(Dashboards)"]
```

### Possíveis Cenários:
| Cenário | Abordagem Ideal |
|----------|----------------|
| Operações diárias | **OLTP** |
| Análises e relatórios | **OLAP / Data Warehouse** |
| Alta demanda analítica | **ETL + OLAP** |

## 7. 📚 Referências
- Kimball, R. *The Data Warehouse Toolkit*  
- Inmon, W. *Building the Data Warehouse*  
- Microsoft Docs — [OLTP vs OLAP](https://learn.microsoft.com/en-us/sql/analysis-services/olap/olap-operations)
