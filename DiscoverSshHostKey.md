Gets the SSH host key of a remote host.

**Parameters**

Parameter Name | Description | Type|Expession/Variable|Required
------------ | ------------- | ----|------|--------
HostKeyVariableName | The variable name that will contain the host key. To make this key available to Safeguard, the variable should then be saved by calling WriteResponseObject | String|Not Permitted|Yes
SoftwareVersionVariableName | The server software name and version reported by the server, if available | String|Not Permitted| No
NetworkAddress | The ip address or host name of the remote host | String | Permitted| Yes
Port | The optional port number. If not specified, the default SSH port will be used | Integer | Permitted |No
AutoAdjustCiphers | Adjust or not the list of Ciphers when connecting to the SSH server (deprecated in 6.13) | Boolean | Not Permitted|No
Timeout | Optional Timeout for the connection attempt. If not specified, the default SSH timeout will be applied |Integer|Permitted| No

**Example:**

```
{
  "Try": {
    "Do": [
      {
        "DiscoverSshHostKey": {
          "HostKeyVariableName": "MyHostKey",
          "SoftwareVersionVariableName": "GLOBAL:ServerSoftwareName",
          "Port": "%Port%",
          "NetworkAddress": "%Address%",
          "Timeout": "%Timeout%"
        }
      },
      {
         "Log": {
             "Text": "Host %Address% with server version %ServerSoftwareName% reports host key %MyHostKey%" 
         }
      },
      {
        "WriteResponseObject": { "Value": "%MyHostKey::$%" }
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