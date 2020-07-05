# SpRunner.RunProcQuery Method
Executes a query-type stored procedure
<br/>Returns a result model for test verification

```c#
public static SpExecResult RunProcQuery(SpExecInput input)
```

## Execution Input
- All execution Settings may be set at the SpRunner Class level or input model [SQLProcTester.SpExecInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecInput)
- Input model settings have precedence and override class level properties when both are present.

<br/> **ConnectionString (string)** - the connection string to the SQL Server database containing the stored procedure under test
<br/> **CommandTImeout (int)** - the number of seconds to wait before terminating the attempt to execute a command (0=infinite)
<br/> **SPName (string)** - the name of the stored procedure to run.
<br/> **SqlParams (List\<[SqlParamInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SqlParamInput)>)**  - list of simplified SQL parameters. Will be converted to full SQL Parameter objects during Execute. 


## Execution Results
 [SQLProcTester.SpExecResult]()
<br/> Execution Result Model Properties - Contains execution information and row results when applicable
* **Duration : long** - Elapsed time of execution (milliseconds)
* **ReturnValue : int** - Will be the returnValue for query procedures, and the number of rows affected for non-query procedures.
* **ResultText : string** - Execution information written by SpSqlClient including error info.
* **DBRows : List\<[DbRow](https://github.com/Tricklebyte/SQLProcTester/wiki/DbRow)>** - Each DBRow model represents one row of data returned from a procedure that queries data
<Br/> Execution Result Model Comparator Method 
* **IsEquivalent(SpExecResult) : bool** - - Performs deep compare for easy test assertions.  
   * **Requirement** - DbRows and DbFields must be in the same order in the actual and expected models
   * **Note** - IsEquivalent will return false when expected.Duration is *greater than* zero and actual.Duration is *greater than* expected.Duration. Thus, expected.Duration behaves as an upper limit for procedure performance testing. Set expected.Duration to 0 to disable the expected.Duration check.


