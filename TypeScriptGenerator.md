Package: **NJsonSchema.CodeGeneration**

The `CSharpGenerator` class generates TypeScript interfaces from a given JSON Schema: 

```cs
var schema = JsonSchema4.FromType<Person>();
var generator = new TypeScriptGenerator(schema);
var code = generator.GenerateFile();
```

## Settings

- **TypeStyle:** Interface (default) | Class | KoObservableClass
- **GenerateReadOnlyKeywords** (default: true)
- **ClassMappings:** Defines class mappings to extend the generated TypeScript classes (same functionality as partial classes in C#)
- **AdditionalCode:** Specifies additional code which is appended to the generated class (used in conjunction with `ClassMappings`)

More information: [TypeScriptGeneratorSettings.cs](https://github.com/NJsonSchema/NJsonSchema/blob/master/src/NJsonSchema.CodeGeneration/TypeScript/TypeScriptGeneratorSettings.cs)

## Class mappings and additional code

Generated TypeScript classes can be extended with class mappings (same functionality as partial classes in C#). A class mapping generates a module import and all instantiations of the class are replaced with the target class. A configuration may look like this: 

	[
		{
			"Class": "Person",
			"TargetClass": "MyPerson"
		},
		{
			"Class": "Car",
			"TargetClass": "MyCar"
		}
	]
	
Now both the classes can be implemented in an additional file which must be appended to the generated code using the `AdditionalCode` configuration: 

	import generated = require("myclasses");

	export class MyPerson extends generated.Person {
		get name() {
			return this.firstName + " " + this.lastName;
		}
	}
	
	export class MyCar extends generated.Car {
			
	}
	
The `generated` import is automatically removed before the code is appended. 