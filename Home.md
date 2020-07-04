# SQLProcTester
## SQL Server stored procedure testing tools
* Test stored procedures in your existing database without EntityFramework
* Faster to set up and easier to use than Microsoft SQL Server Data Tools
* Supports Query and Non-Query procedures
* Static methods to execute stored procedures and return test results

## Static Testing Class **SpRunner** 
* Executes stored procedures and returns test results 
* Procedure execution settings may be set using class properties, test method input values, or both.
* Rollback and Commit options are supported

### Query-Type Stored Procedures [SpRunner.RunQueryProc]()
   * Result rows for testing are taken directly from the procedure output
* For Non-Query Stored Procedures
   * Result rows for testing are generated from user-supplied sql text.
* Supports Rollback or Commit options when executing Stored Procedures

### Non-Query Procedures - [SpRunner.RunProcNonQuery]()
* Input models supplies necessary information to run the procedure


* SQL test statement is run after the procedure is executed to verify the db state
* Result model contains procedure execution details and test sql result rows
