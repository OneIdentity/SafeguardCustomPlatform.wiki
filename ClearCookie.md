Remove a cookie from the cookie storage to eliminate it from future HTTP requests.

**Parameters**

Parameter Name | Description | Type |Required
------------ | ------------- | ---- | -------
Name | The name of the cookie to remove | String | Yes
Domain | The domain of the cookie to remove | String | Yes
Path | The path of the cookie to remove; defaults to / |String | No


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