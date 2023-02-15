Compare a password hash obtained from a remote system with a hash generated from a password locally.
Note: the ResultVariable must be a valid variable name, and cannot itself be a variable : see [Variable Reference](https://github.com/OneIdentity/SafeguardCustomPlatform/wiki/Variables)

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|--------|----------------
Password | The local password to hash and compare | String|Permitted|Yes
SaltedHash | The hash obtained from the remote system with which to compare the password | String|Permitted|Yes
ResultVariable | The name of a variable to create or update with a boolean result of the comparison | String|Not Permitted|No


**Example:**

```
{
  "ComparePasswordHash": {
    "Password": "%{ PasswordToHashAndCompare }%",
    "SaltedHash": "%{ RemoteHash }%",
    "ResultVariable": "PasswordMatches"
  }
},
{
    "Condition": {   
       "If": "PasswordMatches",
       "Then": {
          "Do":[
              { "Comment" : { "Text" : "The password matched" }}
          ]
       } 
    }
}
```
