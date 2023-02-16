Add or update the value of a variable using the value of an input in a form object.

**Parameters**

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ----|----|----|
FormObjectName | The name of form object that contains the required input |String|String| Yes
InputName| The name of the required input |String|String| Yes
VariableName | The name of the variable to create or update |String|String| Yes
ContainsSecret | A boolean flag to indicate that the value may be a secret and should not be logged; defaults to false |Boolean|Boolean| No


**Example:**

```
{
    "GetFormValue": {
        "FormObjectName": "ExtractedUserForm",
        "InputName": "user_email",
        "Variable": "UserEmail",
        "ContainsSecret": true
    }
}
```

**Compatibility**

This command was introduced in Safeguard 2.8