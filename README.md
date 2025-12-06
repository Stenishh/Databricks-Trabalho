# Databricks - Trabalho Final

Este projeto implementa um pipeline de dados no Databricks seguindo a arquitetura Medallion (Bronze, Silver, Gold).

## 📋 Estrutura do Projeto

O projeto está organizado em notebooks sequenciais que processam dados através das diferentes camadas:

- **00_setup_env.ipynb** - Configuração inicial do ambiente e dependências
- **01_bronze_ingest.ipynb** - Ingestão de dados brutos (camada Bronze)
- **02_silver_transform.ipynb** - Transformação e limpeza de dados (camada Silver)
- **03_gold_kpis.ipynb** - Geração de KPIs e métricas de negócio (camada Gold)
- **04_analytics_validate.ipynb** - Validação e análise dos dados processados
- **job_final_Fernando.yaml** - Definição do job Databricks para orquestração

## 🏗️ Arquitetura Medallion

### Bronze Layer
Dados brutos ingeridos diretamente das fontes, mantendo o formato original.

### Silver Layer
Dados limpos, transformados e padronizados, prontos para análise.

### Gold Layer
Dados agregados e KPIs de negócio otimizados para consumo final.

## 🚀 Como Executar

### Execução Manual
Execute os notebooks na ordem sequencial:
1. `00_setup_env.ipynb`
2. `01_bronze_ingest.ipynb`
3. `02_silver_transform.ipynb`
4. `03_gold_kpis.ipynb`
5. `04_analytics_validate.ipynb`

### Execução via Job
O job está configurado em `job_final_Fernando.yaml` e pode ser executado através do Databricks CLI ou da interface web do Databricks.

```bash
# Deploy do job usando Databricks Asset Bundles
databricks bundle deploy
databricks bundle run Job_Trabalho_Final
```

## 📊 Pipeline de Dados

O pipeline segue o fluxo:
```
Setup → Bronze → Silver → Gold → Analytics/Validation
```

Cada etapa depende da conclusão da anterior, garantindo a integridade do processamento.

## 🔧 Tecnologias

- **Databricks**
- **Apache Spark**
- **Python/PySpark**
- **Delta Lake**

## 👤 Autor

Fernando Stein (fernandostein15@gmail.com)

## 📝 Notas

Este projeto foi desenvolvido como trabalho final do curso de Databricks.
