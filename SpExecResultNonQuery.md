# SpExecResultNonQuery Class
Namespace: **SQLProcTester.Models**\
Inherits: [SpExecInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecResult)
<br/><br/>Child class contains the additional result fields required for Non-Query stored procedures.
```C#
public class SpExecResultNonQuery : SpExecResult
``` 
## Properties
### PostInspectResultText (string)
Status of the execution of PostInspectSql SQL text.\
When no errors are present, the value will be set to "Success"\
When errors are present, the value will set to the Error text

## Methods
### IsEquivalent(SpExecResultNonQuery)
Comparator method - calls the base class IsEquivalent(SpExecResult) method, then checks the child properties to deliver a single T/F result
