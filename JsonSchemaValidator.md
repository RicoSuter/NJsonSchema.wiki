Usage: 

```csharp
var data = "{...}";
var schema = await JsonSchema4.FromJsonAsync("{...}");
var validator = new JsonSchemaValidator();
var result = validator.Validate(data, schema);
```

If you don't need to customize the validator, you can just call the `Validate()` method on the schema:

```csharp
var data = "{...}";
var schema = await JsonSchema4.FromJsonAsync("{...}");
var result = schema.Validate(data);
```

The method `Validate(jsonData, schema)` returns a collection of validation errors or throws a `JsonReaderException` exception if the JSON data cannot be processed. 

