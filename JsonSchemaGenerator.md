- **Package:** NJsonSchema
- **Type:** [NJsonSchema.Generation.JsonSchemaGenerator](https://apiverse.io/organizations/nuget-org/nuget-feeds/public/packages/NJsonSchema/versions/latest?type=NJsonSchema.Generation.JsonSchemaGenerator&namespace=NJsonSchema.Generation&assembly=netstandard-2.0)
- **Settings:** [[JsonSchemaGeneratorSettings]]

The `JsonSchemaGenerator` creates a [[JsonSchema]] (or Swagger/OpenAPI model schema) from a given C# type via reflection and the Newtonsoft.Json contract resolver: 

```cs
var settings = new JsonSchemaGeneratorSettings();
var generator = new JsonSchemaGenerator(settings);
var schema = generator.Generate(typeof(Person));
```

The `JsonSchema.FromType()` method is a shortcut to use the `JsonSchemaGenerator`: 

```cs
var schema = JsonSchema.FromType<Person>();
```

To generate multiple types into the same schema, you have to reuse the schema resolver:

```cs
var settings = new JsonSchemaGeneratorSettings();

var schema = new JsonSchema(); // the schema to write into
var resolver = new JsonSchemaResolver(schema, settings); // used to add and retrieve schemas from the 'definitions'
var generator = new JsonSchemaGenerator(settings);

generator.Generate(schema, typeof(MyRootType), resolver); // generate root schema
generator.Generate(typeof(MyAdditionalType), resolver); // will be added to schema.Definitions
```

More information [about System.Text.Json support](https://github.com/RicoSuter/NJsonSchema/issues/1014).

## Provided NJsonSchema attributes

[List of all attributes](https://apiverse.io/organizations/nuget-org/nuget-feeds/public/packages/NJsonSchema/versions/latest?namespace=NJsonSchema.Annotations&assembly=netstandard-2.0&tab=types)

- [JsonSchemaAbstractAttribute](https://github.com/RicoSuter/NJsonSchema/blob/master/src/NJsonSchema/Annotations/JsonSchemaAbstractAttribute.cs): Controls/overrides how to generate the `x-abstract` property
- [JsonSchemaAttribute](https://github.com/RicoSuter/NJsonSchema/blob/master/src/NJsonSchema/Annotations/JsonSchemaAttribute.cs): Override the JSON Schema `type` and `format` for the given type
    - [JsonSchemaDateAttribute](https://github.com/RicoSuter/NJsonSchema/blob/master/src/NJsonSchema/Annotations/JsonSchemaDateAttribute.cs)
- [JsonSchemaExtensionDataAttribute](https://github.com/RicoSuter/NJsonSchema/blob/master/src/NJsonSchema/Annotations/JsonSchemaExtensionDataAttribute.cs): Adds additional properties to the given type's JSON Schema
- [JsonSchemaFlattenAttribute](https://github.com/RicoSuter/NJsonSchema/blob/master/src/NJsonSchema/Annotations/JsonSchemaFlattenAttribute.cs): Enables the `FlattenInheritanceHierachry` setting but for a specific type.
- [JsonSchemaIgnoreAttribute](https://github.com/RicoSuter/NJsonSchema/blob/master/src/NJsonSchema/Annotations/JsonSchemaIgnoreAttribute.cs): Ignores a type, property, etc. from being used for JSON Schema generation.
- [JsonSchemaPatternPropertiesAttribute](https://github.com/RicoSuter/NJsonSchema/blob/master/src/NJsonSchema/Annotations/JsonSchemaPatternPropertiesAttribute.cs): Defines the pattern properties and property type on a dictionary property.
- [JsonSchemaProcessorAttribute](https://github.com/RSuter/NJsonSchema/wiki/Schema-Processors#apply-a-processor-to-a-specific-type): Defines the [[schema processor|Schema Processors]] for a given class. 
- [JsonSchemaTypeAttribute](https://github.com/RicoSuter/NJsonSchema/blob/master/src/NJsonSchema/Annotations/JsonSchemaTypeAttribute.cs): Overrides the type of a class, property or parameter ([Swagger/OpenAPI](http://nswag.org)) with another type. 
- [MultipleOfAttribute](https://github.com/RicoSuter/NJsonSchema/blob/master/src/NJsonSchema/Annotations/MultipleOfAttribute.cs)
- [CanBeNullAttribute](https://github.com/RicoSuter/NJsonSchema/blob/master/src/NJsonSchema/Annotations/CanBeNullAttribute.cs)
- [NotNullAttribute](https://github.com/RicoSuter/NJsonSchema/blob/master/src/NJsonSchema/Annotations/NotNullAttribute.cs)

## System.Text.Json vs Newtonsoft.Json

By default the `JsonSchemaGenerator` uses the Newtonsoft.Json library rules to generate JSON Schemas. In order to use System.Text.Json rules you just have to set `SerializerSettings` (Newtonsoft) to `null` in the `JsonSchemaGeneratorSettings` object and provide a System.Text.Json options object in `SerializerOptions` instead.

## Supported C# attributes/annotations

### The property name

- `Newtonsoft.Json.JsonPropertyAttribute`
- `System.Runtime.Serialization.DataMemberAttribute`

One of the attributes define the name of the property (`JsonPropertyAttribute` wins). 

### The property title

- `System.ComponentModel.DataAnnotations.DisplayAttribute` (`Name` property)

The `Name` of the `DisplayAttribute` attribute is used as property `title`. 

### The property description

- `System.ComponentModel.DescriptionAttribute`
- `System.ComponentModel.DataAnnotations.DisplayAttribute` (`Description` property)
- The `summary` tag of the [XML Documentation](https://github.com/RicoSuter/NJsonSchema/wiki/XML-Documentation)

Sets the `description` field of the property. Wins over an existing XML documentation for the property. 

### Example objects

See [Define examples](https://github.com/RicoSuter/NJsonSchema/wiki/XML-Documentation#define-examples)

### Define required properties

- [`System.ComponentModel.DataAnnotations.RequiredAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.requiredattribute)

Adds the property to the list of required properties and defines the property as not nullable. 

- [`Newtonsoft.Json.JsonPropertyAttribute`](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_JsonPropertyAttribute.htm)

Additionally the `NullValueHandling` property of the `JsonPropertyAttribute` defines whether the property is required (`AllowNull` or `Always`) or allows null (`AllowNull`). 

- [`[System.Runtime.Serialization.DataMember(IsRequired = true)]`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute)

Sets the property to required (must be defined) but does not change nullability, i.e. a reference type is still nullable. Use an additional `[Required]` attribute to make the property not nullable.

### The property validation pattern/regex

- `System.ComponentModel.DataAnnotations.RegularExpressionAttribute`

Sets the `pattern` regex validation field for the property. 

### The number minimum and maximum values

- `System.ComponentModel.DataAnnotations.RangeAttribute`

Sets the `minimum` and `maximum` validation fields of the property. 

### The string minLength and maxLength values

- `System.ComponentModel.DataAnnotations.MinLengthAttribute`
- `System.ComponentModel.DataAnnotations.MaxLengthAttribute`

The property must be a string. 

**The array minItems and maxItems values**

- `System.ComponentModel.DataAnnotations.MinLengthAttribute`
- `System.ComponentModel.DataAnnotations.MaxLengthAttribute`

The property must be an array. 

### Define default values

The default value of a propery can be defined using the `DefaultValueAttribute`. This sets the `default` property of the JSON Schema and is then used in the generated DTOs while initializing the objects. 

- `System.ComponentModel.DataAnnotations.DefaultValueAttribute`

### Define known types to include in generation

- `System.Runtime.Serialization.KnownTypeAttribute`

It is also possible to define a static method which returns known types (see PR [#292](https://github.com/RSuter/NJsonSchema/pull/292))

Also see [[Inheritance]].

### Integer vs string enumerations

See [[Enums]]

### Read-only property

- `System.ComponentModel.ReadOnlyAttribute`

Sets the `IsReadOnly` property on the [JsonSchema] class and serializes to the `readonly` JSON Schema property (not serialized when `false`). 

**NotNullAttribute** and **CanBeNullAttribute**

Controls if a property can be null or is not nullable, the default behavior can be changed with the `DefaultReferenceTypeNullHandling` setting (default: Null). 

## Specially handled types

**System.Object**, **Newtonsoft.Json.Linq.JObject** and **ExpandoObject**

Handled as "any" type (JSON type 'Object' and `AllowAdditionalProperties = true`), results in a dictionary.

**Newtonsoft.Json.Linq.JArray**

Handled as "any" array type

**System.Exception**

Only the properties "InnerException", "Message", "Source", "StackTrace" are generated. 

**System.Type**

Handled as "string" (default behavior of Json.NET). 

## Custom type and format for class

Use the `JsonSchemaAttribute` to fully change the `type` and `format` attributes of the JSON Schema for a C# class: 

```cs
[JsonSchema(JsonObjectType.String, Format = "point")]
public class Point
{
    public decimal X { get; set; }

    public decimal Y { get; set; }
}

public class AnnotationClass
{
    public Point Point { get; set; }
}
```

(You should also [implement a custom class serializer](http://blog.maskalik.com/asp-net/json-net-implement-custom-serialization/) for the `Point` class to reflect the type and format)

The JSON Schema: 

```json
{
  "$schema": "http://json-schema.org/draft-04/schema#", 
  "typeName": "AnnotationClass",
  "additionalProperties": false,
  "type": "object",
  "properties": {
    "Point": {
      "type": [
        "null",
        "string"
      ],
      "format": "point"
    }
  }
}
```

## Ignored properties

A property is ignored when either

1. The property is marked with the `JsonIgnoreAttribute` property
2. The class has a `DataContractAttribute` attribute and the property has no `DataMemberAttribute` and no `JsonPropertyAttribute`
3. It is excluded with the Newtonsoft.Json serializer contract