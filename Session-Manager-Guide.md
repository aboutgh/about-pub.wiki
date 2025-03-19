<!-- META products: [CE, LE, EE, UE, TE] -->


### Overview

The Session Manager in DBeaver provides you with control and visibility into your sessions, allowing you to terminate,
disconnect, view and search for sessions, as well as perform several other actions.

### Supported databases

- Altibase
- [AlloyDB](Database-driver-AlloyDB-for-PostgreSQL.md)
- [Db2 for LUW](Database-driver-IBM-Db2.md)
- Exasol
- Fujitsu Enterprise Postgres
- [Greenplum](Database-driver-Greenplum.md)
- [MariaDB](Database-driver-MariaDB.md)
- [MongoDB](MongoDB.md)
- [MySQL](Database-driver-MySQL.md)
- [MySQL on Google Cloud](Database-driver-MySQL-on-Google-Cloud.md)
- [Netezza](Database-driver-Netezza.md)
- [Oracle](Oracle.md)
- [PostgreSQL](Database-driver-PostgreSQL.md)
- [PostgreSQL on Google Cloud](Database-driver-PostgreSQL-on-Google-Cloud.md)
- [Redshift](Database-driver-Amazon-Redshift.md)
- [Microsoft SQL Server](Database-driver-Microsoft-SQL-Server.md)
- [Microsoft SQL Server on Google Cloud](Database-driver-Microsoft-SQL-Server-on-Google-Cloud.md)

### How to use

To open the Session Manager:

1) In the [**Database Navigator**](Database-Navigator.md), navigate to your desired database.

2) Go to the **Administer** section.

3) Double-click on **Session Manager** or right-click and select **View Session Manager**.

![](images/ug/tools/session_manager/session-manager-editor.png)

Once you have opened the **Session Manager**, you will have access to a variety of functionalities based on your database type.
To access these functionalities, you must right-click on the desired session, or select the session and use the
buttons in the bottom toolbar of the Editor. Here is a rundown of the buttons and their functionalities:

| Button                          | Image                                                                      | Description                                                                            |
|---------------------------------|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| **Kill Session**                | ![](images/ug/tools/session_manager/kill-session-button.png)               | Terminates the selected session forcefully.                                            |
| **Disconnect Session**          | ![](images/ug/tools/session_manager/disconnect-session-button.png)         | Disconnects the selected session from the server.                                      |
| **Show Active/All Connections** | ![](images/ug/tools/session_manager/show-all-connection-button.png)        | Toggles between displaying only the active sessions and all sessions in your database. |
| **Show Background**             | ![](images/ug/tools/session_manager/show-background-connection-button.png) | Reveals background processes that are running in the session.                          |
| **Show Inactive**               | ![](images/ug/tools/session_manager/show-inactive-connection-button.png)   | Shows the sessions that are currently inactive in your database.                       |
| **Refresh**                     | ![](images/ug/tools/session_manager/refresh-sessions-button.png)           | Updates the session list to reflect the current state of the database.                 |
| **Configure Auto-Refresh**      | ![](images/ug/tools/session_manager/configure-auto-refresh-button.png)     | Allows you to set up automatic refreshing of the session list.                         |
| **SQL Script**                  | ![](images/ug/tools/session_manager/sql-button.png)                        | Calls a SQL script that will display sessions in a table format.                       |







