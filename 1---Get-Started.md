![Flepper Logo](https://s26.postimg.org/u1hn213qh/frog_128.png)

# Using Flepper Query Builder

A quick introduction of the minimal setup you need to get a hello world up &
running.

Package Manager
```shell
Install-Package Flepper
```
.NET CLI
```shell
dotnet add package Flepper
```
After executing one of the commands above you will have the Flepper installed and ready to be used.

## Creating Queries

Use _FlepperQueryBuilder_ class in order to create all CRUD statements.

### Select Statement
To create a simple select statement: 

```csharp
Select().From("tableName");
```
The output query is: `SELECT * FROM [tableName]`

With Where:       

```csharp
Select()
.From("tableName")
.Where("column1")
.EqualTo("param")
.And("column2")
.NotEqualTo("param2");
```
The output query is: `SELECT * FROM [tableName] WHERE [column1] = 'param' AND [column2] <> 'param2'`

### Update Statement

```csharp
Update("dbo", "table")
.Set("column", "value")
.Where("column").EqualTo("value");
```
The output query is: `UPDATE [dbo].[table] SET [column] = 'value' WHERE [column] = 'value'`

### Delete Statement

```csharp
 Delete().From("Table");
```
The output query is: `DELETE FROM [Table]`

### Insert Statement

```csharp
Insert("table", "column1", "column2")
.Values("value1", 2)
```

The output query: `INSERT INTO [table] ([column1],[column2] ) VALUES ('value1',2)"`

After create your query use `FlepperQueryBuilder.Build()` in order to generate the query.