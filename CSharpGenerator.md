- **Package:** NJsonSchema.CodeGeneration
- **Settings:** [[CSharpGeneratorSettings]]

The `CSharpGenerator` class generates C# DTO classes from a given JSON Schema: 

```cs
var schema = JsonSchema4.FromType<Person>();
var settings = new CSharpGeneratorSettings();
var generator = new CSharpGenerator(schema, settings);
var code = generator.GenerateFile();
```