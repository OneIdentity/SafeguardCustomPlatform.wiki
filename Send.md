Send data via SSH Telnet or TN3270 during an interactive session with remote machine.

**Parameters**

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ----|--|--|
ConnectionObjectName | The name of the variable created by the Connect command|String | String|Yes
Buffer | The variable that contains the content that is to be sent |Value|String| No
ContainsSecret | If true, suppress logging what was sent. Defaults to false. |Boolean|Boolean| No
EndOfDataSuffix | An optional string to append when sending data (the default for SSH is the \n character. Added in v6.13 |Value|String| No


**Example:**

```
{
  "Send": {
    "ConnectionObjectName": "ConnectSsh",
    "Buffer": "%DelegationPrefix% egrep -q '^(%FuncUserName%):' /etc/shadow; echo \"CHECKSYS=$?\""
  }
}
```