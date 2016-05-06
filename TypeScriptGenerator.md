Package: **NJsonSchema.CodeGeneration**

The `CSharpGenerator` class generates TypeScript interfaces from a given JSON Schema: 

```cs
var schema = JsonSchema4.FromType<Person>();
var generator = new TypeScriptGenerator(schema);
var code = generator.GenerateFile();
```

## Settings

[TypeScriptGeneratorSettings.cs](https://github.com/NJsonSchema/NJsonSchema/blob/master/src/NJsonSchema.CodeGeneration/TypeScript/TypeScriptGeneratorSettings.cs)