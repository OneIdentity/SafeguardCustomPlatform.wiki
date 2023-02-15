Connect to a remote host.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
ConnectionObjectName | The string that identifies the connection. This should be defined as a global variable so that it can be used throughout the script  | Yes
Type | The type of connection required: Valid options are: Ssh, Tn3270, Telnet | Yes
NetworkAddress | The network address of the target host | Yes
Port | Port number. If not specified, the default port for the connection type will be used | No
Login | The login name to use for the connection | Yes
Password | The login password to use for the connection, if password authentication is required | No
UserKey | SSH Connections only. The user's SSH public key, if SSH key authentication is required instead of password authentication | No
RequestTerminal | SSH connections only. If true, request that a psuedo-terminal is allocated on the connection | No
HostKey | SSH connections only. The SSH host key for the remote host | No
AutoAdjustCiphers | SSH connections only. Adjust or not the list of Ciphers when connecting to the SSH server (deprecated in 6.13)| No
Timeout | Timeout for the connection. If not specified, then the default value for the connection type will be applied | No
EndOfDataSuffix | End of data character | No
EndOfLineSuffix | End of line character | No
WorkstationId | Tn3270 connections only. Specify the Workstation ID of the platform | No
UseSsl | Tn3270 connections only. If true, use SSL encryption | No
SkipServerCertValidation | Tn3270 connections only. If true, do not validate the SSL certificate | No
CheckHostKey | SSH connections only. If true, compare the host key with the one provided by the remote server | No
SoftwareVersionVariableName | Variable that will be used to report the remote server’s software name and version, if the remote server provides this information | No
TerminalType | SSH connections only. Terminal type to use for this connection. This parameter was added in Safeguard 2.11 | No

**Example:**
```
{
    "Connect": {
        "ConnectionObjectName": "Global:ConnectSsh",
        "Type": "Ssh",
        "Port": "%Port%",
        "NetworkAddress": "%Address%",
        "Login": "%FuncUserName%",
        "Password": "%FuncPassword::$%",
        "UserKey": "%LoginKey::$%",
        "CheckHostKey": "%CheckHostKey%",
        "Hostkey": "%HostKey::$%",
        "Timeout": "%Timeout%"
   }
}
```