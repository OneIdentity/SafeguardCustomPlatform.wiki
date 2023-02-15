Set the base address to use in HTTP requests

**Parameters**

Parameter Name | Description | Type|Expession/variable|Required
------------ | ------------- | ----| ---|--------
Address | The base address to use in future HTTP requests | String | Permitted|Yes

**Example:**

```
{
    "BaseAddress": {
        "Address": "https://example.com/api"
    }
}
```

**Example: use a variable to identify the url:**

```
{
    "SetItem": {
        "Name" : "MyUrl",
        "Value": "https://example.com/api"
    }
},
{
    "BaseAddress": {
        "Address": "%{ MyUrl }%"
    }
}
```
**Compatibility**

This command was introduced in Safeguard 2.8