# SpExecInputNonQuery Class
Namespace: **SQLProcTester.Models**\
Inherits: [SpExecInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecInput)
<br/><br/>Input model class used to run Non-Query stored procedures. 
<br/>Contains all the information required to run a query-type stored procedure and control execution behavior.
```C#
public class SpExecInputNonQuery
``` 
## Properties
**ConnectionString** **(String)**\
 The SqlServer database connection string, including database name
<br/><br/>
**SpName (String)**\
 The name of the stored procedure to execute
<br/><br/>
**CommandTimeout (int?)**\
  The wait time (in seconds) before terminating the attempt to execute a command and generating an error
<br/><br/>
**SqlParams (List\<[SqlParamInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SqlParamInput)\>)**\
List of simplified SQL Parameters to be passed to the stored procedure. Will be converted to actual Sql parameters during execution

  
