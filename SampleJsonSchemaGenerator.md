- **Package:** NJsonSchema

The `SampleJsonSchemaGenerator` generates a [[JsonSchema4]] from sample JSON data.

```csharp```
var schema = JsonSchema4.FromSampleJson("...");
```

... or create a `SampleJsonSchemaGenerator` instance and call the `Generate("...")` method. 
