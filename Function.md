Execute a function.

**Function Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ---|---|----
Name | The string that identifies the function | String|Not Permitted|Yes
Parameters | An array of parameters to pass in to the function. The function definition requires the definition of the parameters it can receive. More information on parameters below.|Array|n/a | No
ResultVariable | The name of the variable to receive the results of the function call. This variable will be created if it does not already exist. The result variable can be of any type - either a simple type (e.g. string, boolean) or a complex object. The script writer must ensure that function call and definition manipulate the same type | String|Not Permitted|No
IsSecret | If true, causes the ResultVariable created to be flagged as secret so that it's value is not logged. Defaults to false.  | Boolean | Not Permitted|No


**Example:  Define the function 'LoginSsh'**
```
"LoginSsh": {
    "Parameters": [
        {
            "UserName": {
                "Type": "String",
                "Required": true
            }
        },
        {
            "Password": {
                "Type": "Secret",
                "Required": false
            }
        },
        {
            "LoginKey": {
                "Type": "Secret",
                "Required": false
            }
        },
        :
        :
        {
            "Return" : {
               "Value": true
            }
        }
    ],
    "Do": [
            { "Comment": { "Text": "Your code here" }}
    ]
}
```
**Example:  Call the function 'LoginSsh'**
```
{
    "Function": {
        "Name": "LoginSsh",
        "ResultVariable": "LoginResult",
        "Parameters": [
            "%FuncUserName%",
            "%FuncPassword%",
            "%UserKey::$%"
        ]
    }
},
{
    "Log": {
        "Text":"Login function returned the result %LoginResult%"
    }
}
```

**Parameter Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Name | The name used to identify the parameter | Yes
Description | A description of the parameter | No
Type | <ul align="Left">The type of the parameter. Current types are:<li>Boolean</li><li>Integer</li><li>Float</li><li>String</li><li>Array</li><li>Object</li><li>Secret</li><li>Email</li></ul> | No
DefaultValue | If not supplied, use this value. Not supported for required parameters | No
Required | A bool to indicate whether this parameter is required. Default true | No