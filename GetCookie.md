Get the value of a cookie from cookie storage.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Name | The name of the required cookie | Yes
Domain | The domain of the required cookie | Yes
Path | The path of the required cookie; defaults to / | No
VariableName | The name of the variable to create or update with the cookie's value | Yes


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

This command was introduced in Safeguard 2.7