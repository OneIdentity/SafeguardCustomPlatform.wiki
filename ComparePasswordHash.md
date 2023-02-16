Compare a password hash obtained from a remote system with a hash generated from a password locally. The CryptSharp library is used to encrypt the local password.


**Parameters**

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ----|--------|----------------
Password | The plaintext password to hash and compare | Value|String|Yes
SaltedHash | The hash obtained from the remote system with which to compare the password |Value| String|Yes
ResultVariable | The name of a variable to create or update with a boolean result of the comparison | String|String|No


**Example:**

```
{
  "ComparePasswordHash": {
    "Password": "%{ AccountPassword }%",
    "SaltedHash": "%{ RemoteHash }%",
    "ResultVariable": "PasswordMatches"
  }
},
{
    "Condition": {   
       "If": "PasswordMatches",
       "Then": {
          "Do":[
              { "Log" : { "Text" : "The password matched" }}
          ]
       } 
    }
}
```
