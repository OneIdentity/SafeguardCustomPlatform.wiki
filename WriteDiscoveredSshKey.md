A mechanism for the script to return authorized key discovery information to the client.   
This should be called for each authorized key discovered for the account on the remote host.  

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ---- | -------|----
SshKey| The public key string | String|Permitted|Yes
KeyType| The public key type| String|Permitted|Yes
Comment| The public key comment | String|Permitted|No
Options| The public key options | String|Permitted|No




**Example 1:**

```
{
    "WriteDiscoveredSshKey": {
        "SshKey": "%{ FoundKeyString }%",
        "KeyType": "%{ FoundKeyType }%",
        "Comment" : "%{ FoundComment }%",
        "Options" :"%{ FoundOptions }%"
    }
},

{
    "WriteDiscoveredSshKey": {
        "SshKey": "%{ FoundKeyString }%",
        "KeyType": "ssh-rsa"
    }
}
```

