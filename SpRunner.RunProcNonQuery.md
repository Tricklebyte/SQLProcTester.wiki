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

### Setup Demo Database
Example SQL table, data, and stored procedures are provided in SQL Script [SQLProcTester-Sample.sql]
(https://github.com/Tricklebyte/SQLProcTester/blob/master/samples/SQL/SQLProcTester-Sample.sql) in the samples\SQL folder.
<br/> Run this script on an existing SQL Server database to set up the sample stored procedures for the unit tests and examples

### Set Common Input Properties
Static class SqlSpClient has static properties for each field of the base class input model.
This enables you to set test input properties globally at the class level without including the value in every test input.
When specified in both places, the input file takes precedence.

#### Connection String
Here in our example we are going to set the connection string at the Class Level in the Constructor of the test class. Then we won't need to repeat it in the test input model for every test. 
```c#
public SpTests()
        {
            // Same connection string for all tests, overidden from input model
            SpRunner.ConnectionString = "Server=(localdb)\\MSSQLLocalDB;Database=SqlProcTest;Trusted_Connection=True;MultipleActiveResultSets=true";
        }
```

### Create the Input Model for the first test 
**The input model contains the data required to execute the stored procedure (except for the ConnectionString which has already been set in the Constructor of the test class).**
<br/> The example test uses a Json file to create the **SpExecInputNonQuery** input model. 
<br/> It supplies input values for the stored procedure name, parameters, PostInspectSql, and Rollback setting.
<br/>  The json below will execute a stored procedure named **spDeleteById**
<br/>  The Stored Procedure will be executed with a single parameter of type **int**, with the name **id**, and the value **1** 
<br/>  The PostInspectSql statement will select all rows from the table for test verification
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

### Create the Expected Model for the first test 
**The expected model will be used to verify the result of the SpRunner.RunProcQuery Method.**
<br/> The example test creates the expected **SpExecResult** model from the following json:
```json
<br/> {
  "Duration": 6500000,
  "ReturnValue": 0,
  "ResultText": null,
  "RowsAffected": null,
  "DbRows": [
    {
      "DbFields": [
        {
          "Key": "Id",
          "Value": "1"
        },
        {
          "Key": "LastName",
          "Value": "Barker"
        },
        {
          "Key": "FirstName",
          "Value": "Bob"
        },
        {
          "Key": "DateOfBirth",
          "Value": "1/2/1968 12:00:00 AM"
        },
        {
          "Key": "IsContractor",
          "Value": "True"
        },
        {
          "Key": "Position",
          "Value": "Space Travel Agent"
        },
        {
          "Key": "StartDate",
          "Value": "7/25/2018 12:00:00 AM"
        },
        {
          "Key": "EndDate",
          "Value": "3/5/2019 12:00:00 AM"
        }
      ]
    }
  ]
}
```
### Complete Test Method

```c#
 [InlineData("Query\\spGetById", "1")]
 public void ExecuteGood(string testPath, string testCase)
    {
       //ARRANGE =========================================
       // Create the input model
       var input = JsonConvert.DeserializeObject<SpExecInput>(File.ReadAllText($"{testPath}\\input{testCase}.json"));
           
       // Create the expected model
       var expected = JsonConvert.DeserializeObject<SpExecResult>(File.ReadAllText($"{basePath}\\{procedure}\\expected{testCase}.json"));

       //ACT =============================================
       // execute the test method
       SpExecResult actual = SqlSpClient.Execute(input);

       //ASSERT ===========================================
       // SpExecOutput.IsEquivalent method performs deep compare and generates detailed error messages to ResultText property and the Debug Log
       // NOTE!!!  
       // Comparison for SpExecResult.Duration passes when expected Duration is greater than 0 and actual.Duration IS LESS THAN OR EQUAL TO expected.Duration
       // To disable this check set expected.Duration to 0
       // 
       Assert.True(actual.IsEquivalent(expected));
   }
```

