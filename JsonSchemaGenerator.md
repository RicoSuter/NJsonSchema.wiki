- **Package:** NJsonSchema
- **Settings:** [[JsonSchemaGeneratorSettings]]

The `JsonSchemaGenerator` creates a [[JsonSchema4]] from a given C# type via reflection: 

```cs
var settings = new JsonSchemaGeneratorSettings();
var generator = new JsonSchemaGenerator(settings);
var schema = await generator.GenerateAsync<JsonSchema4>(typeof(Person));
```

The `JsonSchema4.FromTypeAsync()` method is a shortcut to use the `JsonSchemaGenerator`: 

```cs
var schema = await JsonSchema4.FromTypeAsync<Person>();
```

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
- C# XML Documentation

Sets the `description` field of the property. Wins over an existing XML documentation for the property. 

### Define required properties

- `System.ComponentModel.DataAnnotations.RequiredAttribute`

Adds the property to the list of required properties and defines the property as not nullable. 

- `Newtonsoft.Json.JsonPropertyAttribute`

Additionally the `NullValueHandling` property of the `JsonPropertyAttribute` defines whether the property is required (`AllowNull` or `Always`) or allows null (`AllowNull`). 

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

### Integer vs string enumerations

JSON Schema supports integer and string enumerations. In Json.NET, enums are serialized as integer by default. However you can mark a property with the `JsonConverterAttribute` so that it is serialized as string. NJsonSchema looks for these attributes and generates the enum JSON Schema respecting this attribute: 

```cs
// Only this property is serialized as string
[JsonConverter(typeof(StringEnumConverter))]
public Gender Gender { get; set; }

// Always serialized as string
[JsonConverter(typeof(StringEnumConverter))]
public enum Gender
{
    ...
}
```

Also see [[Enums]]

### Read-only property

- `System.ComponentModel.ReadOnlyAttribute`

Sets the `IsReadOnly` property on the [JsonSchema4] class and serializes to the `readonly` JSON Schema property (not serialized when `false`). 

**NotNullAttribute** and **CanBeNullAttribute**

Controls if a property can be null or is not nullable, the default behavior can be changed with the `DefaultReferenceTypeNullHandling` setting (default: Null). 

## Specially handled types

**System.Object** and **Newtonsoft.Json.Linq.JObject**

Handled as "any" type (JSON type 'Object' and `AllowAdditionalProperties = true`).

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
2. The class has an `DataContractAttribute` attribute and the property has no `DataMemberAttribute` and no `JsonPropertyAttribute`