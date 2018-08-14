Create a for loop.

Parameter Name | Description | Required
------------ | ------------- | ----
End | increment or decrement part | No
Body | The block to be executes in the loop | Yes
Condition |The condition is a boolean expression which will return either true or false | No
Before | variable initialization | No

Example:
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
