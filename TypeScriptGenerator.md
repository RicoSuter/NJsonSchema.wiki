Package: **NJsonSchema.CodeGeneration**

The `CSharpGenerator` class generates TypeScript interfaces from a given JSON Schema: 

```cs
var schema = JsonSchema4.FromType<Person>();
var generator = new TypeScriptGenerator(schema);
var code = generator.GenerateFile();
```

## Settings

Class: [TypeScriptGeneratorSettings](https://github.com/NJsonSchema/NJsonSchema/blob/master/src/NJsonSchema.CodeGeneration/TypeScript/TypeScriptGeneratorSettings.cs)

- **TypeStyle:** Interface (default) | Class | KoObservableClass
- **GenerateReadOnlyKeywords** (default: true)
- **ClassMappings:** Defines class mappings to extend the generated TypeScript classes (same functionality as partial classes in C#)
- **AdditionalCode:** Specifies additional code which is appended to the generated class (used in conjunction with `ClassMappings`)

## Extended classes and extension code

Generated TypeScript classes can be extended with additional code via inheritance (same functionality as partial classes in C#). To do so, specify all classes to extend in the `ExtendedClasses` configuration. All these classes are generated with a `Base` postfix. Now the extended classes can be implemented in an additional file which will be appended to the generated code. This file or code can be specified using the `ExtendedCode` configuration. 

The sample extended classes: `Person,Car`

The sample `ExtendedCode` for the extended classes: 

	import generated = require("myclasses");

	class Person extends generated.PersonBase {
		get name() {
			return this.firstName + " " + this.lastName;
		}
	}
	
	class Car extends generated.CarBase {
			
	}
	
The `generated` import is automatically removed before the code is appended and all extended classes are automatically extended with the `export` keyword. 