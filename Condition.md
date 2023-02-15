Runs logic based on evaluation of an expression.

**Parameters**

Parameter Name | Description | Type| Required
------------ | ------------- | ----|--------
If | The condition to evaluate. This is always resolved as an expression, so it doesnt need the %{}% markers. The expression is any valid C# expression that resolves to a Boolean. Quotes must be escaped with a backslash. | Boolean Expression|Yes
Then | The block to execute if true | Block|Yes
Else | The block to execute if false |Block| No

**Example:**

```
{
  "Condition": {
    "If": "Regex.IsMatch(LoginCheckBuffer, @\"(Password change required)|(Password expired)\")",
    "Then": {
      "Do": [
        {
          "Return": { "Value": true }
        }
      ]
    },
    "Else": {
      "Do": [
        {
          "Return": { "Value": false }
        }
      ]
    }
  }
}
```
