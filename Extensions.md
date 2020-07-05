# SqlProcTester.Extensions Class
## Extension Method **List\<DbRow>.IsListEquivalent** (bool)
Compares an expected list of DbRow objects to the current list of DbRow objects.\
Returns true if each Key and Value match at each index position.\
```c#
public static bool IsListEquivalent(this List<DbRow> actualList, List<DbRow> expectedList)
```
<br/><br/> **Requirement** - DbRows and DbFields must be in the same order in the actual and expected lists