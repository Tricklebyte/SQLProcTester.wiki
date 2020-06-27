# SpRunner.RunProcNonQuery
* Executes a Non-Query stored procedure
* Optionally executes an additional SQL Statement after the procedure has run to verify db state
* Return model contains procedure execution details and, optionally, the result rows of the test sql statement.
* Includes 'Rollback' option, so stored procedures may be tested without lasting effects to the database.




```c#
public static SpExecResultNonQuery RunProcNonQuery(SpExecInputNonQuery input)
```