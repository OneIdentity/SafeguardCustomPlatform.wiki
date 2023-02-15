Splits the string contents of a variable or a string into substrings based on the delimiter characters supplied.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
DelimiterChars | A character array that indicates the delimiter(s) | No
Source | The string or variable containing a string to be split | Yes
ResultVariableName | The name of the variable to receive the results | Yes
IsSecret| Use this to suppress logging if the variable might contain sensative data. Defaults to false. | No
RemoveEmptyEntries|If true, remove any empty entries from the result:No

**Example:**

```
{
  "Split": {
    "DelimiterChars": [ "." ],
    "Source": "%Address%",
    "ResultVariableName": "SplitAddress",
    "RemoveEmptyEntries": true
  }
},
{
  "SetItem": {
    "Name": "AddressByteThree",
    "Value": "%{SplitAddress[3]}%"
  }
}
```