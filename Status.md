# Description
Publish a progress status message via the framework.

# Parameters

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ----|--|--|
Type | <ul align="left">The high level status type. This can be any of the following values:  <li>Success</li> <li>Failure</li> <li>Connecting</li> <li>Checking</li> <li>Changing</li> <li>PasswordMismatch, <li>HostKeyMismatch,  <li>ServiceChangePasswordSuccess, <li>ServiceChangePasswordFailure, <li>ServiceRestartSuccess</li> <li>ServiceRestartFailure</li> <li>TaskChangePasswordSuccess</li> <li>TaskChangePasswordFailure</li> <li>AuthorizedKeyMismatch</li> <li>Discovering</li> | string| Enum (StatusType)|Yes
Percent |  approximate indication of progress as a percentage | Integer|Integer| Yes
Message | The message object to publish, see below |object| Message|n/a| Yes

# Types
## Message 

Parameter Name | Description | Type|Resolved Type|Required
------------  | ------------- | ----|--|--|
Name |The symbolic name that represents a status message in the status string resource. This must be one of the predefined status message ids defined in [Predefined Status Message List](https://github.com/OneIdentity/SafeguardCustomPlatform/wiki/Predefined-Status-Message-List) | String|Enum (MessageId)|Yes
Parameters | The list of expected parameters to format the message identified by Name.| Array|Array|No



# Examples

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