- **Package:** NJsonSchema.CodeGeneration
- **Settings:** [[CSharpGeneratorSettings]]

The `CSharpGenerator` class generates C# DTO classes from a given JSON Schema (or Swagger/OpenAPI model schema): 

```cs
var schema = JsonSchema.FromType<Person>();
var settings = new CSharpGeneratorSettings();
var generator = new CSharpGenerator(schema, settings);
var code = generator.GenerateFile();
```

More information [about System.Text.Json support](https://github.com/RicoSuter/NJsonSchema/issues/1013).