Add headers to an HTTP request object

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|---|---|
RequestObjectName | The name of the HTTP request object | String|Not Permitted|Yes
AddHeaders | The names and values of the headers to add to the request | object|n/a|Yes

**Example:**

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

**Compatibility**

This command was introduced in Safeguard 2.8