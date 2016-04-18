Package: **NJsonSchema.CodeGeneration**

The `CSharpGenerator` class generates C# DTO classes from a given JSON Schema: 

```cs
var schema = JsonSchema4.FromType<Person>();
var settings = new CSharpGeneratorSettings();
var generator = new CSharpGenerator(schema, settings);
var code = generator.GenerateFile();
```

## Settings

The settings can be provided via an instance of `CSharpGeneratorSettings`. 

More information: [CSharpGeneratorSettings.cs](https://github.com/NJsonSchema/NJsonSchema/blob/master/src/NJsonSchema.CodeGeneration/CSharp/CSharpGeneratorSettings.cs)
