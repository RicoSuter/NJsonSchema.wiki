Package: **NJsonSchema.CodeGeneration**

The `CSharpGenerator` class generates TypeScript interfaces from a given JSON Schema: 

```cs
var schema = JsonSchema4.FromType<Person>();
var generator = new TypeScriptGenerator(schema);
var code = generator.GenerateFile();
```

## Settings

Class: [TypeScriptGeneratorSettings](https://github.com/NJsonSchema/NJsonSchema/blob/master/src/NJsonSchema.CodeGeneration/TypeScript/TypeScriptGeneratorSettings.cs)

- **TypeStyle:** 
    - `Interface` (default): Generates interfaces
    - `Class`: Generates classes (lower camel cased fields, correct date handling, default values, extendable)
    - `KoObservableClass`: Generates classes with KnockoutJS observable fields (same advantages as with the `Class` type style)
- **GenerateReadOnlyKeywords** (default: true)
- **ClassTypes** (list of class/type names): The type names which always generate plain TypeScript classes (i.e. force a TypeStyle of `Class`)
- **ExtendedClasses:** Defines classes which are extendend in the generated TypeScript classes (same functionality as partial classes in C#)
- **ExtensionCode:** Specifies additional code which is appended (used in conjunction with `ExtendedClasses`). Can be the TypeScript code or a file path to a TypeScript file, when used as parameter in [the NSwag command line](https://github.com/NSwag/NSwag/wiki/CommandLine)

## Extended classes and extension code

Generated TypeScript classes can be extended with additional code via inheritance (same functionality as partial classes in C#). To do so, specify all classes to extend in the `ExtendedClasses` configuration. All these classes are generated with a `Base` postfix. Now the extended classes can be implemented in an additional file which will be appended to the generated code. This file or code can be specified using the `ExtendedCode` configuration. 

The sample extended classes `ExtendedClasses`: `Person,Car`

The sample `ExtensionCode` for the extended classes: 

	import generated = require("myclasses");

	class Person extends generated.PersonBase {
		get name() {
			return this.firstName + " " + this.lastName;
		}
	}
	
	class Car extends generated.CarBase {
			
	}
	
The `generated` import is automatically removed before the code is appended and all extended classes are automatically extended with the `export` keyword. 

**Important:** Only classes which are defined in `ExtendedClasses` are inserted into the generated code (after each base class). Code which does not represent a class gets appended at the end of the file. Imports (except the `generated` import which is removed) are inserted at the beginning of the generated code. 