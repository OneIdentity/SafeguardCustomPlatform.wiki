Receive data via SSH or TN3270 from a remote machine.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
ConnectionObjectName | The string that identifies which connection to receive the data on | Yes
BufferName | The variable that receives the content | No
Append | Indicates that the data received should be added to the data already in buffer | No
ExpectTimeout | The time to wait, in milliseconds, for the ExpectRegex condition to match | No
ExpectRegex | A regular expression string used to determine if we are done receiving. The receive continues until the pattern is matched in the received data or the ExpectTimeout time is reached. | No
ContainsSecret | If true, suppress logging what was received and sets variable BufferName as secret. Defaults to false. | No

**Example:**

```
{
  "Receive": {
    "ConnectionObjectName": "ConnectSsh",
    "Buffer": "ReturnStatus"
    "ExpectTimeout": 3000,
    "ExpectRegex": "(>|#) $"
  }
}
```