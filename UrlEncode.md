Convert a text string into a URL-encoded string

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|--|--|
Source| The string to be converted into a URL-encoded string | String|Permitted|Yes
ResultVariable | The name of the variable that will receive the converted string | String|Not Permitted| Yes
IsSecret | If true, causes the ResultVariable created to be flagged as secret so that its value is not logged. Defaults to false.  | Boolean|Not Permitted| No

**Example:**

```
{
	"UrlEncode": {
		"Source": "%Url%",
		"ResultVariable": "EncodedUrl"
	}
},
```

**Compatibility**

This command was introduced in Safeguard 2.8