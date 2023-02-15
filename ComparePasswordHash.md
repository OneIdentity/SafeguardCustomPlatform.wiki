Compare a password hash obtained from a remote system with a hash generated from a password locally.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Password | The local password to hash and compare | Yes
SaltedHash | The hash obtained from the remote system with which to compare the password | Yes
ResultVariable | The variable to create or update with a boolean result of the comparison | No


**Example:**

```
{
  "ComparePasswordHash": {
    "Password": "PasswordToHashAndCompare",
    "SaltedHash": "RemoteHash",
    "ResultVariable": "PasswordMatches"
  }
},
{
    "Condition": {   
       "If": "PasswordMatches",
       "Then": {
          :
          :
       } 
    }
}
```
