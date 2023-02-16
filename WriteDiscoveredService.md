A mechanism for the script to return service discovery information to the client.   
This should be called for each service discovered on the remote host. A constraint filter must be configured to filter the required services that will be reported to the client (ie Safeguard). A constraint filter must be configured in the 'ServiceDiscovery' operation parameter, but can be overridden in the FilterQuery property of the 'WriteDiscoveredService' command. The filter can match on any or all of the following: service name, service type, account name.

**Parameters**

Parameter Name | Description | Type |Resolved Type|Required
------------ | ------------- | ---- |---|---|
ServiceName | The name of the service | Value|String | Yes
DisplayName| The display name of the service (if different from the name)| Value|String | No
Account| The account that the service runs as | Value|String | No
ServiceType| The type of service. Valid values are:_WinService, WinTask, WinIisPool, WinDCom, WinComPlus_ |Value|String|No
Enabled | Whether the service is enabled|Value|Boolean|No
LocalAccount|Whether the account is local. Added in V7.2|Value|Boolean|No
FilterQuery | The filtering rules to filter the discovered accounts, see below | Object |Object|No



**FilterQuery**
A query is required to filter the results that will be reported to Safeguard. The query can alternatively be configured as an operation parameter called "ServiceDiscoveryQuery".  


Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ---- | -------|--|
Rules | Array of rules, see below | Array|Array|Yes


**Rule**
Parameter Name | Description | Type|Resolved Type| Required
------------ | ------------- | ---- | ---------|--|
Name| A string to identify the rule |String|String|  No
Type| The filter type. This must be set to 'Constraints'|String|String|Yes
Filters| The constraint filters to apply, see below|Object|Object|No

Constraint Filter
Parameter Name | Description |Type|Resolved Type| Required
------------ | ------------- | ---- | -------|--|
Account| Filter on account name, '' for all |String| String|No
ServiceName| Filter on servicename, '' for all |String|String| No
ServiceType| An array of service type to match, valid values are Valid values are:_WinService, WinTask, WinIisPool, WinDCom, WinComPlus_, [] for all | Array|Array|No


**Example 1: Filter on any account name beginning with 'admin', overriding the 'ServiceDiscovery' operation parameter passed in to the operation:**

```
{
    "WriteDiscoveredService": {
        "ServiceName": "win service 1",
        "Account": "admin1",
        "ServiceType":"WinService",
        "Enabled": true,
        "FilterQuery": {
            "Rules": [
                {
                    "Name": "any UserId > 100",
                    "Type": "Constraints",
                    "Filters": {
                        "Account": "admin.*"
                    }
                }
            ]
        }
    }
 },
```

**Example two: Assuming the ServiceName, Runas, Enabled, ServiceType string variables have been retrieved. Include all services, overriding the 'ServiceDiscovery' operation parameter passed in to the operation: **

```
{
    "WriteDiscoveredService": {
        "ServiceName": "%{ ServiceName }%",
        "Account": "%{ Runas }%",
        "ServiceType":"%{ ServiceType }%",
        "Enabled": "%{ Enabled }%",
        "FilterQuery": {
            "Rules": [
                {
                    "Name": "all services",
                    "Type": "Constraints",
                    "Filters": {
                    }
                }
            ]
        }
    }
 },
```
**Example three: use the 'ServiceDiscoveryQuery' operation parameter passed in to the operation to filter: **

```
  {
    "WriteDiscoveredService": {
        "ServiceName": "%{ ServiceName }%",
        "Account": "%{ Runas }%",
        "ServiceType":"%{ ServiceType }%",
        "Enabled": "%{ Enabled }%"
    }
 },
```
