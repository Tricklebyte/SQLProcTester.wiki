# SpRunner.RunProcNonQuery Method
* Executes a Non-Query stored procedure
* Optionally executes an SQL Statement after the procedure to test the resultant db state
* Return model contains procedure execution details and, optionally, the result rows of the test sql statement.
* Includes 'Rollback' option, so stored procedures may be tested without lasting effects to the database.
```c#
public static SpExecResultNonQuery RunProcNonQuery(SpExecInputNonQuery input)
```

## Input Model **SpExecInputNonQuery**


## Return Model SpExecResultNonQuery


