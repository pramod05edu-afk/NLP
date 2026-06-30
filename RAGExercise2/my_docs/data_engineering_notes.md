# Data Engineering – Course Notes

## What is Data Engineering?

Data engineering is the discipline of designing, building, and maintaining the infrastructure and pipelines that allow organizations to collect, store, process, and serve data at scale. While data scientists focus on modeling and analysis, data engineers build the plumbing that makes that analysis possible.

The core responsibilities of a data engineer include:
- Ingesting data from heterogeneous sources (APIs, databases, streaming platforms, files)
- Transforming raw data into clean, structured formats suitable for analysis
- Loading processed data into data warehouses or lakes
- Ensuring pipeline reliability, monitoring, and recovery from failures

## ETL vs ELT

The traditional approach to data integration is Extract, Transform, Load (ETL). In ETL, data is extracted from source systems, transformed in a staging environment, and then loaded into the destination system.

The modern approach, increasingly favored with cloud data warehouses, is Extract, Load, Transform (ELT). Here, raw data is loaded first into a warehouse like BigQuery, Snowflake, or Redshift, and transformations are performed inside the warehouse using SQL. This approach is more scalable and allows business analysts to define transformations themselves using tools like dbt.

## Batch vs Streaming

Batch processing involves processing data in fixed intervals — hourly, daily, or weekly jobs. Apache Spark is the most widely used framework for batch processing at scale. Batch jobs are simpler to reason about but introduce latency: data is only available after the batch completes.

Streaming processing handles data continuously as it arrives. Apache Kafka is the dominant messaging platform for streaming architectures. Apache Flink and Spark Streaming are commonly used for stateful stream processing. Streaming is necessary for real-time use cases such as fraud detection, clickstream analytics, and IoT sensor monitoring.

## Data Modeling

Good data modeling is critical for query performance and analytical usability. The most common modeling patterns for analytical databases are:

**Star schema**: A central fact table recording events (sales, clicks, transactions) surrounded by dimension tables (customers, products, time). This design optimizes read performance for analytical queries.

**Snowflake schema**: A normalized variant of the star schema where dimension tables are further decomposed into sub-dimensions. Reduces storage redundancy but increases query complexity.

**Data Vault**: A methodology for enterprise data warehouses that separates hubs (entities), links (relationships), and satellites (descriptive attributes). Designed for auditability and historical tracking.

## Modern Data Stack

The modern data stack refers to a collection of cloud-native, modular tools that together cover the full data engineering lifecycle:

- **Ingestion**: Fivetran, Airbyte, Stitch
- **Storage**: Snowflake, BigQuery, Databricks Lakehouse
- **Transformation**: dbt (data build tool)
- **Orchestration**: Airflow, Prefect, Dagster
- **Visualization**: Looker, Metabase, Tableau

These tools have largely replaced the monolithic enterprise data warehouse platforms of the previous decade and have democratized data engineering by lowering the infrastructure burden.

## Data Quality

Data quality is often cited as the most significant practical challenge in data engineering. Common issues include:

- Missing or null values in critical fields
- Schema drift — upstream sources changing column types or names without warning
- Duplicate records from re-processed event streams
- Timezone inconsistencies across distributed systems
- Encoding issues in text fields from legacy source systems

Tools like Great Expectations and Monte Carlo provide automated data quality testing and anomaly detection. The principle of "data contracts" — formal agreements between data producers and consumers about the schema and semantics of a dataset — is gaining traction as a solution to schema drift.

## Pipeline Orchestration

Orchestration tools manage the scheduling, dependency resolution, and monitoring of data pipelines. Apache Airflow, originally developed at Airbnb, uses Python-defined DAGs (Directed Acyclic Graphs) to express pipeline dependencies. Prefect and Dagster are newer alternatives that address some of Airflow's operational complexity.

Key concepts in orchestration include:
- **Idempotency**: re-running a pipeline job produces the same result
- **Backfilling**: re-processing historical data after a bug fix or schema change
- **SLA monitoring**: alerting when pipelines do not complete within expected time windows
