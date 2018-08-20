Evaluate/Execute an in-line expression.

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
Expression| The in-line expression | Yes
LogResult | Whether to log, default true. The log file gives details on the evaluation. Use this to suppress logging if it might contain sensative data. | No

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