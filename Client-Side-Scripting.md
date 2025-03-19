<!-- META products: [CE, LE, EE, UE, TE] -->


### Overview

You can use special commands in the [SQL Editor](SQL-Editor.md).

> These commands are executed on DBeaver's side, not on the server-side.

### Supported commands

DBeaver supports the following commands:

| Command                         | Database                          | Description                                                                                                                                                                                                                  |
|---------------------------------|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `@ai message` <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/> | All                               | Sends a natural-language message to the AI assistant. The AI processes the message and generates an appropriate SQL query or action based on your input. For more details, see [AI command](AI-command.md).                  |
| `@set var = value`              | All                               | Sets a script variable.<br/> You can use expressions as a value. Variables can be used as SQL queries input parameters. For more information, see [Dynamic parameter bindings](SQL-Execution.md#dynamic-parameters-binding). |
| `@unset var`                    | All                               | Unsets a script variable.                                                                                                                                                                                                    |
| `@echo message`                 | All                               | Prints message to output log. You can use a macro in a message (for example `${var}`).                                                                                                                                       |
| `@include fileName`             | All                               | - Executes a specified file name,<br/> - Can be used in scripts, <br/> - Opens a new SQL console with the specified file and processes SQL queries as in a regular SQL editor.                                               |
| `@export { ... }`               | All                               | Opens the data transfer wizard with predefined settings. For more information, see [Export command](Export-Command.md).                                                                                                      |
| `source fileName`               | [MySQL](Database-driver-MySQL.md) | The same as `@include` but in MySQL CLI syntax.                                                                                                                                                                              |
| `define var = value`            | Exasol                            | The same as `@set` but in Exasol EXAPlus syntax.                                                                                                                                                                             |

> **Tip**: You can use multiline commands by enclosing them in `@@`. For example:
> `@@set var = 'long multiline value' @@`
