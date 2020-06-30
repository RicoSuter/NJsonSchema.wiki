- **Package:** NJsonSchema
- **Type:** [NJsonSchema.Generation.SampleJsonSchemaGenerator](https://apiverse.io/organizations/nuget-org/nuget-feeds/public/packages/NJsonSchema/versions/latest?type=NJsonSchema.Generation.SampleJsonSchemaGenerator&namespace=NJsonSchema.Generation&assembly=netstandard-2.0)

The `SampleJsonSchemaGenerator` generates a [[JSON Schema|JsonSchema]] from sample JSON data.

```csharp
var schema = JsonSchema.FromSampleJson("...");
var schemaJson = schema.ToJson();
```

... or create a `SampleJsonSchemaGenerator` instance and call the `Generate("...")` method. 
