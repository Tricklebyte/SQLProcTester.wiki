# SqlProcTester.Extensions Class
## Extension Method **List\<DbRow>.IsListEquivalent** (bool)
Compares a list of DbRow objects to this instanced list of DbRow objects.\
Returns true if each Key and Value match at each index position.\
<br/> **Requirement** - DbRows and DbFields must be in the same order in the actual and expected lists
```c#
public static bool IsListEquivalent(this List<DbRow> actualList, List<DbRow> expectedList)
```