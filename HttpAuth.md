Define the authentication method to use with an HTTP request

**Parameters**

Parameter Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|---|---|
RequestObjectName| The name of the Request object to apply the authentication method |String|Not Permitted| Yes
Type| The type of authentication. Valid values are:  _Basic _and _Digest_ |String|Not Permitted| Yes
Credentials| The values to provide for the selected authentication  |object|n/a| Yes


**Credentials**

For Basic authentication:

Property Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|--|--|
Login| The name of the account | String|Permitted|Yes
Password| Password of the account | String|Permitted| Yes

For Digest authentication:

Property Name | Description | Type|Expression/Variable|Required
------------ | ------------- | ----|--|--
Login| The name of the account | String|Permitted| Yes
Password| Password of the account | String|Permitted| Yes
Uri| Uri associated with authentication | String|Permitted| Yes
Domain| Domain associated with authentication | String|Permitted| No


**Examples:**


Set up Basic authentication for a request

```
{
  "NewHttpRequest": {
    "ObjectName": "SystemRequest"
  }
},
{
  "HttpAuth": {
    "RequestObjectName": "SystemRequest",
    "Type": "Basic",
    "Credentials": {
      "Login": "%FuncUserName%",
      "Password": "%FuncPassword%"
    }
  }
},
{
  "Request": {
    "RequestObjectName": "SystemRequest",
    "ResponseObjectName": "SystemResponse",
    "Verb": "GET",
    "Url": "/HTTP/Basic/",
    "IgnoreServerCertAuthentication": true,
    "Content": {
      "ContentType": "text/html"
    }
  }
}
```


Set up Digest authentication for a request

```
{
  "NewHttpRequest": {
    "ObjectName": "SystemRequest"
  }
},
{
  "HttpAuth": {
    "RequestObjectName": "SystemRequest",
    "Type": "Digest",
    "Credentials": {
      "Login": "%FuncUserName%",
      "Password": "%FuncPassword%",
      "Uri": "%AddressGiven%/HTTP/Digest/"
    }
  }
},
{
  "Request": {
    "RequestObjectName": "SystemRequest",
    "ResponseObjectName": "SystemResponse",
    "Verb": "GET",
    "Url": "/HTTP/Digest/",
    "IgnoreServerCertAuthentication": true,
    "Content": {
      "ContentType": "text/html"
    }
  }
}
```

NOTE: It is strongly advised that you only use https:// URI scheme.

**Compatibility**

This command was introduced in Safeguard 2.8