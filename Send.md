Send data via SSH or TN3270 to a remote machine.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
ConnectionObjectName | The string that identifies which connection to send the data on | Yes
Buffer | The variable that contains the content that is to be sent | No
ContainsSecret | If true, suppress logging what was sent. Defaults to false. | No


**Example:**

```
{
  "Send": {
    "ConnectionObjectName": "ConnectSsh",
    "Buffer": "%DelegationPrefix% egrep -q '^(%FuncUserName%):' /etc/shadow; echo \"CHECKSYS=$?\""
  }
}
```