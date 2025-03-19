<!-- META products: [CE, LE, EE, UE, TE] -->


### Overview

This section provides guidance on configuring and using AWS Redshift with DBeaver.

AWS Redshift is a fully managed data warehouse service known for its high performance and scalability in handling large
datasets. An important aspect of Redshift is that it is based on open standard PostgreSQL, which means it shares numerous settings and
capabilities similar to PostgreSQL databases. For detailed information about AWS Redshift's features, visit
the [AWS Redshift documentation](https://aws.amazon.com/redshift/features/).

Before you start, you must create a connection in DBeaver and select Redshift. If you have not done this, please refer to
our [Database Connection](Create-Connection.md) article.

DBeaver interacts with the AWS Redshift server using a specific driver. It supports all versions of AWS Redshift, but the correct
driver must be selected:

- **Redshift** – Recommended for most use cases.
- **Redshift Serverless** – Use only if connecting to Redshift Serverless. This driver has known issues with
  multithreading and handling large result sets.

![](images/database/redshift/redshift-drivers.png)

<!-- PRO versions: [UE, TE] start -->
> **Tip**: DBeaver can connect to the AWS Redshift databases using the [Cloud Explorer](AWS-Cloud-Explorer.md).
<!-- PRO versions: [UE, TE] end -->

#### Redshift specialty

AWS Redshift is an optimized database service designed for large-scale data warehousing and analytics, supporting a wide
array of SQL operations. Its foundation in PostgreSQL, through a modified version tailored for its query processing, allows
Redshift to support many of the standard SQL features of PostgreSQL. In addition to its PostgreSQL roots, a key feature of
AWS Redshift is its columnar data storage. This approach to data storage is particularly efficient for analytics, as it
allows for faster retrieval of specific columns, optimizing the performance for query-heavy workloads typically associated
with data warehousing. However, it is important to note that AWS Redshift does not fully support referential integrity
constraints, such as foreign keys. For more detailed information, refer to
the [AWS Redshift database documentation](https://docs.aws.amazon.com/redshift/).

For a detailed overview of the supported features and capabilities of AWS Redshift within DBeaver, please see the section
on [Powering Redshift with DBeaver](#powering-redshift-with-dbeaver).

### Setting up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH, SSL, Proxies, Kubernetes, and the setup of ODBC/JDBC drivers for Redshift.

### Redshift connection settings

In this subsection, we will outline the settings for establishing a direct connection to a Redshift database using DBeaver.
Correctly configuring your connection ensures seamless interaction between DBeaver and your Redshift database.

1) The first page of the connection settings requires you to fill in specific fields to establish the initial connection.

![](images/database/redshift/redshift-connection-main.png)

| Field                     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Connect by (Host/URL)** | Choose whether you want to connect using a host or a URL.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Driver Type**           | [Select the appropriate driver](#odbc-and-jdbc-driver-configuration) for your Redshift database.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **URL**                   | If you are connecting via URL, enter the URL of your Redshift database here. This field is hidden if you are connecting via the host.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Host/Instance**         | If you are connecting via host or instance, enter the address of your AWS Redshift database here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Database**              | Enter the name of the Redshift database you want to connect to.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Show all databases**    | Displays all databases in the [database navigator](Database-Navigator.md). <br>  **Note**: This option works only when the **Host** connection type is selected. It does not work when connecting via **URL**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Port**                  | Enter the port number for your Redshift database. The default Redshift port is `5439`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Authentication**        | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br> - [Native Database Authentication](Authentication-Database-Native.md)<br> - [PostgreSQL PgPass](Authentication-PostgreSQL-Pgpass.md)<br> - [AWS Redshift IAM](AWS-Credentials.md)  <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/><br> - [DBeaver Profile Authentication](Authentication-DBeaver-profile.md)  <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/><br>  - [PostgreSQL Kerberos](Kerberos-Authentication.md)  <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/><br> - [PostgreSQL SSPI (Windows SSO)](Authentication-PostgreSQL-SSPI.md)  <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/> <br><br> You can also read about [security in DBeaver PRO](Security-in-DBeaver-PRO.md).   |
| **Connection Details**    | Provide [additional connection details](#connection-details) if necessary.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Driver Name**           | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Driver Settings**       | If there are any [specific driver settings](#redshift-driver-properties), configure them here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

2) The second page of the connection settings offers additional options that allow you to customize your further
   connection to the Redshift database.

![](images/database/redshift/redshift-connection-second-page.png)

| Field                                           | Description                                                                                                                                                                        |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Show template databases**                     | Displays template databases. This option is available when **Show all databases** is checked.                                                                                      |
| **Show databases not available for connection** | Show databases not available for connection in database list. This option is available when **Show all databases** is checked.                                                     |
| **Show databases statistics**                   | Displays statistics for databases.                                                                                                                                                 |
| **Read all data types**                         | Reads all data types from the server (including arrays).                                                                                                                           |
| **Read table keys with columns**                | Enable reading table constraints during the column reading stage to ensure accurate recognition of keys. Note that this setting may decrease metadata loading performance.         |
| **Replace legacy timezone**                     | Replaces legacy timezone settings. Enable only if you need to connect with legacy timezones like **Europe/Kyiv** or **Asia/Calcutta**. Only these two timezones are affected.      |
| **Show `$$` quote as**                          | Displays `$$` quotes as code blocks or strings.                                                                                                                                    |
| **Show `$tagName$` quote as**                   | Displays `$tagName$` quotes as code blocks or strings.                                                                                                                             |

#### Connection details

The **Connection Details** section in DBeaver allows for further customization of your Redshift connection. This includes
options for adjusting the **Navigator View**, setting up **Security measures**, applying **Filters**, configuring **Connection
Initialization** settings, and setting up **Shell Commands**. Each of these settings can significantly impact your database
operations and workflow. For detailed guides on these settings, please refer to the following articles:

- [Connection Details Configuration](Create-Connection.md#connection-details)
- [Database Navigator](Database-Navigator.md)
- Security Settings Guide
- [Filters Settings Guide](Configure-Filters.md)
- [Connection Initialization Settings Guide](Configure-Connection-Initialization-Settings.md)
- [Shell Commands Guide](Working-with-Shell-Commands-in-DBeaver.md)

### Redshift driver properties

The settings for Redshift **Driver properties** enable you to adjust the performance of the Redshift JDBC and ODBC driver.
These adjustments can influence the efficiency, compatibility, and features of your Redshift database.

For a complete walkthrough on setting up Redshift JDBC and ODBC drivers properties, you can refer to the official
[AWS Redshift JDBC documentation](https://docs.aws.amazon.com/redshift/latest/mgmt/jdbc20-configuration-options.html)
and [AWS Redshift ODBC documentation](https://docs.aws.amazon.com/redshift/latest/mgmt/odbc20-configuration-options.html).
These guides detail each driver's properties and how they can be used to optimize Redshift database connections.

You can customize the Redshift driver in DBeaver via the **Edit Driver** page, accessible by clicking on the **Driver
Settings** button on the first page of the driver settings. This page offers a range of settings that can influence your
Redshift database connections. For a comprehensive guide on these settings, please refer to our [Database drivers](Database-drivers.md) article.

<!-- PRO versions: [LE, EE, UE, TE] start -->
### ODBC and JDBC Driver Configuration

DBeaver provides extensive capabilities for managing Redshift database connections via ODBC/JDBC drivers. This
functionality enables you to connect to your Redshift database using native ODBC drivers, offering an alternative when
specific DBeaver drivers are not available.

You can find a comprehensive, step-by-step guide on how to install the driver manager, set up drivers,
configure data sources, and establish connections in DBeaver in our [ODBC Driver Configuration](ODBC-JDBC-Driver.md) article.
<!-- PRO versions: [LE, EE, UE, TE] end -->

### Secure Connection Configurations

DBeaver supports secure connections to your Redshift database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes**, **AWS SSM** and **SSL** connections, can be found in various referenced articles. For a comprehensive understanding, please
refer to these articles:

- [**SSH Configuration**](SSH-Configuration.md)

- [**Proxy Configuration**](Proxy-configuration.md)

- [**SSL Configuration**](SSL-Configuration.md)

- [**Kubernetes Configuration**](Kubernetes-configuration.md) <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

- [**AWS SSM**](AWS-SSM-Configuration.md) <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

### Secure Storage with Secret Providers

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers.md).

## Powering Redshift with DBeaver

DBeaver provides a host of features designed for Redshift databases. This includes the ability to view schemas,
along with numerous unique capabilities aimed at optimizing database operations.

### Redshift database objects

DBeaver lets you view and manipulate a wide range of Redshift database objects. DBeaver has extensive support for
various Redshift metadata types, allowing you to interact with a wide variety of database objects, such as:

- Databases
    - Schemas
        - Tables
            - Columns
            - Constraints
            - Foreign Keys
            - Dependencies
            - References
        - Views
        - Functions
        - Data types
        - Aggregate functions
    - Users <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    - Groups <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    - Roles <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Administer
  - Jobs
  - Session Manager
- Datashares <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  - Objects <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  - Consumers <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

### Redshift additional features in DBeaver

DBeaver provides additional features compatible with Redshift, but not exclusive to it:

| Category           | Feature                                                                      |
|--------------------|------------------------------------------------------------------------------|
| Data Transfer      | [Data Import](Data-import.md)                                  |
|                    | [Data Export](Data-export.md)                                  |
| Data Visualization | [ERD Guide](ER-Diagrams.md)                                                  |
|                    | [Query Execution plan](Query-Execution-Plan.md)                              |
| Session Management | [Session Manager](Session-Manager-Guide.md)                                  |
| Schema Management  | [Schema Compare](Schema-compare.md) <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>                        |
| Data Generation    | [Mock Data Generation](Mock-Data-Generation-in-DBeaver.md) <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/> |
