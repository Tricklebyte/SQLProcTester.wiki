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
   If the stored procedure provides a return value, it will be written to ReturnValue field
<br/><br/>
**ResultText (string)**\
   When no errors are present, the ResultText value will be **Success**\
   When errors are present, the ResultText will contain the Error text
<br/><br/>
