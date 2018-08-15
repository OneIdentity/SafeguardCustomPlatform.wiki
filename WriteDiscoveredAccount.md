A mechanism for the script to return account discovery information to the client.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Name | The name of the account | Yes
UserId | The ID of the account | No
GroupId | The group ID of the account | No
Groups | The list of groups for this account, see below | No

**Groups**

Parameter Name | Description | Required
------------ | ------------- | ----
Name | The name of the group | No
Id | The ID of the group | No


**Example:**

```
{
  "WriteDiscoveredAccount": {
    "Name": "Tom",
    "UserId": "1234",
    "Groups": [
      {
        "Name": "groupName1"
      },
      {
        "Id": "654"
      },
      {
        "Id": "987",
        "Name": "groupName3"
      }
    ]
  }
}
```
**Example two:**

```
  {
    "SetItem": {
      "Name": "GroupList",
      "Value": "%{new List<DiscoverGroup>();}%"
    }
  },
  {
    "Eval": {
      "Expression": "%{GroupList.Add(new DiscoverGroup{Name=GroupName, Id=GroupId})}%"
    }
  },
  {
    "WriteDiscoveredAccount": {
      "Name": "%AccountName%",
      "UserId": "%AccountUID%",
      "GroupId": "%AccountGID%",
      "Groups": "%{GroupList}%"
    }
  }
```