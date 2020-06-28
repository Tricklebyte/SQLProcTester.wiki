# SqlParamInput Class
Namespace: **SQLProcTester.Models**
<br/><br/>Simplified Sql Parameter info 
<br/>Contains all the information required to create SQLCommand.Parameter objects during execution.
```C#
public class SqlParamInput
``` 
## Properties
### Name (String)
 The name of the SqlCommand.Parameter to be created
<br/><br/>
### Type (String)
 The parameter data type
<br/><br/>**Acceptable Values:**
+ BIT
* CHAR
* INT
* DATETIME
* DATETIME2
* NCHAR
* NVARCHAR
* VARCHAR


<p> Test paragraph<p/>
<br/><br/>
### CommandTimeout (int?)**\
  The wait time (in seconds) before terminating the attempt to execute a command and generating an error
<br/><br/>
**SqlParams (List\<SqlParamInput\>)**\
List of simplified SQL Parameters to be passed to the stored procedure. Will be converted to actual Sql parameters during execution

  
