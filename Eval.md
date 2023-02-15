Evaluate/Execute an in-line expression. The expression can be any valid C# expression.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Expression| The in-line expression | Yes

**Example:**

```
{
    "SetItem": {
      "Name": "GroupList",
      "Value": "%{new List<DiscoverGroup>();}%"
    }
  },
  {
    "Eval": {
      "Expression": "%{GroupList.Add(new DiscoverGroup{Name=GroupName, Id=GroupId})}%"
  }
}
```