A mechanism for the script to return account discovery information to the client.   
This should be called for each account discovered on the remote host. A constraint filter must be configured to filter the required accounts that will be reported to the client (ie Safeguard). A constraint filter must be configured in the 'AccountDiscovery' operation parameter, but can be overridden in the FilterQuery property of the 'WriteDiscoveredAccount' command. The constraint filter can be used to match on any/all of the following: user name, user id, group name, group id, relative id.

**Parameters**

Parameter Name | Description | Type | Resolved Type |Required
------------ | ------------- | ---- | -------|---|
Name | The name of the discovered account | Value |String | Yes
UserId | The ID of the discovered account | Value |String | No
GroupId | The group ID of the discovered account |Value | String | No
Groups | The list of groups for the discovered  account, see below |Value |Array | No
FilterQuery |The filter to match the discovered accounts, see below | Object|Object |No


**Group**
Each group in the list of Groups is an object with the following properties
Parameter Name | Description | Type |Resolved Type|Required
------------ | ------------- | ---- | -------|--|
Name | The name of the group | String|String|  No
Id | The ID of the group |String|String| Yes
Guid | The Guid of the group, if supported |String |String| No


**FilterQuery**
A query is required to filter the results that will be reported to Safeguard. The query can alternatively be configured as an operation parameter called "DiscoveryQuery". 


Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ---- | -------|--|
Rules | Array of rules, see below | Array|Array|Yes


**Rule**
Parameter Name | Description | Type|Resolved Type| Required
------------ | ------------- | ---- | ---------|--|
Name| A string to identify the rule |String| String| No
Type| The filter type. This must be set to 'Constraints'|String|String|Yes
Filters| The constraint filters to apply, see below|Object|Object|No

Constraint Filter
Parameter Name | Description |Type| Resolved Type|Required
------------ | ------------- | ---- | -------|--|
UserName | The Rule for UserName, '' for all | String|String|No
UserId | The Rule for UserId, '' for all |String|String| No
Group | The Rule for Group, '' for all | String|String|No
GroupId | The Rule for GroupId, '' for all |String|String| No
RelativeId | The Rule for RelativeId, '' for all | String|String|No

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
