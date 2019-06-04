Convert a URL-encoded string into a decoded string

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Source| The URL-encoded string to be converted into a decoded string | Yes
ResultVariable | The name of the variable that will receive the converted string | Yes
IsSecret | If true, causes the ResultVariable created to be flagged as secret so that its value is not logged. Defaults to false.  | No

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