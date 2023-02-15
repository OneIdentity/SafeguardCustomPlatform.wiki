Create a for loop.

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|---|--|
End | increment or decrement part | Expression|Expression|No
Body | The block to be executes in the loop | Do Block|n/a|Yes
Condition |The condition is a boolean expression which will return either true or false | Boolean|Expression|No
Before | variable initialization | Expression|Expression|No
MaxIterations| Limit the maximum iterations of the loop. Added in v7.2  | Integer|Permitted|No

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
