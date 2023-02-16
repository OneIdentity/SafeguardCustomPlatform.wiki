Disconnect an SSH, Telnet or Tn3270 connection from a remote host.

**Parameters**

Parameter Name | Description | Resolved Type|Required
------------ | ------------- | ----|---------
ConnectionObjectName | The string that identifies which connection to disconnect | String|String|Yes

**Example:**

```
{
    "Disconnect": {
          "ConnectionObjectName": "ConnectSsh"
    }
}
```
