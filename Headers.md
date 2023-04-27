# Description
Add headers to an HTTP request object

# Parameters

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ----|---|---|
RequestObjectName | The name of the HTTP request object | String|String|Yes
AddHeaders | The names and values of the headers to add to the request |Value| object|Yes

# Compatibility

This command was introduced in Safeguard 2.8

# Examples:

```
{
    "Headers": {
        "RequestObjectName": "ApiQuery",
        "AddHeaders": {
           "ApiKey": "%ApiKey%",
           "ClientName": "Safeguard"
        }
    }
}
```

