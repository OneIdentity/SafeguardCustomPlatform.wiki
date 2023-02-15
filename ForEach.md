Executes a block of commands on each element in a collection of items

**Parameters**

Parameter Name | Description | Required
------------ | ------------- | ----
CollectionName | The collection to iterate through | Yes
ElementName | The item of the collection that | Yes
Body | The commands to be executed in the loop | Yes
MaxIterations|Limit the maximum number of iterations for the loop. Added in v7.2| No

**Example:**

```
{
  "SetItem": {
    "Name": "rhymeString",
    "Value": [ "Mary", "had", 37, "little", "lambs" ]
  }
},
{
  "ForEach": {
    "CollectionName": "rhymeString",
    "ElementName": "word",
    "Body": {
      "Do": [
        {
          "Log": {
            "Text": "The word is: %word%"
          }
        }
      ]
    }
  }
}
```