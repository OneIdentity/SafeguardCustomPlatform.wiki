Connect to a remote host.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
ConnectionObjectName | The string that identifies the connection | Yes
Type | The type of connection required; e.g. Ssh, Tn3270, Telnet | Yes
NetworkAddress | The network address of the target host | Yes
Port | Port number | No
Login | The login name to use for the connection | Yes
Password | The login password to use for the connection | No
UserKey | The user public key for authentication, if supported by the connection type | No
RequestTerminal | If true, request that a psuedo-terminal is allocated on the connection, if supported by the connection type | No
HostKey | The host key for host | No
AutoAdjustCiphers | Adjust or not the list of Ciphers when connecting to the SSH server | No
Timeout | Optional Timeout, if supported by the connection type | No
EndOfDataSuffix | End of data character | No
EndOfLineSuffix | End of line character | No
WorkstationId | Workstation ID of the platform | No
UseSsl | Use SSL encryption or not | No
SkipServerCertValidation | Skip Server Certification Validation or not | No
CheckHostKey | If true, compare the host key with the one provided by the remote server, if supported| No
SoftwareVersionVariableName | Variable that will be used to report the remote server’s software name and version, if the remote server provides this information | No
TerminalType | Terminal type to use for this connection, if supported by the remote server. This parameter was added in Safeguard 2.11 | No

**Example:**
```
{
    "Connect": {
        "ConnectionObjectName": "Global:ConnectSsh",
        "Type": "Ssh",
        "Port": "%Port%",
        "NetworkAddress": "%Address%",
        "Login": "%UserName%",
        "Password": "%Password::$%",
        "RequestTerminal": "%RequestTerminal%",
        "UserKey": "%LoginKey::$%",
        "CheckHostKey": "%CheckHostKey%",
        "Hostkey": "%HostKey::$%",
        "Timeout": "%Timeout%"
   }
}
```