Splits the string contents of a variable or a string into substrings based on the delimiter characters supplied.

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|--|--|
DelimiterChars | A character array that indicates the delimiter(s) | Array|Not Permitted|No
Source | The string or variable containing a string to be split | String|Permitted|Yes
ResultVariableName | The name of the variable to receive the results | String| Not Permitted|Yes
IsSecret| Use this to suppress logging if the variable might contain sensitive data. Defaults to false. |Boolean|Not Permitted| No
RemoveEmptyEntries|If true, remove any empty entries from the result|Boolean|Not Permitted|No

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