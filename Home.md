<!-- META products: [CE, LE, EE, UE] -->
<!-- DOCTOC SKIP -->
# About DBeaver

DBeaver is a universal database management tool for anyone who needs to work with data professionally.

<div align="center"><img src="images/dbeaver-head.png" width="300"/></div>

With DBeaver, you can manipulate your data as if working in a regular spreadsheet, create analytical reports from
records across various data storages, and export information in the desired format. For advanced database users, DBeaver
offers a powerful SQL editor, extensive administration features, tools for data and schema migration, database
connection session monitoring, and much more.

Focused on usability, DBeaver offers:

* Intuitive and modern user interface
* Enterprise-grade security features
* Support for a wide range of databases
* Seamless integration with cloud data sources
* Compatibility with extensions for Excel, Git, and more
* AI-powered assistance
* Rich set of tools for database management and analytics
* Multiplatform support for Windows, macOS, and Linux

# Table of contents

* ## Getting started
  * [First steps and basics](Getting-started.md)
  * [Installation guide](Installation.md)
  * [How to import license](How-to-Import-License.md)
  * [Application window overview](Application-Window-Overview.md)
  * [Basic operations](Basic-operations.md)

* ## Configure connection
  * [Guide to creating database connections](Create-Connection.md)
  * [Disconnecting from database](Disconnect-from-Database.md)
  * [Editing database connection](Edit-Connection.md)
  * [Invalidating and reconnecting to database](Invalidate-and-Reconnect-to-Database.md)
  * [Local client configuration](Local-Client-Configuration.md)
  * [Connection types](Connection-Types.md)
  * [Multiple datasource connections](Separate-Connections.md)
  * [Configure connection initialization settings](Configure-Connection-Initialization-Settings.md)
  * ### Network configuration settings
    * [SSH configuration](SSH-Configuration.md)
    * [SSL configuration](SSL-Configuration.md)
    * [Proxy configuration](Proxy-configuration.md)
    * [Kubernetes configuration](Kubernetes-configuration.md)
    * [AWS SSM configuration](AWS-SSM-Configuration.md)
    * #### System operations and security
      * [Shell commands](Working-with-Shell-Commands-in-DBeaver.md)
      * [Changing current user password](Change-current-user-password.md)
  * ### Database authentication models
    * [Authentication models overview](Database-authentication-models.md)
    * [Database native](Authentication-Database-Native.md)
    * [DBeaver profile](Authentication-DBeaver-profile.md)
    * [Kerberos authentication](Kerberos-Authentication.md)
    * [Microsoft Entra ID](Authentication-Microsoft-Entra-ID.md)
    * [Authentication MongoDB](Authentication-MongoDB.md)
    * [PostgreSQL Pgpass](Authentication-PostgreSQL-Pgpass.md)
    * [PostgreSQL SSPI (Windows SSO)](Authentication-PostgreSQL-SSPI.md)
    * [Oracle authentication models](Connecting-to-Oracle-databases.md)
    * [Authentication Salesforce](Authentication-Salesforce.md)
    * [Mysql two-factor authentication](Authentication-MySQL-Two-factor.md)
  * ### Cloud databases configuration
    * #### Cloud Explorer tools
      * [Cloud Explorer overview](Cloud-Explorer.md)
      * [AWS Cloud Explorer](AWS-Cloud-Explorer.md)
      * [Azure Cloud Explorer](Azure-Cloud-Explorer.md)
      * [Google Cloud Explorer](Google-Cloud-Explorer.md)
    * [Cloud Storage](Cloud-Storage.md)
    * #### Cloud settings in DBeaver
      * [Managing AWS permissions](AWS-Permissions.md)
      * [Azure Permissions](Azure-Permissions.md)
      * [Working with AWS SSO](AWS-SSO.md)
      * [Working with Google Cloud Explorer SSO](GCP-SSO.md)
      * [AWS credentials](AWS-Credentials.md)
      * [Google Cloud Explorer credentials](GCP-Credentials.md)
  * ### Driver settings
    * [Database drivers](Database-drivers.md)
    * [File-based driver properties](File-based-driver-properties.md)
    * [How to add additional artifacts to the driver](How-to-add-additional-artifacts-to-the-driver.md)
    * [ODBC JDBC driver](ODBC-JDBC-Driver.md)
    * [Deprecated legacy ODBC driver](Deprecated-legacy-ODBC-driver.md)
    * [JDBC time zones](JDBC-Time-Zones.md)
    * [JDBC tracing](JDBC-Tracing.md)
  * ### Security in DBeaver
    * [Security in DBeaver PRO](Security-in-DBeaver-PRO.md)
    * #### Password secure storage
      * [Password secure storage overview](Security.md)
      * [Master password](Managing-Master-Password.md)
      * [Automation (console) security](Automation-Security.md)
      * [Integrated security](Integrated-Security.md)
    * [Secret Providers](Secret-Providers.md)

* ## Databases support
  * ### Classic
    * [Apache Hive](Apache-Hive.md)
    * [Cassandra](Cassandra.md)
    * [ClickHouse](Clickhouse.md)
    * [Couchbase](Couchbase.md)
    * [Database driver IBM Db2](Database-driver-IBM-Db2.md)
    * [Greenplum](Database-driver-Greenplum.md)
    * [InfluxDB](InfluxDB.md)
    * [Microsoft SQL Server](Database-driver-Microsoft-SQL-Server.md)
    * [MongoDB](MongoDB.md)
      * [MongoDB authentication](Authentication-MongoDB.md)
    * [MySQL](Database-driver-MySQL.md)
      * [Mysql two-factor authentication](Authentication-MySQL-Two-factor.md)
    * [Netezza](Database-driver-Netezza.md)
    * [Oracle](Oracle.md)
      * [Oracle authentication models](Connecting-to-Oracle-databases.md)
      * [Oracle SQL Plus script execution](SQL-Plus-Script-Execution.md)
    * [PostgreSQL](Database-driver-PostgreSQL.md)
      * [Arrays](PostgreSQL-Arrays.md)
      * [Extensions](PostgreSQL-Extensions.md)
      * [Pgpass authentication](Authentication-PostgreSQL-Pgpass.md)
      * [SSPI authentication (Windows SSO)](Authentication-PostgreSQL-SSPI.md)
    * [Redis](Redis.md)
    * [Salesforce](Database-driver-Salesforce.md)
      * [Salesforce authentication](Authentication-Salesforce.md)
    * [Teradata](Database-driver-Teradata.md)
  * ### Cloud
    * AWS
      * [Athena](Database-driver-Amazon-Athena.md)
      * [DocumentDB](AWS-DocumentDB.md)
      * [DynamoDB](AWS-DynamoDB.md)
      * [Keyspaces](AWS-Keyspaces.md)
      * [Neptune](Database-driver-Neptune.md)
      * [Redshift](Database-driver-Amazon-Redshift.md)
      * [Timestream](Database-driver-Amazon-Timestream.md)
    * Azure
      * [CosmosDB](Database-driver-CosmosDB.md)
      * [Databricks](Database-driver-Azure-Databricks.md)
    * Google
      * [AlloyDB for PostgreSQL](Database-driver-AlloyDB-for-PostgreSQL.md)
      * [BigQuery](Database-driver-BigQuery.md)
      * [Bigtable](Google-Bigtable.md)
      * [Cloud SQL for MySQL](Database-driver-MySQL-on-Google-Cloud.md)
      * [Cloud SQL for PostgreSQL](Database-driver-PostgreSQL-on-Google-Cloud.md)
      * [Cloud SQL for SQL Server](Database-driver-Microsoft-SQL-Server-on-Google-Cloud.md)
      * [Firestore](Database-driver-Firestore.md)
      * [Spanner](Database-driver-Google-Cloud-Spanner.md)
    * [Snowflake](Snowflake.md)
  * ### Embedded
    * [SQLite](Database-driver-SQLite.md)
  * ### File drivers
    * [Multi Source](Database-driver-Files-MultiSource.md)
    * [CSV](Database-driver-CSV.md)
    * [JSON](Database-driver-JSON.md)
    * [Parquet](Database-driver-Parquet.md)
    * [XLSX](Database-driver-XLSX.md)
    * [XML](Database-driver-XML.md)
* ## Database Navigator panel
  * [Database Navigator overview](Database-Navigator.md)
  * [Simple and advanced View](Simple-and-Advanced-View.md)
  * [Configuring Filters](Configure-Filters.md)
  * [Filter Database objects](Filter-Database-Objects.md)
  * [Bookmarks](Bookmarks.md)
* ## Projects workspace
  * [Projects overview](Projects.md)
  * [Projects View](Projects-View.md)
  * [Project Explorer](Project-Explorer.md)
  * [Project security](Project-security.md)
* ## Editors in DBeaver
  * [Editors overview](Database-Object-Editor.md)
  * ### Data Editor tools
    * [Data Editor overview](Data-Editor.md)
    * #### Viewing and editing data
      * [Data View and Format](Data-View-and-Format.md)
      * [Data Filters](Data-Filters.md)
      * [Data viewing and editing](Data-Viewing-and-Editing.md)
      * [Data refresh](Data-Refresh.md)
      * [Navigation](Navigation.md)
    * #### Data operations
      * [Managing Panels](Panels.md)
      * [Managing Data formats](Managing-Data-Formats.md)
      * [Managing Charts](Managing-Charts.md)
    * #### Advanced data types
      * [Working with Spatial Geographic Information System (GIS) data](Working-with-Spatial-GIS-data.md)
        * [GIS examples](GIS-examples.md)
      * [Working with XML and JSON](Working-with-XML-and-JSON.md)
      * [Virtual column expressions](Virtual-column-expressions.md)
      * [Virtual keys](Virtual-Keys.md)
    * [Mock Data generation](Mock-Data-Generation-in-DBeaver.md)
  * ### SQL Editor tools
    * [SQL Editor overview](SQL-Editor.md)
    * #### Query execution and management tools
      * [SQL Execution](SQL-Execution.md)
      * [Query execution plan](Query-Execution-Plan.md)
      * [Script management](Script-Management.md)
    * #### Query development and assistance tools
      * [SQL Assist and Auto Complete](SQL-Assist-and-Auto-Complete.md)
      * [SQL templates](SQL-Templates.md)
      * [Visual Query builder](Visual-Query-Builder.md)
      * [SQL Formatting](SQL-Formatting.md)
      * [Variables panel](Variables-panel.md)
      * [Spelling](Spelling.md)
    * [SQL Terminal](SQL-Terminal.md)
    * ##### AI Assistance
      * [AI Smart Assistance](AI-Smart-Assistance.md)
      * [AI Smart-completion](AI-smart-completion.md)
      * [AI Chat](AI-chat.md)
      * [AI Commands](AI-command.md)
      * [AI Assistance settings](AI-Assistance-settings.md)
      * [Disable AI assistance](Disable-AI-assistance.md)
    * [Client Side Commands](Client-Side-Scripting.md)
      * [Export Command](Export-Command.md)
  * ### Entity Relation Diagrams
    * [Diagrams overview](ER-Diagrams.md)
    * [Database Structure Diagrams](Database-Structure-Diagrams.md)
    * [Custom Diagrams](Custom-Diagrams.md)
    * [Edit mode for Diagrams](Edit-mode.md)
  * [Properties Editor](Properties-Editor.md)
  * [SQL Code Editor](SQL-Code-Editor.md)
  * [Dashboards](Dashboards.md)
  * ### Work with transactions in DBeaver
    * [Transaction log](Transaction-Log.md)
    * [Pending Transactions](Pending-Transactions.md)
    * [Auto and manual commit modes](Auto-and-Manual-Commit-Modes.md)
  * [Query Manager](Query-Manager.md)
* ## Data import/export and operations
  * [Data transfer](Data-transfer.md)
    * [Data import](Data-import.md)
      * [Data import and replace](Data-Import-and-Replace.md)
    * [Data export](Data-export.md)
      * [Data transfer external storage](Data-transfer-external-storage.md)
    * [Data migration](Data-migration.md)
    * [Data transfer via email](Data-transfer-email.md)
  * [Data compare](Data-compare.md)
  * [Backup and restore](Backup-Restore.md)
* ## Schema compare
  * [Schema compare overview](Schema-compare.md)
  * [Using Liquibase in DBeaver](Using-Liquibase-in-DBeaver.md)
* ## Search
  * [Search overview](Search-Tool.md)
  * [Data Search](Data-Search.md)
  * [Database full text Search](DB-Full-Text-Search.md)
  * [Database metadata Search](DB-Metadata-Search.md)
  * [File Search](File-Search.md)
* ## Tasks
  * [Task management](Task-Management.md)
  * [Task Scheduler](Task-Scheduler.md)
  * [Composite Tasks](Composite-Tasks.md)
* ## Integrated tools
  * [GIT integration](Project-team-work.md)
  * [Tableau integration](Tableau-integration-in-DBeaver.md)
  * [Database debugger (PostgreSQL)](PGDebugger.md)
  * [Optional extensions](Optional-extensions.md)
  * [Eclipse extensions](Eclipse-extensions.md)
  * [Extension office for Data Transfer](Extension-Office.md)
* ## DBeaver configuration
  * ### User interface in DBeaver
    * [Accessibility](Accessibility-Guide.md)
    * [User interface themes](User-Interface-Themes.md)
    * [UI language](UI-Language.md)
    * [Toolbar customization](Toolbar-Customization.md)
    * [Views](Views.md)
    * #### Workspace
      * [Workspace location](Workspace-Location.md)
      * [Resetting your workspace](Reset-workspace.md)
  * [Keyboard shortcuts](Shortcuts.md)
  * [Certificate management](Managing-Truststore-Settings.md)
  * [Importing CA certificates from your local Java into DBeaver](Importing-CA-certificates-from-your-local-Java-into-DBeaver.md)
  * [Configuration files](Configuration-files-in-DBeaver.md)
* ## DBeaver editions
  * [Enterprise edition](Enterprise-Edition.md)
  * [Lite edition](Lite-Edition.md)
  * [Ultimate edition](Ultimate-Edition.md)
* ## Tutorials
  * [New table creation](New-Table-Creation.md)
    * [Incorporating triggers](Incorporating-Triggers.md)
    * [Creating columns](Creating-columns.md)
    * [Creating Indexes](Creating-Indexes.md)
    * [Implementing constraints](Implementing-Constraints.md)
    * [Utilizing foreign keys](Utilizing-Foreign-Keys.md)
  * [How to create a sample database](Sample-Database.md)
  * [How to work with database Partitions](How-to-work-with-database-Partitions.md)
  * [How to import connections from external tools](How-to-import-Connections-from-External-Tools.md)
* ## Support and development
  * ### Admin preferences in DBeaver
    * [Admin manage preferences](Admin-Manage-Preferences.md)
    * [Admin manage connections](Admin-Manage-Connections.md)
    * [Admin manage drivers](Admin-Manage-Drivers.md)
    * [Admin preference restrictions](Admin-Preference-Restrictions.md)
    * [Admin variables](Admin-Variables.md)
    * [Pre-configured variables](Pre-configured-Variables.md)
  * ### [Command line](Command-Line.md)
  * ### [Session manager](Session-Manager-Guide.md)
  * ### Troubleshooting in DBeaver
    * [Error Log](Log-files.md)
    * [Background Tasks](Background-Tasks.md)
    * [Troubleshooting system issues](Troubleshooting-system-issues.md)
    * [Making a thread dump](Making-a-thread-dump.md)
    * [Posting issues](Posting-issues.md)
    * [How to set a variable if dbeaver.ini is read only](How-to-set-a-variable-if-dbeaver-ini-is-read-only.md)
    * #### License administration
      * [License administration overview](License-Administration.md)
      * [How to import license](How-to-Import-License.md)
      * [How to reassign license](How-to-Reassign-License.md)
      * [Differences between license types](Differences-between-license-types.md)
  * [Windows Silent Install](Windows-Silent-Install.md)
  * [Snap Installation](Snap-installation.md)
  * [Statistics collection](Statistics-Collection.md)
  * [Release cycles](DBeaver-release-cycles.md)
  * [Technical support information](Customer-technical-support-information.md)
  * ### Developer tools <!--CMD:SKIP-->
    * [Debug options](Debug-options.md) <!--CMD:SKIP-->
    * [Build from sources](Build-from-sources.md) <!--CMD:SKIP-->
    * [How to manage DBeaver snap package](How-to-manage-DBeaver-snap-package.md) <!--CMD:SKIP-->
    * [Developing in Eclipse](Develop-in-Eclipse.md) <!--CMD:SKIP-->
    * [3rd party dependencies](3rd-party-dependencies.md) <!--CMD:SKIP-->
    * [Developing in IDEA](Develop-in-IDEA.md) <!--CMD:SKIP-->
    * [Contribute your code](Contribute-your-code.md) <!--CMD:SKIP-->
    * [Localization](Localization.md) <!--CMD:SKIP-->
      * [Brazilian Portuguese standardization proposals](Brazilian-Portuguese-Standardization-proposals.md) <!--CMD:SKIP-->
    * [Unit tests](Unit-Tests.md) <!--CMD:SKIP-->


# Contacts

For technical support, feature suggestions, and any other questions, please use our <a href="https://github.com/dbeaver/dbeaver/issues">GitHub Issue tracker</a>
