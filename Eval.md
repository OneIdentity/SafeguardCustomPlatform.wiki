Evaluate/Execute an in-line expression. The expression can be any valid C# inline expression see [Variable Reference](https://github.com/OneIdentity/SafeguardCustomPlatform/wiki/Variables) for details

**Parameters**

Parameter Name | Description | Type|Expression/Variabls|Required
------------ | ------------- | ----|--|--|
Expression| The expression to evaluate. The _%{}%_ markers are not required since this can only accept an expression. |Expression |Expression only|Yes

**Example: add an object to a list of discovered groups**
```
{
    "SetItem": {
      "Name": "GroupList",
      "Value": "%{new List<DiscoverGroup>();}%"
    }
  },
  {
    "Eval": {
      "Expression": "GroupList.Add(new DiscoverGroup{Name=GroupName, Id=GroupId})"
  }
}
```

**Example: create an object, and use eval to update the properties of the object**
```
{
    "SetItem": {
        "Name": "MyObject",
        "Value": {
            "Name": null,
            "Age": 0,
            "Email": null
        }
    }
},
{
    "Eval": {
        "Expression": "MyObject.Name = \"jane doe\""
    }
},
{
    "Eval": {
        "Expression": "MyObject.Age = 20"
    }
},
{
    "Eval": {
        "Expression": "MyObject.Email = \"janedoe@one.com\""
    }
}

```