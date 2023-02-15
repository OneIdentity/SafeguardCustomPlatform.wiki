Send data via SSH or TN3270 to a remote machine.

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|--|--|
ConnectionObjectName | The string that identifies which connection to send the data on | String|Not Permitted|Yes
Buffer | The variable that contains the content that is to be sent |String|Permitted| No
ContainsSecret | If true, suppress logging what was sent. Defaults to false. |Boolean|Not Permitted| No
EndOfDataSuffix | An optional string to append when sending data (the default for SSH is the \n character. Added in v6.13|String|Permitted| No


**Example:**

```
{
  "Send": {
    "ConnectionObjectName": "ConnectSsh",
    "Buffer": "%DelegationPrefix% egrep -q '^(%FuncUserName%):' /etc/shadow; echo \"CHECKSYS=$?\""
  }
}
```