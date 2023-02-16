To allow reuse, a function can be defined that will execute a block of commands. This function can then be called in multiple places and multiple operations.

**Parameters**

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ---|---|----
Name | The string that identifies the function | String|String|Yes
Parameters | An optional array of parameters to pass in to the function. When the function is called, a value must be passed in for each defined parameter.|Array|Array | No
ResultVariable | The name of the variable to receive the results of the function call. This variable will be created if it does not already exist. The result variable can be of any type - either a simple type (e.g. string, boolean) or a complex object. The script writer must ensure that function call and definition manipulate the same type | String|String|No
IsSecret | If true, causes the ResultVariable created to be flagged as secret so that it's value is not logged. Defaults to false.  | Boolean | Boolean|No



**Function Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Name | The name used to identify the parameter | Yes
Description | A description of the parameter | No
Type | <ul align="Left">The type of the parameter. Current types are:<li>Boolean</li><li>Integer</li><li>Float</li><li>String</li><li>Array</li><li>Object</li><li>Secret</li><li>Email</li></ul> | Yes

**Example:  Define the function 'LoginSsh'**
```
"LoginSsh": {
    "Parameters": [
        { "UserName": { "Type": "String" }},
        { "Password": { "Type": "Secret" }},
        { "LoginKey": { "Type": "Secret" }}
    ],
    "Do": [
            { "Comment": { "Text": "Your code here" }},
            { "Return" : { "Value": true } }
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
{ "Log": { "Text":"Login function returned the result %LoginResult%" }}
```
