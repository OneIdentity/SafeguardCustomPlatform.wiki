Encrypt the selected string using CryptSharp Md5.

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|---|---
Source| The string to encrypt | String|Permitted|Yes
ResultVariable| The name of a variable that will contain the encrypted value |String|Not Permitted|Yes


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