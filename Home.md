# SQLProcTester
## SQL Server stored procedure testing tools
* Test stored procedures in your existing database without EntityFramework
* Faster to set up and easier to use than Microsoft SQL Server Data Tools
* Supports Query and Non-Query procedures
* Static methods to execute stored procedures and return test results

## Static Testing Class **SpRunner** 
* Executes stored procedures and returns test results 
* Procedure execution settings may be set using class properties, test method input values, or both.
* Commit or Rollback the effects of the stored procedure

### Query-Type Stored Procedures [SpRunner.RunQueryProc]()
Executes a Db Reader and returns procedure results for test verification

### Non-Query Procedures - [SpRunner.RunProcNonQuery]()
ExecuteNonQuery method is run first
Optionally executes secondary SQL statement to test database state after the procedure has run


* SQL test statement is run after the procedure is executed to verify the db state
* Result model contains procedure execution details and test sql result rows
