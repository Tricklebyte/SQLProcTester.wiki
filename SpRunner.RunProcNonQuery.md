# SpRunner.RunProcNonQuery Method  <br/>*Documentation in Progress*
Executes a non-query stored procedure
<br/>Returns a result model for test verification

```c#
public static SpExecResult RunProcNonQuery(SpExecInputNonQuery input)
```

## Execution Input
[SpExecInputNonQuery](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecInputNonQuery)\
Execution Input Model - 
Base execution Settings are inherited from [SpExecInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecInput) and may be set at the SpRunner Class level or input model.\
Input model settings have precedence and override class level properties when both are present.\
Non-Query specific fields are set only from the input model.\


## Execution Result
[SpExecResultNonQuery](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecResultNonQuery)\
Execution Result Model - Contains execution information and row results when applicable.\
Base execution result Properties are inherited from [SpExecResult](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecResult)

## Example 
The example uses an XUnit Test project created in Visual Studio 2019

### 1.) Setup Demo Database
Example SQL table, data, and stored procedures are provided in SQL Script [SQLProcTester-Sample.sql]
(https://github.com/Tricklebyte/SQLProcTester/blob/master/samples/SQL/SQLProcTester-Sample.sql) in the samples\SQL folder.
<br/> Run this script on an existing SQL Server database to set up the sample stored procedures for the unit tests and examples

### 2.) Set Class Level Input Properties
Static class SqlSpClient has static properties for each field of the base class input model[SpExecInput](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecInput).\
This enables you to set test input properties globally at the class level without including the value in every test input.
When specified in both places, the input file takes precedence.
Here in our example we are going to set the connection string at the Class Level in the Constructor of the test class. Then we won't need to repeat it in the test input model for every test. 
```c#
public SpTests()
        {
            // Same connection string for all tests, overidden from input model
            SpRunner.ConnectionString = "Server=(localdb)\\MSSQLLocalDB;Database=SqlProcTest;Trusted_Connection=True;MultipleActiveResultSets=true";
        }
```

### 3.) Create the Input Model for the test 
**The input model contains the data required to execute the stored procedure (except for the ConnectionString which has already been set in the Constructor of the test class).**
<br/> The example test uses a Json file to create the [SpExecInputNonQuery](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecInputNonQuery) input model. 
<br/> It supplies input values for the stored procedure name, parameters, PostInspectSql, and Rollback setting.
<br/>  The json below will execute a stored procedure named **spDeleteById**
<br/>  The Stored Procedure will be executed with a single parameter of type **int**, with the name **id**, and the value **1** 
<br/>  After the procedure is executed, the PostInspectSql statement will select all rows from the table for test verification
<br/>  The effects of the stored procedure will be rolled back after the PostInspectSql script has run

```json
{
  "SpName": "spDeleteById",
  "SqlParams": [
    {
      "Name": "id",
      "Type": "int",
      "Value": 1
    }
  ],
  "PostInspectSql": "SELECT * FROM dbo.EmployeePositionHistory",
  "Rollback": true
}
```

### 4.) Create the Expected Model for the first test 
**The expected model will be used to verify the result of the SpRunner.DeleteById Method.**

<br/> The example test creates the expected **SpExecResult** model from the following json:
```json
{
  "Duration": 6500000,
  "ReturnValue": 0,
  "ResultText": null,
  "RowsAffected": null,
  "DbRows": [
        ...
            ]
      }
  ]
}

```
for Db row results, see test file [Expected Json](https://github.com/Tricklebyte/SQLProcTester/blob/master/test/TestCases/SpRunner/RunProcNonQuery/Good/Rollback/spDeleteById/expected1.json)


```
### 5.) Execute Test Method
```c#
 SpExecResult actual = SqlSpClient.Execute(input);
```

### 6.) Assert results using the  [IsEquivalent](https://github.com/Tricklebyte/SQLProcTester/wiki/SpExecResult#isequivalentspexecresult) comparator method

```c#
Assert.True(actual.IsEquivalent(expected));
```
### Complete Test Method

```c#
 [InlineData("Query\\spDeleteById", "1")]
 public void ExecuteGood(string testPath, string testCase)
    {
       //ARRANGE =========================================
       // Create the input model
       var input = JsonConvert.DeserializeObject<SpExecInput>(File.ReadAllText($"{testPath}\\input{testCase}.json"));
           
       // Create the expected model
       var expected = JsonConvert.DeserializeObject<SpExecResult>(File.ReadAllText($"{basePath}\\{procedure}\\expected{testCase}.json"));

       //ACT =============================================
       // execute the test method
       SpExecResult actual = SqlSpClient.ExecuteNonQuery(input);

       //ASSERT ===========================================
       // [IsEquivalent]() method performs deep compare and generates detailed error messages to ResultText property and the Debug Log
       
       // 
       Assert.True(actual.IsEquivalent(expected));
   }
```

