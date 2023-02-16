Encrypt the selected string using CryptSharp Md5.

**Parameters**

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ----|---|---
Source| The string to encrypt | Value|String|Yes
ResultVariable| The name of a variable that will contain the encrypted value |String|String|Yes


**Example:**

```
{
  "CryptMd5": {
    "Source": "%NewPassword%",
    "ResultVariable": "HashedPassword"
  }
},
{
  "Send":{
    "ConnectionObjectName" : "ConnectObject",
    "Buffer" : "CustomCommandToChangePassword -p %HashedPassword%"
  }
}
```