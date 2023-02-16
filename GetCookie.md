Get the value of a cookie from cookie storage.

**Parameters**

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ----|---|---|
Name | The name of the required cookie | Value|String|Yes
Domain | The domain of the required cookie | Value|String|Yes
Path | The path of the required cookie; defaults to / |Value| String|No
VariableName | The name of the variable to create or update with the cookie's value | String|String|Yes


**Example:**

```
{
    "GetCookie": {
        "Name": "session_cookie",
        "Domain": "example.com",
        "Path": "/api",
        "VariableName": "SessionId"
    }
}
```

**Compatibility**

This command was introduced in Safeguard 2.8