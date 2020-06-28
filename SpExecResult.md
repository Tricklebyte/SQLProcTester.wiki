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
