Disconnect from a remote host.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
ConnectionObjectName | The string that identifies which connection to disconnect | Yes
OnError | The block to be executed if there was an error during the disconnect | No

**Example:**

_(Note: The counting variable, 'counter', must exist prior to the for loop. In this example, 'counter' it is being created by the SetItem)_
```
{
    "Disconnect": {
          "ConnectionObjectName": "ConnectSsh"
    }
}
```
