# SpExecInputNonQuery Class
Namespace: **SQLProcTester.Models**\
Inherits: [SpExecInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecInput)
<br/><br/>Child class contains the additional input fields required for Non-Query stored procedures.
```C#
public class SpExecInputNonQuery
``` 
## Properties
**PostInspectSql** **(String)**\
 The Sql Text
<br/><br/>
**SpName (String)**\
 The name of the stored procedure to execute
<br/><br/>
**CommandTimeout (int?)**\
  The wait time (in seconds) before terminating the attempt to execute a command and generating an error
<br/><br/>
**SqlParams (List\<[SqlParamInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SqlParamInput)\>)**\
List of simplified SQL Parameters to be passed to the stored procedure. Will be converted to actual Sql parameters during execution

  
