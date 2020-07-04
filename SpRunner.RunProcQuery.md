# SpRunner.RunProcQuery Method
Executes a query-type stored procedure
<br/>Returns a result model for test verification

```c#
public static SpExecResult RunProcQuery(SpExecInput input)
```

### Input Model
 **SQLProcTester.SpExecInput**
<br/> Execute input model - contains all required information to run the stored procedure

* **ConnectionString (string)** - the connection string to the SQL Server database containing the stored procedure under test
* **CommandTImeout (int)** - the number of seconds to wait before terminating the attempt to execute a command (0=infinite)
* **SPName (string)** - the name of the stored procedure to run.
* **SqlParams (List\<SqlParamInput>)**  - list of simplified SQL parameters. Will be converted to full SQL Parameter objects during Execute. 
* **NonQuery** *bool*    
   * When true, no row results will be returned from the database and the number of records affected will be written to SpExecResult.ReturnValue.
   * When false, row results will be written to SpExecResult.DbRows and the ReturnValue of the stored procedure will be written to SpExecResult.ReturnValue.
