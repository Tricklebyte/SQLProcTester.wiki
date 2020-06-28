# DbRow Class
Namespace: **SQLProcTester.Models**
<br/><br/>Represents one row of data from the database. 
<br/>
```C#
public class DbRow
``` 
## Properties
**DbFields** **(List\<KeyValuePair\<string, string\>\>)**\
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
