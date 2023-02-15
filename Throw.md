The throw command logs the associated message and bubbles execution up to a try catch finally block. If the exception is not handled within the script, the code invoking the operation handles it and the operation is considered to have failed. The variable 'Exception' is populated with the Value given to throw and is available in the catch block.

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|--|--|
Value | A message to indicate what the problem was. It will be logged. | String|Permitted|No

**Example:**

```
{
    "Throw": { "Value": "throw message" }
}
```