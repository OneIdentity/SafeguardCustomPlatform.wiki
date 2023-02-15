Extract form input elements from an HTML page response

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|----|----
ResponseObjectName | The name of the HTTP Response object that contains the HTML page content | String|Not Permitted|Yes
FormObjectName | The name of the variable to add or update with the collection of form inputs | String|Not Permitted| Yes
XPath | Optional XPath of the form in the HTML page. Defaults to discovering all forms in the page| String|Not Permitted | No
ContainsSecret | Avoid logging any input values; defaults to false| Boolean|Not Permitted | No


**Example:**

```
{
    "ExtractFormData": {
        "ResponseObjectName": "LoginFormResponse",
        "FormObjectName": "LoginForm"
    }
}
```

**Compatibility**

This command was introduced in Safeguard 2.8