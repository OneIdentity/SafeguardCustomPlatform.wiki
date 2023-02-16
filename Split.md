Splits the string contents of a variable or a string into substrings based on the delimiter characters supplied.

**Parameters**

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ----|--|--|
DelimiterChars | A character array that indicates the delimiter(s) | Array|Array|No
Source | The string or variable containing a string to be split |Value | String|Yes
ResultVariableName | The name of the variable to receive the results | String| String|Yes
IsSecret| Use this to suppress logging if the variable might contain sensitive data. Defaults to false. |Boolean|Boolean| No
RemoveEmptyEntries|If true, remove any empty entries from the result|Boolean|Boolean|No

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