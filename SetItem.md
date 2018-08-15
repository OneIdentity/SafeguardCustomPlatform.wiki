Create or update a variable and its value.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Name | The string used to identify the variable | Yes
Value | The value of assign to the variable | No
LogResult | A bool to indicate whether the details of this command should be logged. Default true. Use this to suppress logging if the variable might contain sensative data. | No


**Example:**

```
{
    "SetItem": {
        "Name": "index",
        "Value": 0
    }
}
{
  "SetItem": {
    "Name": "rhymeString",
    "Value": [ "Mary", "had", 37, "little", "lambs" ]
  }
}
{
    "SetItem": {
        "Name": "Global:EatChocolate",
        "Value": true
    }
}
```

**Variable scoping**

Global:
Variables passed into the operations or declared in the top level of an operation, such as CheckSystem, are global in scope. Variable that have the prefix Global: when created will be global in scope.

Local:
All other created variables will be local in scope. Scope is defined by what is contained in the Do Blocks. Lower level Do Blocks can see the variables defined in higher level do blocks back up to the function boundary. Higher level Do Blocks cannot see the variables defined in lower level do blocks.