# SpExecResult Class
Namespace: **SQLProcTester.Models**
<br/><br/>Base class results model used for Query Procedures. 
<br/>Contains execution details and query results
```C#
public class SpExecResult
``` 
## Properties
**Duration (long)**\
   The elapsed execution time in milliseconds.
<br/><br/>
**ReturnValue** **(int?)**\
   If the stored procedure provides an integer return value, it will be written to ReturnValue field
<br/><br/>
**ResultText (string)**\
   When no errors are present, the ResultText value will be set to **"Success"**\
   When errors are present, the ResultText will contain the Error text
<br/><br/>
**DbRows(List\<DbRow\>)**\
* For Query-Type procedures, the DbRows list will contain the returned results of the procedure execution
* For Non-Query procedures, the DbRows list will contain the results of the PostInspectSql statement.
## Methods
### IsEquivalent(SpExecResult)
Comparator method - performs deep compare and generates detailed error messages to the ResultText property and the Debug Log.\
**NOTE:** Comparison for SpExecResult.Duration passes when **actual.Duration** is *Less Than or Equal To*  **expected.Duration** and **expected.Duration** is greater than 0. This allows the expected Duration to function as an upper limit for procedure execution time. To disable this check set expected.Duration to 0 or leave it unassigned.
