Create or update a variable and its value.   
The variable can be a simple (e.g. string) or complex object type: the type is determined by the value assigned to the variable. For more information about defining and accessing variables, see [Variables](https://github.com/OneIdentity/SafeguardCustomPlatform/wiki/Variables)

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|--|--|
Name | The string used to identify the variable | String|Not Permitted|Yes
Value | The value of assign to the variable | Any|Permitted| No
IsSecret| Use this to suppress logging if the variable might contain sensative data. Defaults to false. | Boolean|Not Permitted| No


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
