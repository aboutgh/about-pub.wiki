<!-- META products: [CE, LE, EE, UE] -->


### Overview

[DBeaver Lite Edition](https://dbeaver.com/dbeaver-lite/) is tailored for users who need basic tools to work with
databases. This version offers a streamlined interface that focuses on simple database tasks like viewing data and
running queries. It is especially useful for business users who need an easy-to-use tool.

> **Note**: The DBeaver Lite Edition is designed for individual use only.

#### Lite Edition features

Key features included in the Lite Edition are designed to support everyday database tasks with minimal hassle:

- **Data Visualization**
    - **Color coding and highlighting**: Simplifies data analysis by color-coding and highlighting
      table rows and fields based on conditions. [Learn more](SQL-Code-Editor.md).
    - **Data filtering and sorting**: Provides tools to filter and sort data directly within the
      database interface. [Learn more](Data-Filters.md).
    - **Analytical charts**: Offers tool for creating analytical charts to represent data
      visually. [Learn more](Managing-Charts.md).
    - **Entity relationship diagrams**: Visualize database schemas through entity-relationship
      diagrams. [Learn more](ER-Diagrams.md).

- **Data import/export**
    - **Office formats support (XLS)**: Enables users to import and export data in Office formats, specifically
      Excel (`XLS`). [Learn more](Data-transfer.md).

- **Query development**
    - **AI assistant in SQL Editor**: Integrates an AI assistant and AI Chat to offer guidance and automation within the
      SQL Editor. [Learn more](AI-Smart-Assistance.md).
    - **Search in query history**: Enables searching through previous queries for easier management and reuse.
    - **Spelling**: Provides spelling verification to improve the quality and accuracy of SQL
      scripts. [Learn more](Spelling.md).
    - **Visual query builder**: Provides a graphical interface to construct SQL queries without writing
      code. [Learn more](Visual-Query-Builder.md).

- **Comprehensive security support**: Ensures secure access to databases within your environment, even if
  they are protected by Single Sign-On (SSO), Kerberos, SSL, and other security measures.

#### Subscription model

The DBeaver Lite Edition is offered as an annual subscription, which should be renewed to continue receiving updates and
support.

[Discover more about the DBeaver Lite Edition and subscribe](https://dbeaver.com/dbeaver-lite/).

#### Integrated database drivers

The Lite Edition has a comprehensive set of JDBC drivers, offering connectivity to various databases without needing
separate downloads and configurations. Additionally, a versatile ODBC driver is supported for broader database
compatibility.

> For additional details on utilizing the ODBC driver, please consult the [ODBC-JDBC driver](ODBC-JDBC-Driver.md)
> article.

#### Supported databases

The Lite Edition provides support for a wide range of databases. Below are tables listing the databases available and
specifying whether the Lite Edition offers enhanced features compared to the Community Edition.

> **<sup>*</sup>** Enhanced features may include additional metadata capabilities, such as the ability to manage and
> interact with specific database objects unique to certain systems. For instance, managing **Roles** in Redshift.
> These features also cover various advanced authentication methods, and numerous other functionalities designed to
> improve security and data management.

##### Relational databases

| Database name                                                                        | Enhanced features<sup>*</sup> compared to the Community Edition |
|--------------------------------------------------------------------------------------|:---------------------------------------------------------------:|
| **Altibase**                                                                         |                                -                                |
| **Apache Arrow**                                                                     |               Not available in Community Edition                |
| **Apache Calcite Avatica**                                                           |                                ✓                                |
| **Apache Kylin**                                                                     |                                -                                |
| **Azure Databricks**                                                                 |                                ✓                                |
| **Azure SQL Server**                                                                 |                                ✓                                |
| **Babelfish via TDS (beta)**                                                         |                                ✓                                |
| **CUBRID**                                                                           |                                ✓                                |
| **Cache**                                                                            |                                -                                |
| [**ClickHouse**](Clickhouse.md)                                                      |                                -                                |
| [**ClickHouse (Legacy)**](Clickhouse.md)                                             |                                ✓                                |
| [**CloudSQL - MySQL**](Database-driver-MySQL-on-Google-Cloud.md)                     |               Not available in Community Edition                |
| [**CloudSQL - PostgreSQL**](Database-driver-PostgreSQL-on-Google-Cloud.md)           |               Not available in Community Edition                |
| [**CloudSQL - SQL Server**](Database-driver-Microsoft-SQL-Server-on-Google-Cloud.md) |               Not available in Community Edition                |
| **CockroachDB**                                                                      |                                -                                |
| **CrateDB**                                                                          |                                -                                |
| **CrateDB (Legacy)**                                                                 |                                -                                |
| **Dameng**                                                                           |                                -                                |
| [**Db2 for IBM i**](Database-driver-IBM-Db2.md)                                      |                                ✓                                |
| [**Db2 for LUW**](Database-driver-IBM-Db2.md)                                        |                                -                                |
| [**Db2 for z/OS**](Database-driver-IBM-Db2.md)                                       |                                ✓                                |
| **Denodo 8**                                                                         |                                -                                |
| **Derby Embedded**                                                                   |                                -                                |
| **Derby Server**                                                                     |                                -                                |
| **Dremio**                                                                           |                                -                                |
| **DuckDB**                                                                           |                                -                                |
| **EDB**                                                                              |                                ✓                                |
| **Exasol**                                                                           |                                ✓                                |
| **Firebird**                                                                         |                                ✓                                |
| **Fujitsu Enterprise Postgres**                                                      |               Not available in Community Edition                |
| **GaussDB**                                                                          |                                -                                |
| [**Google AlloyDB**](Database-driver-AlloyDB-for-PostgreSQL.md)                      |               Not available in Community Edition                |
| **Google Cloud Spanner**                                                             |                                ✓                                |
| [**Greenplum**](Database-driver-Greenplum.md)                                        |                                ✓                                |
| **H2 Embedded**                                                                      |                                ✓                                |
| **H2 Embedded V.2**                                                                  |                                -                                |
| **H2 Server**                                                                        |                                ✓                                |
| **H2GIS Embedded**                                                                   |                                -                                |
| **H2GIS Server**                                                                     |                                -                                |
| **HANA**                                                                             |                                ✓                                |
| **HSQL Embedded**                                                                    |                                -                                |
| **HSQL Server**                                                                      |                                -                                |
| **Informix**                                                                         |                                ✓                                |
| **Ingres**                                                                           |                                -                                |
| **InterSystems IRIS**                                                                |                                -                                |
| **JDBCX**                                                                            |                                -                                |
| **Jennifer**                                                                         |                                -                                |
| **MS Access (UCanAccess)**                                                           |                                -                                |
| [**MariaDB**](Database-driver-MariaDB.md)                                            |                                ✓                                |
| **Materialize**                                                                      |                                -                                |
| **MaxDB**                                                                            |                                -                                |
| **Mimer SQL**                                                                        |                                -                                |
| **MonetDB**                                                                          |                                -                                |
| [**MySQL**](Database-driver-MySQL.md)                                                |                                ✓                                |
| [**MySQL 5 (Legacy)**](Database-driver-MySQL.md)                                     |                                ✓                                |
| **NDB Cluster**                                                                      |                                -                                |
| **NetSuite**                                                                         |               Not available in Community Edition                |
| [**Netezza**](Database-driver-Netezza.md)                                            |                                ✓                                |
| **NuoDB**                                                                            |                                -                                |
| **ODBC**                                                                             |               Not available in Community Edition                |
| **OceanBase**                                                                        |                                -                                |
| **Ocient**                                                                           |                                -                                |
| **OmniSci (formerly MapD)**                                                          |                                -                                |
| **OpenEdge**                                                                         |                                -                                |
| **OpenSearch**                                                                       |                                ✓                                |
| [**Oracle**](Oracle.md)                                                              |                                ✓                                |
| **Pervasive SQL**                                                                    |                                -                                |
| [**PostgreSQL**](Database-driver-PostgreSQL.md)                                      |                                ✓                                |
| **PrestoDB**                                                                         |                                -                                |
| **PrestoSQL**                                                                        |                                -                                |
| **Raima**                                                                            |               Not available in Community Edition                |
| [**Redshift**](Database-driver-Amazon-Redshift.md)                                   |                                ✓                                |
| [**Redshift Serverless**](Database-driver-Amazon-Redshift.md)                        |                                ✓                                |
| **RisingWave**                                                                       |                                -                                |
| **SAP ASE jConnect**                                                                 |                                -                                |
| [**SQL Server**](Database-driver-Microsoft-SQL-Server.md)                            |                                ✓                                |
| [**SQL Server (Old driver, jTDS)**](Database-driver-Microsoft-SQL-Server.md)         |                                ✓                                |
| [**SQLite**](Database-driver-SQLite.md)                                              |                                ✓                                |
| [**SQLite Crypt**](Database-driver-SQLite.md)                                        |               Not available in Community Edition                |
| **SQream DB**                                                                        |                                -                                |
| [**Salesforce**](Database-driver-Salesforce.md)                                      |               Not available in Community Edition                |
| **Salesforce Data Cloud**                                                            |                                ✓                                |
| **SingleStore**                                                                      |                                ✓                                |
| [**Snowflake**](Snowflake.md)                                                        |                                ✓                                |
| **StarRocks**                                                                        |                                -                                |
| **Sybase jConnect**                                                                  |                                ✓                                |
| **Sybase jTDS**                                                                      |                                ✓                                |
| [**Teradata**](Database-driver-Teradata.md)                                          |                                ✓                                |
| **TiDB**                                                                             |                                -                                |
| **Trino**                                                                            |                                -                                |
| **Vertica**                                                                          |                                ✓                                |
| **Virtuoso**                                                                         |                                -                                |
| **Yellowbrick**                                                                      |                                -                                |
| **YugabyteDB**                                                                       |                                -                                |

##### Non-Relational databases

| Database name                                          | Enhanced features<sup>*</sup> compared to the Community Edition |
|--------------------------------------------------------|:---------------------------------------------------------------:|
| **Apache Drill**                                       |                                ✓                                |
| [**Apache Hive**](Apache-Hive.md)                      |                                ✓                                |
| **Apache Ignite**                                      |                                -                                |
| **Apache Kyuubi**                                      |                                -                                |
| **Apache Phoenix**                                     |                                -                                |
| **Apache Spark**                                       |                                -                                |
| [**Athena**](Database-driver-Amazon-Athena.md)         |                                ✓                                |
| [**Cassandra**](Cassandra.md)                          |               Not available in Community Edition                |
| **Cloudera Impala**                                    |                                -                                |
| **CosmosDB (Cassandra)**                               |               Not available in Community Edition                |
| [**CosmosDB (MongoDB)**](Database-driver-CosmosDB.md)  |               Not available in Community Edition                |
| **CouchDB**                                            |               Not available in Community Edition                |
| [**Couchbase**](Couchbase.md)                          |               Not available in Community Edition                |
| [**Couchbase 5+**](Couchbase.md)                       |               Not available in Community Edition                |
| [**CSV**](Database-driver-CSV.md)                      |                                +                                |
| **DBF**                                                |                                -                                |
| [**DocumentDB**](AWS-DocumentDB.md)                    |               Not available in Community Edition                |
| **Elasticsearch**                                      |                                ✓                                |
| **Gemfire XD**                                         |                                -                                |
| [**Google BigQuery**](Database-driver-BigQuery.md)     |                                ✓                                |
| [**InfluxDB**](InfluxDB.md)                            |               Not available in Community Edition                |
| [**InfluxDB 2**](InfluxDB.md)                          |               Not available in Community Edition                |
| [**InfluxDB 3**](InfluxDB.md)                          |               Not available in Community Edition                |
| [**Keyspaces**](AWS-Keyspaces.md)                      |               Not available in Community Edition                |
| **Machbase**                                           |                                -                                |
| [**MongoDB**](MongoDB.md)                              |               Not available in Community Edition                |
| **Neo4j**                                              |                                ✓                                |
| **Neptune**                                            |               Not available in Community Edition                |
| **Open Distro Elasticsearch**                          |                                ✓                                |
| **OrientDB**                                           |                                -                                |
| [**Parquet**](Database-driver-Parquet.md)              |               Not available in Community Edition                |
| [**Redis**](Redis.md)                                  |               Not available in Community Edition                |
| **ScyllaDB**                                           |               Not available in Community Edition                |
| **SnappyData**                                         |                                -                                |
| **Solr**                                               |                                -                                |
| **TDengine**                                           |                                ✓                                |
| **TDengine Cloud**                                     |                                ✓                                |
| **TimescaleDB**                                        |                                -                                |
| [**Timestream**](Database-driver-Amazon-Timestream.md) |               Not available in Community Edition                |
| [**XLSX**](Database-driver-XLSX.md)                    |               Not available in Community Edition                |
| **Yugabyte CQL**                                       |               Not available in Community Edition                |
