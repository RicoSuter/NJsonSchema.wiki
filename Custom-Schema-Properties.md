- **Package:** NJsonSchema.Annotations
- **Usages:** The attribute is processed by the [[JsonSchemaGenerator]]

With the [`JsonSchemaExtensionDataAttribute`](https://github.com/NJsonSchema/NJsonSchema/blob/master/src/NJsonSchema/Annotations/JsonSchemaExtensionDataAttribute.cs) attribute, you can add custom properties to the generated JSON Schema. Keep in mind that JSON Schema only allows `x-`-prefixed property names. 

The attribute can be used on properties and classes: 

```csharp
[JsonSchemaExtensionData("x-ui-color", "blue")]
public class Person
{
    [JsonSchemaExtensionData("x-ui-multiline", "true")]
    public string Description { get; set;}
}
```

