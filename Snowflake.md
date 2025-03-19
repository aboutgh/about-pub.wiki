<!-- META products: [CE, LE, EE, UE, TE] -->


You can read more about the Snowflake database in the Snowflake [documentation](https://docs.snowflake.com/).

## Connecting to the Snowflake database.

There are several ways to configure a database connection.

![](images/database/snowflake/connection-page.png)

Connection parameters

| Parameter   | Description                                                                                                                                       | Example                                       |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| Host        | Server host name                                                                                                                                  | https://account.region.snowflakecomputing.com |
| Post number | Server listener port                                                                                                                              | `443` (default)                               |
| Database*   | Database name                                                                                                                                     | `SNOWFLAKE_SAMPLE_DATA`                       |
| Warehouse*  | Cluster of compute resources in Snowflake. Warehouses are required for queries, as well as all DML operations, including loading data into tables | `SNOWFLAKE`                                   |
| Schema*     | Schema name                                                                                                                                       | `SAMPLE_DATA`                                 |

*Click on the "Test Connection" button to load the warehouse/database/schema list from the server.

## Authentication

### Database

| Parameter     | Description                                                                     | Example                              |
|---------------|---------------------------------------------------------------------------------|--------------------------------------|
| Username      | Database user name                                                              | ADMIN                                |
| Password      | Database user password                                                          | *****                                |
| Save password | Saves the user/password information in the local DBeaver configuration |
| Role          | Role for connection                                                             | `SYS`                                |
| Authenticator | Authenticator parameter/option                                                  | https://<okta_account_name>.okta.com |

<!-- PRO versions: [LE, EE, UE] start -->

### Private key

| Parameter     | Description                                                            | Example                             |
|---------------|------------------------------------------------------------------------|-------------------------------------|
| Username      | Database user name                                                     | ADMIN                               |
| Private key   | Path to encrypted or unencrypted private key                           | C:/Users/admin/Downloads/rsa_key.p8 |
| Key Password  | Private key password                                                   | *****                               |
| Save password | Saves the user/password information in the local DBeaver configuration |
| Role          | Role for connection                                                    | `SYS`                               |

### SSO Browser

Connection with the help of an external browser will be used.

| Parameter | Description         | Example |
|-----------|---------------------|---------|
| Username  | Database user name  | ADMIN   |
| Role      | Role for connection | SYS     |

<!-- PRO versions: [LE, EE, UE] end -->

### DBeaver Profile

You can use preconfigured connection profile here.

## Metadata

DBeaver provides an opportunity to view and manipulate such types of metadata:

- Databases
- Schemas
- Data types
- Tables
- Views
- Procedures and functions
- Sequences <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Stages <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Pipes <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Streams <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Tasks <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Materialized Views <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

> **Tip**: You can improve the performance in Snowflake by disabling metadata queries. For more information,
> see [Disabling Metadata Queries](Data-Editor.md#disabling-metadata-queries).

![](images/database/snowflake/metadata-types.png)

Table statistics are also available only in PRO DBeaver versions. As well as expanded metadata about tables and schemes.

![](images/database/snowflake/schema-metadata.png)
