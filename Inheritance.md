NJsonSchema supports inheritance for JSON Schema and C#/TypeScript code generation. For inheritance to work, the serialized JSON object must contain a discriminator field which identifies the actual subclass. To support this, your base class needs to add this field during serialization and select the correct type during deserialization. Also, the generated schema must specify this discriminator field so that the correct deserialization logic can be generated. In your source C# base classes where the schema is generated from and which are used for serialization, you need to add the `JsonInheritanceConverter` and `KnownTypeAttribute`s: 

TODO

The generated JSON Schema for this class looks like: 

TODO

From this JSON Schema you can now generate C# or TypeScript code which correctly processes the discriminator field (using the same converter in the generated C# class and a special `fromJS` method in TypeScript: 

TODO