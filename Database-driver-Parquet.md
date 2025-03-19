<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/dbeaver-team-edition/) editions only.

### Overview

This guide provides instructions on how to set up and use Parquet files with DBeaver. The **Parquet** driver
allows you to work with Parquet data as if it were in a database. You can retrieve data and apply filters, sorting, and
other operations, even combining data from multiple files.

> **Important**: When using the **Parquet** driver, all connected Parquet files are read-only. To make changes,
> you need to update the original files outside DBeaver.

Before you start, you need to create a connection in DBeaver and select the appropriate **Parquet** driver. If you
haven’t done this, see our [Database Connection](Create-Connection.md) article.

![](images/database/parquet/parquet-driver.png)
<!-- PRO versions: [UE, TE] start -->
You can open and work with Parquet files stored in your [Cloud Storage](Cloud-Storage.md) directly in DBeaver. Double-click a file
to create a temporary connection. Files opened during a session appear in the **File databases** folder in [Database
Navigator](Database-Navigator.md). These temporary connections are removed when you close DBeaver.

<!-- PRO versions: [UE, TE] end -->

### Parquet Files driver connection settings

This section describes how to set up a connection using the **Parquet** driver. The connection settings page
requires the following fields:

![](images/database/parquet/parquet-connection-page.png)

| **Field**                 | **Description**                                                    | **Options**                                                                                                                                |
|---------------------------|--------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| **Connect by (Path/URL)** | Choose whether to connect using a local host path or a URL.        |                                                                                                                                            |
| **File paths**            | Specify the location of the Parquet file(s). Choose an action:     | When Editing or Adding, choose from:                                                                                                       |
|                           | - **Edit**: Modify an existing file or folder selection.           | - **File**: Select a single Parquet file.                                                                                                  |
|                           |                                                                    | - **Folder**: Choose a directory containing multiple Parquet files.                                                                        |
|                           | - **Add**: Add a new file or folder.                               | - **Remote**: Access a remote folder via [Cloud Storage](Cloud-Storage.md). This feature is available only in Ultimate and Team Editions.  |
|                           | - **Remove**: Delete a selected file or folder.                    |                                                                                                                                            |
| **Driver name**           | This field will be auto-filled based on your selected driver type. |                                                                                                                                            |
| **Driver settings**       | If there are any specific driver settings, configure them here.    |                                                                                                                                            |

> **Tip**: When using the **Folder** option, DBeaver scans the directory up to two levels deep for Parquet files. For
> more information, see [folder structure](#folder-structure). If you select a folder, DBeaver organizes files in
> schemas based on their directory structure.

### Features and capabilities

#### Advanced SQL query capabilities

The **Parquet** driver supports the full range of SQL queries:

- **Simple queries** (e.g., `SELECT * FROM table`): Data is read directly from the Parquet file.
- **Complex queries** (e.g., using `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`): When a complex query is executed for the
  first time, the driver imports the entire Parquet file into an [internal database](#internal-database) to enable advanced SQL
  functions. Subsequent queries run faster because the data is already imported into internal database.

#### Folder structure

When working with a folder containing multiple Parquet files, DBeaver organizes them as follows:

| Folder structure        | Schema in DBeaver       |
|-------------------------|----------------------------------|
| Root files              | `Default` schema                 |
| Subfolder files         | Schema named after the subfolder |
| Files in deeper folders | Ignored                          |

If your folder looks like this:

```
Data/
├── employees.parquet
├── sales.parquet
└── Reports/
    └── monthly.parquet
    └── yearly.parquet
```

DBeaver will create:

- `Default` schema: `employees`, `sales`
- `Reports` schema: `monthly`, `yearly`

> **Tip**: To focus on specific files, consider selecting individual files or folders when configuring the connection.

#### Internal database

When you execute a complex query (such as `WHERE`, `JOIN`, `GROUP BY`, or `ORDER BY`.), on a **Parquet** file for the first
time, the **Parquet** driver processes the data by importing it into a temporary internal SQLite database.

By default, this internal database stores data temporarily on the disk during your session and is cleared when DBeaver
restarts. To speed up queries on the same file in future sessions, you can specify the `internalDbFilePath` option in
the **Driver properties** tab (e.g., `C:\User\database.db`) to reuse the processed data.

![](images/database/parquet/internal-database-settings.png)

> For more details on driver properties, see [File-based driver properties](File-based-driver-properties.md).

#### Additional features

DBeaver provides additional features compatible with **Parquet** driver, but not exclusive to it:

| Category           | Feature                                         |
|--------------------|-------------------------------------------------|
| Data Transfer      | [Data Export](Data-export.md)     |
| Data Visualization | [Visual Query Builder](Visual-Query-Builder.md) |
|                    | [Charts](Managing-Charts.md)                    |
