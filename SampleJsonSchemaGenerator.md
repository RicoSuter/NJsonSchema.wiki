- **Package:** NJsonSchema

The `SampleJsonSchemaGenerator` generates a [[JSON Schema|JsonSchema]] from sample JSON data.

```csharp
var schema = JsonSchema.FromSampleJson("...");
var schemaJson = schema.ToJson();
```

... or create a `SampleJsonSchemaGenerator` instance and call the `Generate("...")` method. 
