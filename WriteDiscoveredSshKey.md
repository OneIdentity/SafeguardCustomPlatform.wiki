# Description

A mechanism for the script to return authorized key discovery information to the client.   
This should be called for each authorized key discovered for the account on the remote host.  

# Parameters

Parameter Name | Description | Type|Resolved Type|Required
------------ | ------------- | ---- | -------|----
SshKey| The public key string | Array| String|Yes
KeyType| The public key type|Array|  String|Yes
Comment| The public key comment | Array| String|No
Options| The public key options | Array| String|No

# Examples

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

