Encrypt the selected string using CryptSharp Md5.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Source| The string to encrypt | Yes
ResultVariable| The variable name that will contain the encrypted value | Yes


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