# Variable scoping

***Global:***
All operation parameters defined for an operation are copied to variables in RSMS and are global in scope. Any operation parameter can be accessed anywhere in the script.

Custom variables can be defined anywhere in a script, but the scope will depend on where the variable is defined.
Any variable declared in the top level of an operation, such as CheckSystem, is global in scope, and can be accessed anywhere in the script. 
Variables that have the prefix Global: when created will also be global in scope.

***Local:***
All other created variables will be local in scope. Scope is defined by what is contained in the 'Do' Blocks. Lower level 'Do' Blocks can see the variables defined in higher level 'Do' blocks back up to the function boundary. Higher level 'Do' Blocks cannot see the variables defined in lower level 'Do' blocks. An attempt to access a variable that is out of scope will result in an error when the operation is run.

# Variable Naming
A variable name can only contain letters, numbers or underscore character. It cannot begin with a number. 

# String Variable Substitution

The %identifier% pattern is called a "variable substitution pattern", and as the name suggests it is literally substituting the values of variables in to a string.   
Since it is a string operation, it will always return a string.   
This pattern can only be used with variables of a simple type (e.g. string, int), and will always result in a string variable, regardless of the type of the variable substituted.

### Defaults:  
By default, if a string variable substitution resolves to a null or empty string, RSMS will throw an error. This is intentional, to avoid running an unintentional command as a result of resolving a missing or mistyped variable name.

To change this behaviour, then the script must assign a default value when resolving the variable, using the syntax : %<name>::$<default>%, e.g.  %DelegationPrefix::$sudo% will set DelegationPrefix variable to 'sudo' if the DelegationPrefix operation paramaeter is empty or null.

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
    "Value": "%FirstName::$empty%"
  }
}

```
This example will result in CopyOfFirstName having the string value "Bubba", or the string value "empty" if FirstName happens to be empty. 

**Example:**
```
{
    "SetItem": {
        "Name": "Age",
        "Value": 100
    }
},
{
  "SetItem": {
    "Name": "CopyOfAge",
    "Value": "%Age::$0%"
  }
}

```
This example will result in CopyOfAge having the string value "100", or the string value "0" if Age happens to be empty.

# Inline Expressions

The %{expr}% pattern marks an inline expression. This method of resolving variables is much more powerful and flexible than using variable substitution. 

When the whole input is an expression the value resolves to the type and value of the expression result. 

When the pattern appears in the middle of the string the expression is resolved, the result converted to a string and substituted in to the rest of the string, hence the result is a string.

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
