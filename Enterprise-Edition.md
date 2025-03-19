<!-- META products: [CE, LE, EE, UE] -->


### Overview

[DBeaver Enterprise Edition](https://dbeaver.com/dbeaver-enterprise/) is ideal for users who need a powerful set of
tools for complex data environments. This edition goes beyond simple database tasks, enhancing data visualization, query
development, security features, and administrative tasks. It is a vital tool for professionals looking to improve their
productivity and manage data more effectively.

> **Note**: The DBeaver Enterprise Edition is designed for individual use only.

### Enterprise Edition features

The Enterprise Edition provides specialized tools and features that cater to the needs of businesses:

- **Data visualization**
    - **Data filtering and sorting**: Provides tools to filter and sort data directly within the
      database interface. [Learn more](Data-Filters.md).
    - **Color coding and highlighting**: Simplifies data analysis by color-coding and highlighting
      table rows and fields based on conditions. [Learn more](SQL-Code-Editor.md).
    - **Functional panels**: Enhance data manipulation by offering additional space in the Data Editor for managing
      complex data types, accessible via tabs in a dedicated panel. [Learn more](Panels.md).
    - **Tableau integration**: Facilitates integration with Tableau for advanced data visualization and
      analysis. [Learn more](Tableau-integration-in-DBeaver.md).

- **Query development**
    - **SQL Editor**: Provides code completion for easier writing, auto-formatting, spelling checks, and support for
      variables. [Learn more](SQL-Editor.md).
    - **Execution plan visualization**: Provides detailed visualizations of SQL execution
      plans. [Learn more](Query-Execution-Plan.md).
    - **Additional tools for query creation**:
        - **Visual Query Builder (VQB)**: Provides a graphical interface to construct SQL queries without writing
          code. [Learn more](Visual-Query-Builder.md).
        - **AI assistant**: Integrates an AI assistant and AI Chat to offer guidance and automation within the
          SQL Editor. [Learn more](AI-Smart-Assistance.md).
    - **SQL debugger**: Offers an SQL debugger specifically designed for PostgreSQL, aiding in query
      development and troubleshooting. [Learn more](PGDebugger.md)

- **Administrative tasks**
    - **Reverse engineering (ERD)**: Provides capabilities for reverse engineering databases into entity-relationship
      diagrams. [Learn more](ER-Diagrams.md).
    - **Forward engineering**:
        - **Metadata editor**: Enables the management and editing of database metadata. [Learn more](Database-Object-Editor.md).
        - **Edit mode for ER-Diagrams**: Offers functionalities for editing entity-relationship diagrams to aid in
          database design. [Learn more](Edit-mode.md).
    - **Administrative tools**:
        - **Backup and Restore**: Offers functionalities for backing up and restoring databases, ensuring data
          safety. [Learn more](Backup-Restore.md).
        - **Analyze and vacuum**: Tools for optimizing database performance by analyzing and vacuuming database objects.
    - **Permission and user management**: Manages database permissions and user accounts.
    - **Schema comparison**: Provides tools for comparing database schemas either within the same database or across
      different databases. [Learn more](Data-compare.md).
    - **Data comparison**: Offers tools for comparing data across databases or within different parts of the same
      database. [Learn more](Schema-compare.md).
    - **Mock data generator**: Provides tools for generating mock data, useful for testing and development
      purposes. [Learn more](Mock-Data-Generation-in-DBeaver.md).

- **Data migration**
    - **Export and Import from files**: Supports data export and import in up to 10 different file
      formats. [Learn more](Data-transfer.md).
    - **Direct transfer between databases**: Provides tools for efficient data migration directly between different
      databases or systems. [Learn more](Data-migration.md).

- **Security**
    - **Database authentication**: Implements database authentication mechanisms to secure access.
    - **Master and Project Password**:
      - **Master password**: Enables the use of a master password to enhance security across the
        DBeaver. [Learn more](Managing-Master-Password.md).
      - **Project password**: Facilitates the use of project-specific password to secure
        projects. [Learn more](Project-security.md).

- **Automation**
    - **Task manager**: A tool for managing and monitoring database tasks, enhancing productivity and
      organization. [Learn more](Task-Management.md).
    - **Task scheduler**: Allows for scheduling database tasks, automating routine
      operations. [Learn more](Task-Scheduler.md).
    - **Git integration**: Supports integration with Git for version control, and change
      tracking. [Learn more](Project-team-work.md).

#### Subscription model

The DBeaver Enterprise Edition is offered as an annual subscription, which should be renewed to continue receiving updates and
support.

[Discover more about the DBeaver Enterprise Edition and subscribe](https://dbeaver.com/dbeaver-lite/).

#### Integrated database drivers

The Enterprise Edition has a comprehensive set of JDBC drivers, offering connectivity to various databases without needing
separate downloads and configurations. Additionally, a versatile ODBC driver is supported for broader database
compatibility.

> For additional details on utilizing the ODBC driver, please consult the [ODBC-JDBC driver](ODBC-JDBC-Driver.md) article.

#### Supported databases

The Enterprise Edition provides support for a wide range of databases. Below are tables listing the databases available and
specifying whether the Enterprise Edition offers enhanced features compared to the Community Edition.

> **<sup>*</sup>** Enhanced features may include additional metadata capabilities, such as the ability to manage and
> interact with specific database objects unique to certain systems. For instance, managing **Datashares** in Redshift or
> handling **Sequences** in Netezza. These features also cover various advanced authentication methods, and numerous other
> functionalities designed to improve security and data management.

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
| [**DynamoDB**](AWS-DynamoDB.md)                        |               Not available in Community Edition                |
| **Elasticsearch**                                      |                                ✓                                |
| [**Firestore**](Database-driver-Firestore.md)          |               Not available in Community Edition                |
| **Gemfire XD**                                         |                                -                                |
| [**Google BigQuery**](Database-driver-BigQuery.md)     |                                ✓                                |
| [**Google Cloud Bigtable**](Google-Bigtable.md)        |               Not available in Community Edition                |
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
