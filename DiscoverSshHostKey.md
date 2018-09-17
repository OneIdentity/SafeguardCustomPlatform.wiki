Gets the host key of a remote host.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
HostKeyVariableName | The variable name that will contain the host key | Yes
SoftwareVersionVariableName | The server software name and version reported by the server | No
NetworkAddress | The variable name that will contain the host key | Yes
Port | The optional port number, if supported by the connection type | No
AutoAdjustCiphers | Adjust or not the list of Ciphers when connecting to the SSH server | No
Timeout | Optional Timeout, if supported by the connection type | No

**Example:**

```
{
  "Try": {
    "Do": [
      {
        "DiscoverSshHostKey": {
          "HostKeyVariableName": "HostKey",
          "SoftwareVersionVariableName": "GLOBAL:ServerSoftwareName",
          "Port": "%Port%",
          "NetworkAddress": "%Address%",
          "Timeout": "%Timeout%",
          "DiscoverHostKey": true,
          "Type": "Ssh"
        }
      },
      {
        "WriteResponseObject": { "Value": "%HostKey::$%" }
      }
    ],
    "Catch": [
      {
        "Throw": { "Value": "%Exception%" }
      }
    ]
  }
}
```