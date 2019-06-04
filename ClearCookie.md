Remove a cookie from the cookie storage to eliminate it from future HTTP requests.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Name | The name of the cookie to remove | Yes
Domain | The domain of the cookie to remove | Yes
Path | The path of the cookie to remove; defaults to / | No


**Example:**

```
{
    "ClearCookie": {
        "Name": "session_cookie",
        "Domain": "example.com",
        "Path": "/api"
    }
}
```

**Compatibility**

This command was introduced in Safeguard 2.8