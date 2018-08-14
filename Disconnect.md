Disconnect from a remote host.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
ConnectionObjectName | The string that identifies which connection to disconnect | Yes
OnError | The block to be executed if there was an error during the disconnect | No

**Example:**

```
{
    "Disconnect": {
          "ConnectionObjectName": "ConnectSsh"
    }
}
```
