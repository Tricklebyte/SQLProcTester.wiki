# DbRow Class
Namespace: **SQLProcTester.Models**
<br/><br/>Represents one row of data from the database. 
<br/>
```C#
public class DbRow
``` 
## Properties
**DbFields** **(List\<KeyValuePair\<string, string\>\>)**\
 Collection of header/value pairs that represent one row of data returned from a database query

## Methods
**IsEquivalent(DbRow)**\
Comparator method\
Verifies that each field key and field value are equal at each index position in the DbFields List.\
Generates detailed error messages to ResultText property and the Debug Log.\
**REQUIREMENT** - the list of DbFields must be in the same order in the actual and expected