Extract form input elements from an HTML page response

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
ResponseObjectName | The name of the HTTP Response object that contains the HTML page content | Yes
FormObjectName | The name of the variable to add or update with the collection of form inputs | Yes
XPath | Optional XPath of the form in the HTML page. Defaults to discovering all forms in the page | No
ConstainsSecret | Avoid logging any input values; defaults to false | No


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