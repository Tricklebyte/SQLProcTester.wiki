# SpExecInputNonQuery Class
Namespace: **SQLProcTester.Models**\
Inherits: [SpExecInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecInput)
<br/><br/>Child class contains the additional input fields required for Non-Query stored procedures.
```C#
public class SpExecInputNonQuery : SpExecInput
``` 
## Properties
**PostInspectSql** **(string)**\
The Sql Text that will be executed after the stored procedure has successfully completed.\
The results of the query will be assigned to result property **SpExecResultsNonQuery.DbRows**\
These results can be compared to expected results to ensure the procedure affected the database correctly.
<br/><br/>
**Rollback (bool)**\
 When set to true, all effects of the stored procedure will be rolled back, leaving the database in an unaltered state.
<br/><br/>

