DuckLake demo
================

DuckLake is an integrated data lake and catalog format.

DuckLake Three-Component Architecture:

* The catalog manages metadata: table definitions, schema evolution, transaction history, and references to physical data files
* The storage layer manages the data itself: typically large, immutable files that must scale efficiently as data volume grows
* The compute layer executes queries: reading metadata from the catalog and data from storage to produce results

![DuckLake Specification](ducklake-schema.png)

DuckLake architecture:

![DuckLake Architecture](./ducklake-architecture.png)

# Setup

- [Local S3 JetBrains plugin](https://plugins.jetbrains.com/plugin/35345-local-s3): Local S3 server with Iceberg support
- [PGX](https://github.com/pgrundev/pgx): Lightweight Postgres for AI agents

# OpenTable Format

![OpenTable Format](./open-table-format.png)

OpenTable format traits:

- Reliable ACID transactions
- Advanced data skipping
- Time travel
- Schema enforcement and evolution
- Full CRUD operations

# Features

* PostgreSQL database for metadata storage
* MinIO for data storage

![DuckLake PostgreSQL MinIO](./ducklake-pg-minio.png)

# Data Lakes

- lake1: a lake with DuckDB and MinIO
- lake2: a lake with DuckDB and Local File System
- lake2: a lake with PostgreSQL and MinIO

Please refer to [justfile](./justfile) for commands.

# Getting Started

- Start PostgreSQL and MinIO using Docker Compose: docker-compose up -d
- Use DuckDB CLI to create a new lake: `duckdb --cmd "ATTACH 'ducklake:lakes/lake2.ducklake' AS lake2; use lake2;"`
- Create `city` table from [demo.sql](./demo.sql)

# PostgreSQL as catalog metadata store

With `public` schema by default:

```
ATTACH 'ducklake:postgres:dbname=ducklake host=127.0.0.1 port=55432 user=ducklake password=123456' as lake3 (DATA_PATH 's3://lake3');
```

Assigned schema:

```
ATTACH 'ducklake:postgres:dbname=ducklake host=127.0.0.1 port=55432 user=ducklake password=123456' as lake3 (DATA_PATH 's3://lake3', METADATA_SCHEMA 'ducklake');
```

Secret style:

```sql

-- secret for local-s3
CREATE
SECRET local_s3_secret (
        TYPE s3,
        ENDPOINT '127.0.0.1:39000',
        USE_SSL false,
        URL_STYLE 'path'
    );
-- secret for MinIO
create
secret ducklake_minio (
       type s3,
       key_id 'minioadmin',
       secret 'minioadmin',
       endpoint '127.0.0.1:9000',
       use_ssl false,
       url_style 'path'
);

-- secret for s3mock
CREATE OR REPLACE SECRET aliyun_oss_secret (
    TYPE s3,
    PROVIDER config,
    KEY_ID 'foo',
    SECRET 'bar',
    ENDPOINT '127.0.0.1:19090',
    URL_STYLE 'path',
    USE_SSL false,
    REGION 'us-east-1',
    SCOPE 's3://test-bucket/'
);

-- secret for aliyun oss
CREATE OR REPLACE SECRET aliyun_oss_secret (
    TYPE s3,
    PROVIDER config,
    KEY_ID 'xxx',
    SECRET 'yyy',
    ENDPOINT 'oss-cn-hangzhou.aliyuncs.com',
    URL_STYLE 'vhost',
    REGION 'oss-cn-hangzhou',
    SCOPE 's3://duckdb-oss/'
);

-- catalog with postgresql
CREATE SECRET catalog1 (
	TYPE DUCKLAKE,
	METADATA_PATH 'postgres:dbname=ducklake host=127.0.0.1 port=55432 user=ducklake password=123456',
	DATA_PATH 's3://lake1',
    METADATA_SCHEMA 'ducklake'
);
       
-- attach ducklake
ATTACH 'ducklake:catalog1' AS catalog1;

```

**Attention**: Please
refer [Add support for using secrets to manage DuckLake options and credentials](https://github.com/duckdb/ducklake/pull/200)

# Ducklake Friends

* [Neon](https://neon.com/): Ship faster with Postgres
* [Tigris](https://tigrisdata.com/): Globally Distributed S3-Compatible Object Storage
* [Moraine](https://github.com/morainedb/moraine): Run DuckLake entirely in object storage, no server required

# References

* [DuckLake](https://ducklake.select/)
* DuckLake: The Definitive Guide - https://learning.oreilly.com/library/view/ducklake-the-definitive/0642572317607/
* Welcome to the age of $10/month Lakehouses: https://tobilg.com/the-age-of-10-dollar-a-month-lakehouses
* Learn How to Use DuckLake with DuckDB to Build Datalakes on
  S3: https://medium.com/@shahsoumil519/learn-how-to-use-ducklake-with-duckdb-to-build-iceberg-tables-on-s3-274ca0495261
* DuckLake: This is your Data Lake on ACID https://www.definite.app/blog/ducklake
* Digging into Ducklake: https://rmoff.net/2025/06/02/digging-into-ducklake/
* DuckLake — DB over File sprawl: https://medium.com/dev-genius/ducklake-db-over-file-sprawl-6613e5c07028
* From DuckDB to DuckHouse: https://juhache.substack.com/p/from-duckdb-to-duckhouse
* Getting Started with DuckLake: A New Table Format for Your
  Lakehouse: https://motherduck.com/blog/getting-started-ducklake-table-format/
* Homemade Change Data Capture into
  DuckLake: https://medium.com/@wergstatt/homemade-change-data-capture-into-your-private-lake-e4978ebc23a7
* DuckDB enters the Lake House race: https://dataengineeringcentral.substack.com/p/duckdb-enters-the-lake-house-race
* Get your data ducks in a row with DuckLake: https://www.tigrisdata.com/blog/ducklake/
* Understanding Open Table Formats: https://delta.io/blog/open-table-formats/
* Data Time Travel with DuckLake and Tigris: https://www.tigrisdata.com/blog/ducklake-time-travel/
* Extract data from Databases into DuckLake: https://blog.slingdata.io/extract-data-from-databases-into-ducklake
* Thinking about DuckLake Architecture: https://www.linkedin.com/pulse/thinking-ducklake-architecture-miguel-peredo-z%C3%BCrcher-lt5ff/
* Building a Complete DuckLake Solution: From Local Development to Cloud Production: https://cfocoder.com/building-a-complete-ducklake-solution-from-local-development-to-cloud-production/
* Introducing target-ducklake: A Meltano Target For Ducklake - https://www.definite.app/blog/target-ducklake
* DuckLake on Apache Superset: https://medium.com/data-analytics-at-nesta/ducklake-on-apache-superset-d1b1b00c222a
* DuckLake for busy engineering managers: https://blog.incrementalforgetting.tech/p/ducklake-for-busy-engineering-managers
* What is DuckLake? The New Open Table Format Explained https://estuary.dev/blog/what-is-ducklake/
* Introducing DuckLake: Lakehouse Architecture Reimagined for the Modern Era - https://endjin.com/blog/2025/06/introducing-ducklake-lakehouse-architecture-reimagined-modern-era
* How Tables Grew a Brain: Iceberg, Hudi, Delta, Paimon, DuckLake https://medium.com/fresha-data-engineering/how-tables-grew-a-brain-iceberg-hudi-delta-paimon-ducklake-a617f34da6ce
* DuckLake by DuckDB Labs: https://www.ssp.sh/brain/ducklake/
* DuckLake: Learning from Cloud Data Warehouses to Build a Robust "Lakehouse": https://www.youtube.com/watch?v=z2GhznqtIz0
* Tech Review: DuckLake - From Parquet to Powerhouse: https://thefulldatastack.substack.com/p/tech-review-ducklake-from-parquet
* Is DuckLake a Step Backward? https://www.pracdata.io/p/is-ducklake-a-step-backward
* Building a DuckLake ... Open Source Style:  https://dataengineeringcentral.substack.com/p/building-a-ducklake-open-source-style
* How to Create Your Own Vector Data Warehouse with Ducklake: Part 2- Deployment: https://towardsdev.com/how-to-create-your-own-vector-data-warehouse-with-ducklake-part-2-deployment-5af459b8eb29
* DuckLake by DuckDB Labs: https://www.ssp.sh/brain/ducklake/
* [SwanLake](https://github.com/swanlake-io/swanlake/): an Arrow Flight SQL server backed by DuckDB, enabling fast data analytics and ingestion with datalake support.
* SwanLake: An Arrow Flight SQL Datalake Service Built on DuckDB + DuckLake https://www.wangfenjin.com/posts/swanlake-en/
* Data Inlining in DuckLake: Unlocking Streaming for Data Lakes: https://ducklake.select/2026/04/02/data-inlining-in-ducklake/
* The DuckLake Spec is so Simple, Even a Clanker Can Build One for Dataframes: https://ducklake.select/2026/05/04/ducklake-dataframe/
* Understanding DuckLake's Sorted Tables: https://thefulldatastack.substack.com/p/understanding-ducklakes-sorted-tables
* DuckLake in Production - Catalog and Storage: https://thefulldatastack.substack.com/p/ducklake-in-production-catalog-storage
* Bringing DuckLake to DataFusion: https://ducklake.select/2026/07/29/bringing-ducklake-to-datafusion/
* DuckLake in Production - Pipelines and Logic: https://thefulldatastack.substack.com/p/ducklake-in-production-pipelines
* Moving 1.24 Billion Rows To DuckLake: https://dean-joseph-murphy.medium.com/moving-1-24-billion-rows-to-ducklake-2d8d59bccd5f
* Building a Better DuckLake: https://dean-joseph-murphy.medium.com/building-a-better-ducklake-b168cc6560f9
* Building a Data Lakehouse with DuckDB and DuckLake: https://towardsdatascience.com/building-a-data-lakehouse-with-duckdb-and-ducklake/
* DuckLake in Production: Maintenance Strategy - https://thefulldatastack.substack.com/p/ducklake-in-production-maintenance
* Building a data lakehouse with DuckDB and DuckLake: https://levelup.gitconnected.com/building-a-data-lakehouse-with-duckdb-and-ducklake-2f59efe9fd4e
* DuckLake 1.1 solves the absurd complexity of data lakes at AI scale: https://thenewstack.io/ducklake-sql-lakehouse-metadata/
* Exploring DuckLake 1.1: https://thefulldatastack.substack.com/p/exploring-ducklake-1-1
