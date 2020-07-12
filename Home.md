# SQLProcTester
## SQL Server stored procedure testing tools
* Test stored procedures in your existing database without EntityFramework
* Faster to set up and easier to use than Microsoft SQL Server Data Tools
* Supports Query and Non-Query procedures
* Static methods to execute stored procedures and return test results

## Static Testing Class **[SpRunner](https://github.com/Tricklebyte/SQLProcTester/wiki/SpRunner)** 
* Executes stored procedures and returns test results 
* Procedure execution settings may be set using class properties, test method input values, or both.
* Commit or Rollback the effects of the stored procedure

### Query-Type Stored Procedures [SpRunner.RunProcQuery](https://github.com/Tricklebyte/SQLProcTester/wiki/SpRunner.RunProcQuery)
* Executes a Db Reader and returns procedure results for test verification

### Non-Query Stored Procedures - [SpRunner.RunProcNonQuery](https://github.com/Tricklebyte/SQLProcTester/wiki/SpRunner.RunProcNonQuery)
* ExecuteNonQuery method is first used to execute the procedure under test
* Optionally executes secondary SQL test query after the procedure has run to return results for test verification

