<!-- META products: [CE, LE, EE, UE] -->


This feature is supported for the following data sources:

**The Execution plan for databases marked with a star is supported only in Lite, Enterprise and Ultimate editions**

* MySQL
* PostgreSQL
* Microsoft SQL Server <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
* Oracle
* DB2 LUW
* SAP HANA
* Google Cloud SQL for PostgreSQL <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
* Google Cloud SQL for SQL Server <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
* Google Cloud SQL for MySQL <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
* Couchbase <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
* Firebird
* Exasol
* HSQLDB
* Vertica <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
* ClickHouse <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
* AlloyDB <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
* Netezza <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
* OceanBase
* Ocient

### Simple plan view

If a database driver supports the visualization of the execution plan, you can see the execution plan of the current query (under cursor) by pressing <kbd>Ctrl+Shift+E</kbd> or clicking **Explain execution plan** on the context menu or in the SQL Editor toolbar: ![](images/ug/Exec-plan.png) (Note: toolbar is customizable. See [Toolbar Customization](Toolbar-Customization.md#sql-editor-toolbar-customization))
The execution plan command generates a tree of query execution as one of the result tabs and is convenient in estimating if the query/script is quick/optimal enough:

![](images/ug/Execution_plan.png)

You can click the rows of the execution plan to see their details (statistics) in the panels below and to the right of the plan.
To reevaluate the plan, click the **Reevaluate** button (![](images/ug/Refresh-projects-icon.png)).
To see the source script on which the plan is based, click the **View Source** button (![](images/ug/View-Source-button.png)).

### Advanced plan view

In DBeaver [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), and [Ultimate](Ultimate-Edition.md) editions you can use an advanced (graph) visualization of the execution plan.
This visualization shows the most expensive (cost-based) plan nodes. You can hide all irrelevant nodes (see node details), use horizontal or vertical plan layouts, export it to an image or save it as JSON to send to a colleague.

![](images/ug/Exec-plan-graph.png)
