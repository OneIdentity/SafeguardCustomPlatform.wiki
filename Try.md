A try block is used to encapsulate commands. If any command throws within that try block, it will be handled by the corresponding catch. The finally block allows contained commands to execute regardless of any throws in the try block.

**Parameters**

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | -----|-------------|--|
Do     | The Do block encapsulates the commands we want in the Try block.  |Do Block|Do Block| Yes
Catch | Contains the commands that will be executed if anything in the Do block throws.  |Do Block|Do Block| No
Finally | Contains the commands that will be executed regardless of any throws.   |Do Block|Do Block| No


_Variable Exception will exist when you are in your catch block. Its value will be either the value of throw or it will be a sting if initiated from a component._

**Example:**

```
{
  "Try": {
    "Do": [
      {
        "Function": {
          "Name": "TestThrow",
          "ResultVariable": "TestThrowResult"
        }
      }
    ],
    "Catch": [
      {
        "Comment": { "Text": "TestThrow threw!" }
      },
      {
	"Log" : { "Text":  "Exception: %Exception%" }
      }
    ],
    "Finally": [
      {
        "Return": { "Value": false }
      }
    ]
  }
}
```