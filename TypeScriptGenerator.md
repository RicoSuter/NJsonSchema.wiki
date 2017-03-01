- **Package:** NJsonSchema.CodeGeneration
- **Settings:** [[TypeScriptGeneratorSettings]]

The `CSharpGenerator` class generates TypeScript interfaces from a given JSON Schema: 

```cs
var schema = JsonSchema4.FromType<Person>();
var generator = new TypeScriptGenerator(schema);
var code = generator.GenerateFile();
```

## Extended classes and extension code

Generated TypeScript classes can be extended with additional code via inheritance (same functionality as partial classes in C#). To do so, specify all classes to extend in the `ExtendedClasses` setting. All these classes are generated with a `Base` postfix. Now the extended classes can be implemented in an additional file which will be appended to the generated code. This file or code can be specified using the `ExtendedCode` setting. 

The sample extended classes `ExtendedClasses`: `Person,Car`

The sample `ExtensionCode` for the extended classes: 

	import generated = require("serviceClient");
	// import generated from './serviceClient'; // also allowed
	// import * as generated from './serviceClient'; // also allowed

	class Person extends generated.PersonBase {
		get name() {
			return this.firstName + " " + this.lastName;
		}
	}
	
	class Car extends generated.CarBase {
			
	}

**Important:** Classes which are defined as `ExtendedClasses` are inserted after their generated base class and the class is automatically decorated with the `export` keyword. The rest of the code gets appended at the end of the file. Imports (except the `generated` import which is removed) and references (i.e. `/// <reference path="..." />`) are inserted at the beginning of the generated code. 

An import can be filtered out in the generated code with the `// ignore` comment: 

    import { RequestOptionsArgs } from '@angular/http'; // ignore