Write a message to the operation debug log.

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|--|---|
Text | The content to be logged | String|Permitted|No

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