# ExecuteCommand
An alternate method for connecting to a remote host using SSH. This does not allocate a pseudo-terminal so it can only be used to execute a command that does not prompt for user input. The output from the command is made available in the selected __BufferName__ variable. An exception is thrown if any error output is produced by the command.     
__Disconnect__ should be used to close the connection when it is no longer required.

Note: This method is only supported for SSH connections.  
Send and Receive cannot be used on a connection object opened using __ExecuteCommand__. 
In versions < 6.13, the remote SSH server may impose a limit on the quantity of output returned for a single command.   
 
**Compatibility**

This command was introduced in Safeguard 2.11   

**Parameters**    

Parameter Name	        |Description	                             |Type|Expression/Variable|Required
------------------------|--------------------------------------------|----|-------------------|---|
ConnectionObjectName|The variable name that identifies the connection|String|Permitted|Yes
NetworkAddress|The network address of the target host|String|Permitted|Yes
Port|Optional Port number. If not specified, the default SSH port will be used|Integer|Permitted |No
Login|The login name to use for the connection|String|Permitted|Yes
Password|The login password to use for the connection, if password authentication is required|String|Permitted |No
UserKey|The user's public key to authenticate, if SSH key authentication is required|String|Permitted|No
HostKey|The host key for host|String|Permitted|No
CheckHostKey|If true, compare the host key with the one provided by the remote server|Boolean|Permitted|No
AutoAdjustCiphers|Adjust or not the list of Ciphers when connecting to the SSH server (deprecated in 6.13)|Boolean|Not Permitted|No
Timeout|Optional Timeout. If not specified, the default SSH timeout will be used|Integer|Permitted  |No
SoftwareVersionVariableName|Variable that will be used to report the remote server’s software name and version, if the remote server provides this information|String|Not Permitted|No
ReuseConnection|If true, then the open connection identified by ConnectionObjectname will be reused. If false, then a new connection will be opened reusing the previous connection parameters|Boolean|Permitted|No
Command|The command to run on this connection|String|Permitted|Yes
BufferName|The name of the variable to contain the output from the command|String|Permitted|Yes
CommandContainsSecret|If true, the command contains sensitive information and should not be logged|Boolean|Permitted|No
OutputContainsSecret|If true, the output from the command may contain sensitive information and should not be logged|Boolean|Permitted|No
SuppressExceptions| If true, do not throw an exception if the executing command returns stderr data|Boolean|Permitted|No (default false)  

**Example**     
Run a sequence of 2 commands using the same connection     
```
{
    "Try": {
        "Do": [
            {       
                "ExecuteCommand": {    
                    "ConnectionObjectName": "Global:ConnectSsh",
                    "Port": "%Port%",
                    "NetworkAddress": "%Address%",
                    "Login": "%UserName%",
                    "Password": "%Password::$%",
                    "UserKey": "%LoginKey::$%",
                    "CheckHostKey": "%CheckHostKey%",
                    "Hostkey": "%HostKey::$%",
                    "Timeout": "%Timeout%",
                    "ReuseConnection": false,
               	    "Command": "whoami",
           	    "BufferName": "CmdOutput"
                }
            },
            {
                "Log": {
                    "Text" : "Output from 'whoami' : %CmdOutput%" 
                }
            },
            {
                "ExecuteCommand": {
                    "ConnectionObjectName": "Global:ConnectSsh",
        	    "ReuseConnection": true,
                    "Command": "hostname",
	            "BufferName": "CmdOutput"
                }
            },
            {
                "Log": {
                    "Text" : "Output from 'hostname' : %CmdOutput%" 
                }
            }
            "Catch": [
                { "Throw": { "Value": "ExecuteCommand failed: %Exception%" } }
           ]
      }
 }
```
