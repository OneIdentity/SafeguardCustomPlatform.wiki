# Description

Set the base address to use in HTTP requests

# Parameters

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ----| ---|--------
Address | The base address to use in future HTTP requests | Value| String|Yes

# Compatibility

This command was introduced in Safeguard 2.8
# Examples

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
