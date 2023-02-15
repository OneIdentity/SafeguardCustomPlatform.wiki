Convert a URL-encoded string into a decoded string

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|--|--|
Source| The URL-encoded string to be converted into a decoded string | String|Permitted|Yes
ResultVariable | The name of the variable that will receive the converted string | String|Not Permitted| Yes
IsSecret | If true, causes the ResultVariable created to be flagged as secret so that its value is not logged. Defaults to false.  | Boolean|Not Permitted| No

**Example:**

```
{
	"UrlDecode": {
		"Source": "%EncodedUrl%",
		"ResultVariable": "DecodedUrl"
	}
}

```

**Compatibility**

This command was introduced in Safeguard 2.8