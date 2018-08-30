Runs logic based on evaluation of an expression.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
If | The condition to evaluate. The condition is any valid C# expression that resolves to a Boolean. Quotes must be escaped with a backslash. | Yes
Then | The block to execute if true | Yes
Else | The block to execute if false | No
LogExpressionResult | Whether to log, default true. The log file gives details on the evaluation of the if condition. Use this to suppress if it might contain sensative data. | No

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
