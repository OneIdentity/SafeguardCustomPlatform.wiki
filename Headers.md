Add headers to an HTTP request object

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
RequestObjectName | The name of the HTTP request object | Yes
AddHeaders | The names and values of the headers to add to the request | Yes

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