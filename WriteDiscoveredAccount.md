A mechanism for the script to return account discovery information to the client.   
This should be called for each account discovered on the remote host. A constraint filter must be configured to filter the required accounts that will be reported to the client (ie Safeguard). A constraint filter must be configured in the 'AccountDiscovery' operation parameter, but can be overridden in the FilterQuery property of the 'WriteDiscoveredAccount' command. 

The results can be filtered by any or all of the following: user name, user id, group name, group id, relative id.

**Parameters**

Parameter Name | Description | Type | Required
------------ | ------------- | ---- | -------
Name | The name of the account | String | Yes
UserId | The ID of the account | String | No
GroupId | The group ID of the account | String | No
Groups | The list of groups for this account, see below |Array | No
FilterQuery | The filtering rules to filter the discovered accounts, see below | Object |No


**Group**
Each group in the list of Groups is an object with the following properties
Parameter Name | Description | Type |Required
------------ | ------------- | ---- | -------
Name | The name of the group | String| No
Id | The ID of the group |String|Yes
Guid | The Guid of the group, if supported |String |No


**FilterQuery**
A query is required to filter the results that will be reported to Safeguard. The query can alternatively be configured as an operation parameter called "DiscoveryQuery".  


Parameter Name | Description | Type|Required
------------ | ------------- | ---- | -------
Rules | Array of rules, see below | Array|Yes


**Rule**
Parameter Name | Description | Type| Required
------------ | ------------- | ---- | ---------
Name| A string to identify the rule |String| No
Type| The filter type. This must be set to 'Constraints'|Enum|Yes
Filters| The constraint filters to apply, see below|Object|No

Constraint Filter
Parameter Name | Description |Type| Required
------------ | ------------- | ---- | -------
UserName | The Rule for UserName, '' for all | String|No
UserId | The Rule for UserId, '' for all |String| No
Group | The Rule for Group, '' for all | String|No
GroupId | The Rule for GroupId, '' for all |String| No
RelativeId | The Rule for RelativeId, '' for all | String|No

**Example 1: Filter on any userid > 100, overriding the 'AccountDiscovery' operation parameter passed in to the operation:**

```
{
        "WriteDiscoveredAccount": {
          "Name": "Tom",
          "UserId": "1234",
          "Groups": "[ { 'Name': 'groupName1' }, { 'Id': '654' }, { 'Id': '987', 'Name': 'groupName3' }, ]",
          "FilterQuery": {
            "Rules": [
              {
                "Name": "any UserId > 100",
                "Type": "Constraints",
                "Filters": {
                  "UserName": "",
                  "UserId": "(10[1-9]+)|(1[1-9][0-9]+)",
                  "Group": null,
                  "GroupId": "",
                  "RelativeId": null
                }
              }
            ]
          }
        }
      },
```
**Example two: Assuming the AccountName, AccountUID, AccountGID, GroupName and GroupID string variables have been retrieved. Include all accounts, overriding the 'AccountDiscovery' operation parameter passed in to the operation: **

```
  {
        "SetItem": {
          "Name": "GroupList",
          "Value": "%{ new List<DiscoveredGroup>() }%"
        }
      },
      {
        "Eval": {
          "Expression": "GroupList.Add(new DiscoveredGroup(GroupName, GroupId))"
        }
      },
      {
        "WriteDiscoveredAccount": {
          "Name": "%{ AccountName }%",
          "UserId": "%{ AccountUID}%",
          "GroupId": "%{ AccountGID}%",
          "Groups": "%{ GroupList }%",
          "FilterQuery": {
            "Rules": [
              {
                "Name": "Include all accounts",
                "Type": "Constraints",
                "Filters": {
                }
              }
            ]
          }
        }
      },
```
**Example three: use the 'DiscoveryQuery' operation parameter passed in to the operation to filter: **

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
