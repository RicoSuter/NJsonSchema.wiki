- **Package:** NJsonSchema.CodeGeneration
- **Type:** [NJsonSchema.CodeGeneration.TypeScript.TypeScriptGeneratorSettings](https://apimundo.com/organizations/nuget-org/nuget-feeds/public/packages/NJsonSchema.CodeGeneration.TypeScript/versions/latest?type=NJsonSchema.CodeGeneration.TypeScript.TypeScriptGeneratorSettings&namespace=NJsonSchema.CodeGeneration.TypeScript&assembly=netstandard-2.0) 
- **Settings for** [[TypeScriptGenerator]]
- **Inherits from** [[CodeGeneratorSettingsBase]]

[List of setting properties](https://apimundo.com/organizations/nuget-org/nuget-feeds/public/packages/NJsonSchema.CodeGeneration.TypeScript/versions/latest?type=NJsonSchema.CodeGeneration.TypeScript.TypeScriptGeneratorSettings&namespace=NJsonSchema.CodeGeneration.TypeScript&assembly=netstandard-2.0) 

**Properties:**

- **TypeScriptVersion** (default/minimum: 4.3): Specifies the target TypeScript version (controls whether to generate `readonly` keywords and additional typings for strict null-checks). 
- **TypeStyle:** 
    - `Interface`: Generates interfaces
    - `Class` (default): Generates classes (lower camel cased fields, correct date handling, default values, extendable)
    - `KoObservableClass`: Generates classes with KnockoutJS observable fields (same advantages as with the `Class` type style)
- **ClassTypes** (list of class/type names): The type names which always generate plain TypeScript classes (i.e. force a TypeStyle of `Class`)
- **MarkOptionalProperties**
- **ModuleName**
- **Namespace**
- **DateTimeType:** `Date`, `MomentJS` or `String`
- **ExtendedClasses:** Defines classes which are extendend in the generated TypeScript classes (same functionality as partial classes in C#). [More information...](https://github.com/NJsonSchema/NJsonSchema/wiki/TypeScriptGenerator#extended-classes-and-extension-code)
- **ExtensionCode:** Specifies additional code which is appended (used in conjunction with `ExtendedClasses`). Can be the TypeScript code or a file path to a TypeScript file, when used as parameter in [the NSwag command line](https://github.com/NSwag/NSwag/wiki/CommandLine)
- **NullValue** (Undefined|Null)
- **HandleReferences:** (default: false)
- **GenerateCloneMethod:** (default: false)
- **GenerateConstructorInterface:** (default: true, only applies for TypeStyle Class)