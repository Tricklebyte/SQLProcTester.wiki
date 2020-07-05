# SpRunner.RunProcQuery Method
Executes a query-type stored procedure
<br/>Returns a result model for test verification

```c#
public static SpExecResult RunProcQuery(SpExecInput input)
```

### Execution Settings
- All execution Settings may be set at the SpRunner Class level or input model [SQLProcTester.SpExecInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecInput)
- Input model settings have precedence and override class level properties when both are present.

<br/> **ConnectionString (string)** - the connection string to the SQL Server database containing the stored procedure under test
<br/> **CommandTImeout (int)** - the number of seconds to wait before terminating the attempt to execute a command (0=infinite)
<br/> **SPName (string)** - the name of the stored procedure to run.
<br/> **SqlParams (List\<[SqlParamInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SqlParamInput)>)**  - list of simplified SQL parameters. Will be converted to full SQL Parameter objects during Execute. 

