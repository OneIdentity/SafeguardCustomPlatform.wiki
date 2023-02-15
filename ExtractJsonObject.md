Convert a JSON text string into a JSON object.  This object can be manipulated in embedded expressions.

**Parameters**

Parameter Name | Description |Type|Expression/Variable| Required
------------ | ------------- | ----|--|----|
JsonObjectName| The string containing the JSON | String|Not Permitted|Yes
Name| The name of the variable that will be assigned the JSON object | String|Not Permitted| Yes
ContainsSecret | If true, suppress logging what was converted and sets parameter Name as secret. Defaults to false. | Boolean|Not Permitted | No

**Example:**

Retrieve Robert's info from the list of system users.

```
{
	"SetItem": {
		"Name": "SystemUsers",
		"Value": "[ { 'Name': 'Robert' , 'Id': '1' }, { 'Name': 'John' , 'Id': '2' }, { 'Name': 'Patrick' , 'Id': '3' } ]"
	}
},
{
	"SetItem": {
		"Name": "UserName",
		"Value": "Robert"
	}
},
{
	"ExtractJsonObject": {
		"JsonObjectName": "SystemUsers",
		"Name": "ParsedUsers"
	}
},
{
	"Log":{"Text": "%{ParsedUsers}%"}
},
{
	"SetItem": {
		"Name": "ParsedUser",
		"Value": "%{ ParsedUsers.FirstOrDefault(o => o.Name != null && o.Name.Value == UserName) }%"
	}
},
{
	"SetItem": {
		"Name": "UserId",
		"Value": "%{ ParsedUser.Id.Value }%"
	}
},
{
	"Log":{"Text": "%UserId%"}
}
```

When retrieving a value from an object name-pair (ie "Name": "Robert"), refer to its Value (Name.Value).

Objects extracted using this component are JToken objects from the [Newtonsoft Json.NET](https://www.newtonsoft.com/json) framework.

**Compatibility**

This command was introduced in Safeguard 2.8