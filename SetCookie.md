Add or update a cookie in cookie storage.

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|--|--|
Name | The name of the required cookie | String|Permitted|Yes
Domain | The domain of the required cookie | String|Permitted| Yes
Path | The path of the required cookie; defaults to / | String|Permitted| No
Value | The value to assign the cookie | String|Permitted| Yes
Secure | A boolean flag to indicate whether the cookie should be flagged secure; defaults to false | Boolean|Permitted| No


**Example:**

```
{
    "SetCookie": {
        "Name": "session_cookie",
        "Domain": "example.com",
        "Path": "/api",
        "Value": "43BE3ED9-8C6D-4388-A985-DBD35AE5DF93",
        "Secure": true
    }
}
```

**Secure Flag**

A cookie that is flagged secure will only be transmitted to the remote HTTP server over a secure link, using HTTPS.

**Compatibility**

This command was introduced in Safeguard 2.8