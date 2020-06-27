# SpRunner.RunProcNonQuery
* Executes a Non-Query stored procedure
* Return model contains procedure execution details and, optionally, the result rows of the test sql statement.
* Includes 'Rollback' option, so stored procedures may be tested without lasting effects to the database.
* Optionally executes an SQL Statement after the procedure has run to test the resultant db state




```c#
public static SpExecResultNonQuery RunProcNonQuery(SpExecInputNonQuery input)
```