- **Package:** NJsonSchema

The `SampleJsonSchemaGenerator` generates a [[JSON Schema|JsonSchema4]] from sample JSON data.

```csharp
var schema = JsonSchema4.FromSampleJson("...");
var schemaJson = schema.ToJson();
```

... or create a `SampleJsonSchemaGenerator` instance and call the `Generate("...")` method. 
