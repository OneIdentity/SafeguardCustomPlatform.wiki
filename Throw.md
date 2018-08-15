The throw command logs the associated message and bubbles execution up to a try catch finally block. If the exception is not handled within the script, the code invoking the operation handles it and the operation is considered to have failed.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Value | A message to indicate what the problem was. It will be logged. | No

**Example:**

```
{
    "Throw": { "Value": "throw message" }
}
```