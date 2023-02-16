Create a for loop.

**Parameters**

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ----|---|--|
Before | variable initialization | Value|Expression|No
Condition |If true, continue the loop. If false, end the loop |Value| Boolean|No
End | increment or decrement part | Value|Expression|No
Body | The block to be executes in the loop | Do Block|n/a|Yes
MaxIterations| Limit the maximum iterations of the loop. Added in v7.2  |Value| Integer|No

**Example:**

_(Note: The counting variable, 'counter', must exist prior to the for loop. In this example, 'counter' it is being created by the SetItem)_
```
{
  "SetItem": {
    "Name": "counter",
    "Value": 0
  }
},
{
  "For": {
    "Before": "counter = 0",
    "Condition": "counter < 20",
    "End": "counter = counter + 1",
    "Body": {
      "Do": [
        {
          "SetItem": {
            "Name": "tempVar",
            "Value": 1
          }
        }
      ]
    }
  }
}
```
