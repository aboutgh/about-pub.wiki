<!-- META products: [CE, LE, EE, UE, TE] -->


### Overview

For Oracle database users, DBeaver supports script execution through Oracle **SQL Plus**.

To use this feature:

- Ensure **SQL Plus** is installed on your system and properly configured to connect to your Oracle database. For more
  details on configuring **SQL Plus**,
  see [official Oracle documentation](https://docs.oracle.com/database/121/SQPUG/pt_one.htm#sthref33).
- Configure your [Oracle](Oracle.md) database connection.
- Ensure your local client configuration is correct to avoid connection issues. For more information on a Local client,
  see [Local client configuration](Local-Client-Configuration.md).

### Executing scripts
   1. In the [Database Navigator](Database-Navigator.md), select a schema within your Oracle database.
   2. Right-click to open the context menu and choose **Tools -> Execute in SQL Plus**.
   3. A wizard opens, prompting you to select the path to your script.
   4. After selecting your script, click **Start** and wait for the script execution to complete.
