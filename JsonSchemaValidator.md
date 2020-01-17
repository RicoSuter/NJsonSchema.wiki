- Package: **NJsonSchema**
- Type: [NJsonSchema.Validation.JsonSchemaValidator](https://apiverse.io/organizations/nuget-org/nuget-feeds/public/packages/NJsonSchema/versions/latest?type=NJsonSchema.Validation.JsonSchemaValidator&namespace=NJsonSchema.Validation&assembly=netstandard-2.0)

Usage: 

```csharp
var data = "{...}";
var schema = await JsonSchema.FromJsonAsync("{...}");
var validator = new JsonSchemaValidator();
var result = validator.Validate(data, schema);
```

If you don't need to customize the validator, you can just call the `Validate()` method on the schema:

```csharp
var data = "{...}";
var schema = await JsonSchema.FromJsonAsync("{...}");
var result = schema.Validate(data);
```

The method `Validate(jsonData, schema)` returns a collection of validation errors or throws a `JsonReaderException` exception if the JSON data cannot be processed. 

