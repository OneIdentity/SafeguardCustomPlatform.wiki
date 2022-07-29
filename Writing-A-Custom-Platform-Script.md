<h3><i>... for SSH that Safeguard understands</i></h3>

-----------

There is a sample [Generic Linux](https://github.com/OneIdentity/SafeguardCustomPlatform/blob/master/SampleScripts/SSH/GenericLinux.json) script which will be useful in providing an example for context as you read this document.

Scripts will be written with the intent to work with Safeguard. To accomplish this, we need to understand a little about how Safeguard and the custom platform engine interact. Safeguard communicates with custom platform engine via a predefined set of operations and parameters. 
A script does not need to support all of the operations. Typically, the script would support at least `CheckSystem`, `CheckPassword`, `ChangePassword` and `DiscoverSshHostKey`. The operations that a script can support include:

* `CheckSystem` – Verify that the service account has access to the remote host.
* `CheckPassword` – Verify that the given account user and password are valid on the remote host.
* `ChangePassword` – Change the password for the given user on the remote host.
* `DiscoverSshHostKey` – Get the SSH host key of the remote host.
* `DiscoverAccounts` – Get a list of accounts with associated information for a given asset.
* `DisableAccount` – Enable the specified account on an asset.
* `EnableAccount` – Disable the specified account on an asset.
* `ChangeSshKey` – Configure or remove an authorized key for a given account on an asset.
* `CheckSshKey` – Check if a given SSH key is configured in a user account's authorized key file on an asset.
* `DiscoverAuthorizedKeys` – Report all the authorized keys configured for a specified account on an asset.    

Within the script, each operation defines what information it expects by defining an array of parameters. The parameter definition includes:

* `Name` – A string that indicates the name of the parameter.
* `Type` – The data type of the parameter.
   * `Boolean`
   * `Integer`
   * `Float`
   * `String`
   * `Array`
   * `Object`
   * `Secret`
   * `Email`
* `Required` – Whether this parameter is required (optional, default true.)
* `DefaultValue` – if this parameter is not supplied use the indicated value. (Only usable for parameters that are not required)

Safeguard invokes these operations with the needed data passed in as parameters. There are currently **36 reserved parameter names** to facilitate communication between Safeguard and the custom platform engine. Those applicable to SSH scripts are listed in the table below. These reserved parameters have fixed data types. The data types for these reserved parameters are validated as part script validation during upload. The intent of these fixed parameter names and types is to allow scripts to communicate what data they need in a way that Safeguard can understand. Each of these have a specific meaning to Safeguard. For example. If a script uses the parameter named `FuncUserName` as a parameter to an operation, it is saying, give me the user name for the service account on the remote host.
The following is a table containing the reserved parameter names applicable to SSH scripting:

**Name** | **Type** | **Notes**
------------ | ------------- | ---------------
`AccountPassword` | `Secret` | The password of the account being manipulated.
`AccountUserName` | `String` | The account user for the account being manipulated.
`Address` | `String` | The address of the remote host.
`AssetName` | `String` | The name of the asset, or remote host, which holds the account(s). This is largely used in messages to report status or errors.
`CheckHostKey` | `Boolean` | Whether to validate the SSH host key.
`DelegationPrefix` | `String` | The delegation prefix to use for privilege elevation, for example, `sudo`.
`DiscoveryQuery` | `Object` | The filters for the `DiscoverAccounts` operation that limit which accounts are returned.
`EnablePassword` | `Secret` | The password for the 'enable' privileged user, used on Cisco platforms to elevate privilege. Note: the PrivilegedUser parameter must also be configured, with the default value 'enable'.
`FuncPassword` | `Secret` | The password for the service account.
`FuncUserName` | `String` | The user name for the service account.
`FuncUserDomain` | `String` | The domain of the service account. Including this parameter signals to Safeguard to display the Directory Account authentication type in the Asset connection dialog. 
`HostKey` | `String` | Expected public SSH key of the remote host used. 
`NewPassword` | `Secret` | The new password to be given to the account specified in `AccountUserName` for the `ChangePassword` operation.  
`NewSshKey` | `String` | The public key to be configured in the selected account's authorized key file for the `ChangeSshKey` operation.  
`NewSshPrivateKey` | `Secret` | The private key, optionally used to test the authorized key configured by the `ChangeSshKey` operation.  
`OldSshKey` | `String` | The SSH key to be removed by the `ChangeSshKey` operation, or verified by the `CheckSshKey` operation, for the user specified in `AccountUserName`.  
`Port` | `Integer` | The port of the remote host.
`PrivilegedUser` | `String` | The name of the privileged 'account', which is used to elevate privileges, but cannot be used to login directly, e.g. 'enable' on cisco platforms, 'expert' on Checkpoint platforms.
`Timeout` | `Integer` | The timeout value used when establishing a connection to the remote host.
`UserKey` | `Secret` | Can be used in place of a `FuncPassword`. SSH private key of the user account.

The script will need to communicate status and results. For example, let’s take the `DiscoverAccounts operation`.  This could take a while, the script may want to report back progress. This is accomplished by using the status command (see example script). The script will need to supply data on the accounts that it has discovered. This can be done with the `WriteDiscoveredAccount` command. `WriteDiscoveredAccount`, `WriteResponseObject`, `WriteDiscoveredService` and `WriteDiscoveredSshKey` are commands that store data that can then be retrieved by the calling entity. Lastly, the script will need to indicate whether it succeeded of failed in its execution of the designated operation. The script does this with the return value supplied by the operation. A return of true indicates that the operation succeeded. Anything else is deemed a failure. A script may also `Throw` an exception to stop execution immediately, and report an error for the operation.



