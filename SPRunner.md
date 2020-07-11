# SpRunner Class
Namespace: **SQLProcTester**
<br/><br/>Contains Properties and Methods used to execute Stored Procedures and return execution results.
<br/> Execution Settings may be set using the Class Properties and can be overridden on a per-test basis by input model values.

```C#
public static class SpRunner
``` 
## Properties
### ConnectionString (String)
The SqlServer database connection string, including database name
### SpName (String)
    The name of the stored procedure to execute
### CommandTimeout (int?)**\
    The wait time (in seconds) before terminating the attempt to execute a command and generating an error
### SqlParams (List\<[SqlParamInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SqlParamInput)\>)**
    List of simplified SQL Parameters to be passed to the stored procedure. (Will be converted to actual SqlCommandParameters during execution)

##  Methods
### Run Procedure - Query
[SpRunner.SpRunProcQuery](https://github.com/Tricklebyte/SQLProcTester/wiki/SpRunner.RunProcQuery)

### Run Procedure - Non-Query
[SpRunner.SpRunProcNonQuery](https://github.com/Tricklebyte/SQLProcTester/wiki/SpRunner.RunProcNonQuery)