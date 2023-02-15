Create or update a variable and its value.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Name | The string used to identify the variable | Yes
Value | The value of assign to the variable | No
IsSecret| Use this to suppress logging if the variable might contain sensative data. Defaults to false. | No


**Example:**

```
{
    "SetItem": {
        "Name": "index",
        "Value": 0
    }
},
{
  "SetItem": {
    "Name": "rhymeString",
    "Value": [ "Mary", "had", 37, "little", "lambs" ]
  }
},
{
    "SetItem": {
        "Name": "Global:EatChocolate",
        "Value": true
    }
},
{
    "SetItem": {
        "Name": "complexObject",
        "Value": {
           "MyName" : "object1",
           "MyValue1": 100,
           "AnotherValue" : {
              "Name": "one",
              "TheValue" : "two"
           }
        }
    }
}
```

**Variable scoping**

***Global:***
Parameters passed into the operations or declared in the top level of an operation, such as CheckSystem, are global variables in scope.   
Variable that have the prefix Global: when created will also be global in scope.

***Local:***
All other created variables will be local in scope. Scope is defined by what is contained in the 'Do' Blocks. Lower level 'Do' Blocks can see the variables defined in higher level 'Do' blocks back up to the function boundary. Higher level 'Do' Blocks cannot see the variables defined in lower level 'Do' blocks.

**String Variable Substitution**

The %identifier% pattern is called a "variable substitution pattern", and as the name suggests it is literally substituting the values of variables in to a string. Since it is a string operation, it will always return a string. It can only be used with variables of a simple type (e.g. string, int), and will always result in a string variable, regardless of the type of the variable substituted.

**Example:**
```
{
    "SetItem": {
        "Name": "FirstName",
        "Value": "Bubba"
    }
},
{
  "SetItem": {
    "Name": "CopyOfFirstName",
    "Value": "%FirstName%"
  }
}

```
This example will result in CopyOfFirstName having the string value Bubba. 

**Inline Expressions**

The %{expr}% pattern marks an inline expression. When the whole input is an expression the value resolves to the type of the expression result. When the pattern appears in the middle of the string the expression is resolved, the result converted to a string and substituted in to the rest of the string, hence the result is a string.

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
    "Name": "index",
    "Value": "%{index + 1}%"
  }
}
{
  "Log": {
    "Text": "Index below limit %{index < 10}%"
  }
}
```
This example will result in index having the int value of 1 and the string "Index below limit True" will be logged.

