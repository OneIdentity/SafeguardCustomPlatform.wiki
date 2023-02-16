Publish a progress status message via the framework.

**Parameters**

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ----|--|--|
Type | The high level status type (See list below) | string| Enum (StatusType)|Yes
Percent |  approximate indication of progress as a percentage | Integer|Integer| Yes
Message | The message to publish |object| Message object|n/a| Yes


**Message Object**

Parameter Name | Description | Type|Resolved Type|Required
------------  | ------------- | ----|--|--|
Name |The symbolic name that represents a status message int the status string resource (See table below) | String|Enum (MessageId)|Yes
Parameters | Parameters used to format the message identified by Name. see the message list for expected parameters| Array|Array|No



**Example:**

```
{
  "Status": {
    "Type": "Checking",
    "Percent": 10,
    "Message": {
      "Name": "AssetTestingConnectionWithAddress",
      "Parameters": [ "Asset Name", "Asset Address" ]
    }
  }
}
```

**Status Types**
* Success
* Failure
* Connecting
* Checking
* Changing
* PasswordMismatch
* HostKeyMismatch
* ServiceChangePasswordSuccess
* ServiceChangePasswordFailure
* ServiceRestartSuccess
* ServiceRestartFailure
* TaskChangePasswordSuccess
* TaskChangePasswordFailure
* AuthorizedKeyMismatch
* Discovering


**Defined Messages**

Name | Value | Comment
-------- | ---------- | ------------- 
AccessRestricted | Password cannot be changed because access to account {0} is currently restricted. | {0} = Name of account
AccountHasLoginApprovalsEnabled | Unable to continue with task as Login Approvals is enabled for account {0}. | {0} = Asset name
AccountLocked | Password cannot be changed because account {0} is currently locked. | {0} = Name of account
AccountLoginFailed | Unable to log in to the asset using account {0}. | {0} = Account Name
AccountLoginFailedWithReason|Unable to log in to the asset using account {0} with error {1}.|{0} = Account Name, {1} = Server failure message
AccountModeDisableFailed | Failed suspending account {0}. | {0} = Name of account
AccountModeDisableFailedWithReason|Failed suspending account {0}: {1}|{0} = Name of account, {1} = Reason
AccountModeEnableFailed | Failed restoring account {0}. | {0} = Name of account
AccountModeEnableFailedWithReason|Failed restoring account {0}: {1}|{0} = Name of account, {1} = Reason
AccountModeSetToDisabled | Suspended account {0}. | {0} = Name of account
AccountModeSetToEnabled | Restored account {0}. | {0} = Name of account
AccountNotFound | Account {0} not found, or is suspended. | {0} = Account Name
AccountNotFoundOnly | Account {0} not found. | {0} = Name of account
AccountPasswordIsExpired | Password for account {0} is expired. | {0} = Account Name
AccountVerificationRequested | Password for account {0} cannot be changed because additional account verification was requested: {1}. | {0} = Name of account, {1} = VerificationType
ADAccountRequired|Asset {0} is a Domain controller. A domain account is required to manage this asset.|{0} = Asset name
AdminAccessRequired|The service account must be a member of the local 'ERS Admin' or 'Super Admin' group on this asset.|
AdminUserWarning|The service account should be a internal ISE user or an AD user that is a member of the local 'ERS Admin' group on the asset, otherwise the service account password cannot be rotated.|
AssetConnected | Connected to asset {0}. | {0} = Asset name
AssetConnectedWithAddress | Connected to asset {0} ({1}). | {0} = Asset name, {1} = Address
AssetConnectFailed | Connecting to asset {0} failed. | {0} = Asset name
AssetConnectFailedWithAddress | Connecting to asset {0} ({1}) failed. | {0} = Asset name, {1} = Address
AssetConnectFailedWithReason | Connecting to asset {0} failed with error: {1}. | {0} = Asset name, {1} = error message
AssetConnectFailedWithReasonAndAddress | Connecting to asset {0} ({1}) failed with error: {2}. | {0} = Asset name, {1} = Address, {2} = error message
AssetConnecting | Connecting with asset {0}. | {0} = Asset name
AssetConnectingDirectoryService | Connecting with directory {0} on domain controller {1}. | {0} = Directory name, {1} = DC Address
AssetConnectingWithAddress | Connecting with asset {0} ({1}). | {0} = Asset name, {1} = Address
AssetConnectionTestFailed | System connection test failed. | 
AssetConnectionTestSucceeded | System connection test succeeded. | 
AssetIsAdNotServer | Server {0} is a Domain controller. Domain controllers are not supported as server assets. | {0} = Asset hostname or address (not asset name)
AssetLookingForDirectoryService | Looking for directory service. | 
AssetLookingUpName | Looking up asset name. | 
AssetNameLookupFailed | Asset name lookup from address {0} failed. | {0} = Asset address
AssetReturnedCountServices | Asset returned {0} services. | {0} = Asset name or address
AssetTestingConnection | Testing connection to asset {0}. | {0} = Asset name
AssetTestingConnectionWithAddress | Testing connection to asset {0} using address {1}. | {0} = Asset name, {1} = Address
AuthFileNone|The authorized keys file option is disabled for account {0} on asset {1}.|{0} = Name of account, {1} = Name of asset
AuthKeyCommand| SSH Server on asset {0} is configured to run the authorized key command {1} as account {2}.|{0} = Name of asset, {1} = command name, {2} = Name of account
AuthKeyCommandFailed|The AuthorizedKeysCommand {0} failed on asset {1}. |{0} = Command, {1} = Name of asset
AuthKeyFileInvalidOwner|Warning: The authorized keys file (or an element in the path) has invalid ownership: {0}. |{0} = filename
AuthKeyFileInvalidPerm|Warning: The authorized keys file (or an element in the path) has invalid permission: {0}.|{0} = filename
AuthorizedKeyNotFound|Authorized key not found for account {0} on asset {1}|{0} = Name of the accout, {1} = Name of the Asset
CannotAccessHomeDir|The home directory for user {0} does not exist, or the service account does not have permission to access it. |{0} = Account Name
CannotFindUserHomeDirectory | Could not find home directory for user {0}. | {0} = Account name
CantConnectTacacs| Cannot connect to Tacacs to verify the account password. Please check that TACACs is correctly configured on this asset.|
ChangeFailedOpenTransaction|Unable to change account {0} due to open transaction.|{0} = Account name
ChangeSshKeyFail|Unable to change SSH key for account {0} on asset {1} due to an error.|{0} = Name of account, {1} = Name of asset
ChangingPassword | Changing password for account {0}. | {0} = Account name
ChangingSshKey|Changing SSH key for account {0} on asset {1}.|{0} = Account name, {1} = Asset name
CheckHostKey|Checking host key on asset {0}.|{0} = Name of asset
CheckHostKeyFail|Unable to check SSH host key on asset {0} due to an error.|{0} = Name of asset
CheckingSshServerConfig | Checking SSH configuration from file: {0}. | {0} = SSH Server Configuration File Path
CommitFailed | Failed to commit the changes to the authorized key store. | 
ConfigureSshType | Configuring Key for {0} SSH Server. | {0} = SSH Server Type
ConfiguringKeyFile | Configuring SSH key file: {0}. | {0} = SSH Key File Path
ConnectionFailed | Unable to connect to {0}. | {0} = Site or service name
ConnectionFailedWithMessage | Unable to connect to {0}. The service returned an error: {1}. | {0} = Site or service name, {1} = error information
CurrentAndNewPasswordsAreIdentical | Unable to change password for account {0}, the new password is identical to the current password. | {0} = Account Name
DisableKeyAuth | Disabling SSH key authentication for account {0}. | {0} = Name of account
DisableKeyAuthFail | Failed to disable SSH key authentication for account {0} in path {1}. | {0} = Account name, {1} = Authorized keys path
DisableKeyAuthSuccess | Successfully disabled SSH key authentication for account {0} in path {1}. | {0} = Account name, {1} = Authorized keys path
DisablePasswordAuth | Disabling password authentication for account {0}. | {0} = Name of account
DisablingAccount | Suspending account {0}. | {0} = Name of account
DiscoverAccountsFailed | Account discovery on asset {0} failed due to error. | {0} = Asset name
DiscoverAccountsFailedWithReason | Account discovery failed on {0} with error: {1}. | {0} = Asset Name, {1} = error message
DiscoverAccountsFiltering | Filtering discovered accounts on asset {0}. | {0} = Asset name
DiscoverAccountsSucceeded | Account discovery on asset {0} succeeded. | {0} = Asset name
DiscoveredHostKey | Discovered SSH host key for asset {0}. | {0} = Asset name
DiscoverHostKeyFailed | Failed to discover SSH host key for asset {0}. | {0} = Asset name
DiscoveringAccounts | Discovering accounts on asset {0}. | {0} = Asset name
DiscoverSshConfig | Discover Ssh key configuration for account {0} on asset {1}. | {0} = Name of account, {1} = Asset name or address
DiscoverSshKeysFail | Discovery of SSH keys failed for account {0} on asset {1}. | {0} = Account name, {1} = asset name
DiscoverSshKeysFailWithError | Discovery of SSH keys failed for account {0} on asset {1} with error {2}. | {0} = Account name, {1} = asset name, {2} = error message
DiscoverSshKeysSuccess | Discovery of SSH keys for account {0} on asset {1} succeeded. | {0} = Account name, {1} = asset name
EmptyVariable | A value is required for variable {0} on this platform. | {0} = Name of variable
EnableAccountFail | Failed to enable password authentication for account {0}. | {0} = Name of account
EnablingAccount | Restoring account {0}. | {0} = Name of account
FuncAccountCannotResolve | Unable to resolve account name {0} to the canonical form. | {0} = Configured service account name
FuncAccountLoginFailed | Unable to log in to the asset using service account {0}. | {0} = Service account name
FuncAccountPasswordExpired | Service account password has expired. | 
HostKeyFileMissing | The specified host key file does not exist. | {0} = File name
HostKeyFileRequired | SSH host key file is required to connect. | 
InstallingSshKey | Installing SSH key. | 
InsufficientDelegationPrivileges | Insufficient permission to run the delegation command {0}. | {0} = Delegation command
InsufficientPrivilegesAccessPassword | Insufficient Privileges to access the password information. | 
InsufficientPrivilegesChangePassword | Insufficient permission to change password. | 
InsufficientPrivilegesRequest | Insufficient privileges to perform request. | 
InsufficientPrivilegesSshKey | Insufficient permission to install SSH key. | 
InsufficientPrivilegesToAccess | Insufficient privileges to access {0}. | {0} = Name of file or resource
InvalidVariable | Variable {0} contains a character that is not permitted on this platform. | {0} = Name of variable
LoggingInToService | Logging in to {0} using account {1}. | {0} = Site or cloud service name, {1} = account name
LoggingInWithAccountFailed | Logging in to {0} with account {1} failed. | {0} = Site or cloud service name, {1} = account name
LoginNotPermitted | User {0} does not have permission to login to this platform. | {0} = Name of account
LookingUpUser | Looking up user information for {0}. | {0} = Account name
MaxLoginsExceeded | Login was rejected for user {0} because the maximum login count has been exceeded. | {0}= User name
MismatchAwsAccount | The service user credentials do not have access to the selected AWS account: {0}. The AWS account must match one of the available account aliases: {1}. | {0} = AWS account name , {1} = AWS account alias list
MismatchServiceAccount | The credentials do not match the service user name: {0}. | {0} = Account name
NetworkScanningProgress | Network scanner has discovered {0} assets so far. | {0} = Assets found
NetworkScanningResults | Network scanner discovered {0} assets. | {0} = Final count of assets found
NewSshKeyConfigured | Successfully configured and verified new SSH key. | 
NewSshKeyFailed | Failed to configure the new SSH key. | 
NewSshKeyMissing | The new SSH key must be specified. | 
NewSshKeySameAsOld | The new SSH key is the same as the SSH key to be removed. | 
NewSshKeyTestFailed | Unable to connect to the asset with the new SSH key. | 
NewSshKeyTesting | Connecting to the asset to test the new SSH key. | 
NoKeyToAdd | No SSH key to add. | 
NoKeyToRemove | No key to remove. | 
NotSupported | This operation is not supported on this asset. | 
OldPasswordRequired | Asset requires existing password for account. | 
PasswordChangeFailed | Unable to change password for account {0} due to an error. | {0} = Account Name
PasswordChangeFailedWithReason | Failed to change the password for account {0} with error: {1}. | {0} = Account name, {1} = error message
PasswordCheckFailed | Unable to check password on asset {0} due to an error. | {0} = Name of asset
PasswordCheckFailedLockedOrDisabled | Unable to check password on asset {0} because account {1} is locked or suspended. | {0} = Asset name, {1} = account name
PasswordDisableFail | Failed to disable password authentication for account {0} | {0} = Account name
PasswordDisableSuccess | Successfully disabled password authentication for account {0} | {0} = Account name
PasswordDoesNotMatchAsset | The password for account {0} does not match the password on the asset. | {0} = Account name
PasswordFailedComplexity | Unable to change password, the password failed complexity rules on the asset. | 
PasswordForAccountChanged | Password for account {0} has been changed. | {0} = Account name
PasswordForAccountNotChanged | Password for account {0} has not been changed. | {0} = Account name
PasswordMatchesAsset | The password for account {0} matches the password on the asset. | {0} = Account name
PasswordTooLong | Unable to change password for account {0}, the new password is too long. | {0} = Account Name
PasswordTooShort | Unable to change password for account {0}, the new password is too short. | {0} = Account Name
PasswordTooWeak | Unable to change password for account {0}, the new password is too weak. | {0} = Account Name
QueryingAssetForDependentServices | Querying asset for dependent services. | 
RemoveSshKeyFail | Failed to remove SSH key for account {0}. | {0} = Account name
RemoveSshKeyFiles | Removing SSH keys configured in files {0}. | {0} = SSH Key files
RemovingOldSshKey | Removing the old SSH key. | 
ReplacingOldKeys | Replacing existing SSH keys with new key | 
RestartingServicesOnAsset | Restarting services on asset. | 
RetrievingAccountMode | Retrieving mode for account {0}. | {0} = Name of account
ServiceRestarted | Service {0} restarted. | {0} = Service name
ServiceRestartFailed | Service {0} restart failed. | {0} = Service name
ServiceRestartFailedWithCodeAndReason | Service {0} restart failed with error code 0x{1:X}: {2}. | {0} = Service name. {1} = error code, {2} = error message
ServiceRestartFailedWithReason | Service {0} restart failed with error: {1}. | {0} = Service name. {1} = error message
ServiceStopFailed | Failed stopping service {0}. | {0} = Service name
ServiceStopFailedWithCodeAndReason | Failed stopping service {0} with error code 0x{1:X}: {2}. | {0} = Service name. {1} = error code, {2} = error message
ServiceStopFailedWithReason | Failed stopping service {0} with error: {1}. | {0} = Service name. {1} = error message
ServiceStopping | Stopping service {0}. | {0} = Service name
ServiceStopTimeout | Timed out waiting for service {0} to stop. | {0} = Service name
ServicesWaitingForStop | Waiting for {0} services to stop. | {0} = Number of services
ServiceUpdatedOnAsset | Service {0} updated on asset {1}. | {0} = Service name, {1} = Asset name or address
ServiceUpdateFailedWithException | Updating service on asset {0} failed with error code 0x{1:X}: {2}. | {0} =Asset name or address. {1} = error code, {2} = error message
ServiceWaitingForStop | Waiting for 1 service to stop. | 
SessionTimeOut | Timed out while waiting for session {0} to complete. | {0} = Session Id
SmaAccountMustBeLocal | SonicWall SMA accounts must be local. | 
SmaOnlySupportsLocalAdmin | Currently the SonicWall SMA module can only be used to manage local\admin. | 
SmaPendingChangesTimeout | Password changes failed because there are pending changes on the SMA/CMS asset {0}. | {0} = Asset Name
SmaWaitingPendingChanges | Waiting for pending changes on SMA/CMS asset {0}. | {0} = Asset Name
SshKeyChangeSucceeded | Successfully rotated SSH key. | 
SshKeyConfigFail | Failed to update SSH key configuration. | 
SshKeyConfigSuccess | Successfully updated SSH key configuration. | 
SshKeyConfiguredInFile | SSH key is already configured in file {0}. | {0} = Ssh Key file
SslInUse | Successfully enabled SSL for connection. | 
SslNotAvailable | Ssl is not available for connections to this asset: {0}. | {0} = Asset name
SslRequested | Requesting an SSL connection to asset {0}. | {0} = Asset name
StartNetworkScanning | Executing Network scanner to handle session {0}. | {0} = Session Id
StartPlatformModuleWithSessionId | Executing platform module to handle session {0}. | {0} = Session Id
SystemLoginCheck | System login test. | 
TaskServiceConnecting | Connecting with task service on asset {0}. | {0} = Asset name or address
TaskServiceReturnedCount | Task service returned {0} tasks. | {0} = Number of tasks returned
TaskServiceUnauthorized | Unable to connect with task service using provided service account information. | 
TaskUpdated | Task {0} updated. | {0} = Name of updated task
TemplateNotFound | Authorized key store template not found in SSH configuration file:{0}, using default. | {0} = SSH Server Configuration file
TransportError | Transport reported error: {0}. | {0} = Error Text
UnexpectedResponse | The platform did not respond with the expected data. | 
UnexpectedResponseWithData | The platform did not respond with the expected data: {0}. | {0} = Description
UnlockingAccount | Unlocking account. | 
UpdateDependentFailure | Updating systems depending on account {0} completed with errors. Please refer to the task log for more information. | {0} = Name of account
UpdateDependentSuccess | Updating systems depending on account {0} completed. | {0} = Name of account
UseSshDefaults | Cannot read configuration file: {0}; using default settings. | {0} = SSH Server Configuration File Path
VerifyCertFailed | Failed to validate the SSL certificate. | 
VerifyCertSuccess | Successfully validated the SSL certificate. | 
VerifyingPassword | Verifying Password. | 
VmwareApiVersionNotSupported | vSphere management API version {0} not supported. | {0} = API version
VmwareServerTypeNotRecognised | Unable to determine vSphere server type of asset {0}. | {0} = Asset name
