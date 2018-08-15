Send data via SSH or TN3270 to a remote machine.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
ConnectionObjectName | The string that identifies which connection to send the data on | Yes
Buffer | The variable that contains the content that is to be sent | No
OnError | The block to be executed if there was an error during the send | No


**Example:**

```
{
  "Send": {
    "ConnectionObjectName": "ConnectSsh",
    "Buffer": "%DelegationPrefix% egrep -q '^(%FuncUserName%):' /etc/shadow; echo \"CHECKSYS=$?\""
  }
}
```