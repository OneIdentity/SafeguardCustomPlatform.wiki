Receive data via SSH or TN3270 from a remote machine.

**Parameters**

Parameter Name | Description |Type|Expression/Variable| Required
------------ | ------------- | ----|--|--|
ConnectionObjectName | The string that identifies which connection to receive the data on | String|Not Permitted|Yes
BufferName | The variable that receives the content| String|Not Permitted| No
Append | Indicates that the data received should be added to the data already in buffer | Boolean|Not Permitted| No
ExpectTimeout | The time to wait, in milliseconds, for the ExpectRegex condition to match | String|Permitted| No
ExpectRegex | A regular expression string used to determine if we are done receiving. The receive continues until the pattern is matched in the received data or the ExpectTimeout time is reached. | String|Permitted| No
ContainsSecret | If true, suppress logging what was received and sets variable BufferName as secret. Defaults to false. | Boolean|Not Permitted| No
ExpectOptions | An optional array of options to apply to the regex. Valid values are Singleline, Multiline, IgnoreCase, IgnorePatternWhiteSpace, RightToLeft. Added in v6.13| Array|n/a| No
TimeoutResultVariableName | The name of a variable to store the result if a timeout occurs without a match. Added in v6.13| String|Not Permitted|No

**Example wait maximum of 3 seconds for either a sudo prompt, an expected prompt string, or an error:**

```
{
  "Receive": {
    "ConnectionObjectName": "ConnectSsh",
    "Buffer": "OutputBuffer"
    "ExpectTimeout": 3000,
    "ExpectRegex": "(sudo password)|(myprompt)|(error)"
  }
}
```