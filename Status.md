Publish a progress status message via the framework.

**Parameters**

Parameter Name | Data Type | Description | Required
------------ | ---------- | ------------- | ----
Type | Enum (StatusType) | The high level status type | Yes
Percent | Integer | An approximate indication of progress as a percentage | Yes
Message | Message object (see below) | The message to publish | Yes


**Message Object**

Parameter Name | Data Type | Description | Required
------------ | ---------- | ------------- | ----
Name | Enum (MessageId)	 | The symbolic name that represents a status message int the status string resource | Yes
Parameters | Array of strings | Parameters used to format the message identified by Name | Dependent on the content of the message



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