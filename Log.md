Write a message to the operation debug log.

**Parameters**

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ----|--|---|
Text | The content to be logged|Value | String|No

**Example:**

```
{
  "SetItem": {
    "Name": "boolTest",
    "Value": true
  }
},
{
  "Log": {
    "Text": "The value of boolTest is: %boolTest%"
  }
}
```