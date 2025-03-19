<!-- META products: [CE, LE, EE, UE, TE] -->


### Overview

Data transfer is a crucial feature that enables you to export and import data in various formats as well as moving data
between tables in the same or to different databases.

> **Note**: The data transfer operation runs in the background, allowing you to continue working with your database
> during the export or import process. However, try to avoid changing data in the tables that have been selected for
> export or import until the process is complete.

### Supported formats

| **Export**                           | **Import**               |
|--------------------------------------|--------------------------|
| `Database` (table-to-table transfer) | `CSV`                    |
| `CSV`                                | `XLSX` <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/> |
| `DbUnit`                             | `XML` <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>  |
| `HTML`                               | `Table`                  |
| `JSON`                               |                          |
| `Markdown`                           |                          |
| `SQL`                                |                          |
| `Source code`                        |                          |
| `TXT`                                |                          |
| `XML`                                |                          |
| `Parquet` <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>          |                          |
| `XLSX` <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>             |                          |

### Export data

DBeaver allows you to export data from your database to various formats for use in other systems or applications.

> For more details, see [Data Export](Data-export.md).

![](images/dt/dt-export-format.png)

Depending on the selected format, exporting allows you to:

- Export query results or entire tables.
- Adjust data extraction, formatting, and encoding options.
- Set options for delimiters, character encoding, or `NULL` values.
- Use advanced features like multi-threading for large exports or adding data to existing files (e.g., Excel).
- Save export configurations as tasks for repeated use.

### Import data

DBeaver enables you to import data from external sources into your database, making it easy to fill tables with new or updated information.

> For more details, see [Data Import](Data-import.md).

![](images/dt/xlsx/dt-xlsx-import-source.png)

Depending on the selected format, importing allows you to:

- Import data into tables from external files or sources.
- Map columns from source files to database tables.
- Adjust file-specific settings like headers, date formats, and `NULL` handling.
- Use advanced options like multi-sheet imports or specifying a timezone.
- Save import configurations as tasks for repeated use.

<!-- PRO versions: [CE, EE, UE, TE] start -->
### Transfer data between database tables

DBeaver provides data migration capabilities, allowing you to both export and import data between database
tables. You can transfer data from one table to another within the same database or between different databases. For
more detailed instructions, see [Data Migration](Data-migration.md).

![](images/dt/dt_migration/data-transfer-export-target.png)
<!-- PRO versions: [CE, EE, UE, TE] end -->
