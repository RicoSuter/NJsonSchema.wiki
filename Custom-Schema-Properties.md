- **Package:** NJsonSchema.Annotations
- **Usages:** The attribute is processed by the [[JsonSchemaGenerator]]

You can add custom properties to the JSON Schema with the [`JsonSchemaExtensionDataAttribute`](https://github.com/NJsonSchema/NJsonSchema/blob/master/src/NJsonSchema/Annotations/JsonSchemaExtensionDataAttribute.cs) attribute. Keep in mind that JSON Schema only allows `x-`-prefixed property names. 

The attribute can be used on properties and classes: 

```csharp
[JsonSchemaExtensionData("x-ui-color", "blue")]
public class Person
{
    [JsonSchemaExtensionData("x-ui-multiline", "true")]
    public string Description { get; set;}
}
```

