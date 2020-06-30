- **Package:** NJsonSchema.Annotations
- **Usages:** The attribute is processed by the [[JsonSchemaGenerator]]

With the [JsonSchemaExtensionDataAttribute](https://apiverse.io/organizations/nuget-org/nuget-feeds/public/packages/NJsonSchema/versions/latest?type=NJsonSchema.Annotations.JsonSchemaExtensionDataAttribute&namespace=NJsonSchema.Annotations&assembly=netstandard-2.0&tab=types) attribute, you can add custom properties to the generated JSON Schema. Keep in mind that JSON Schema only allows `x-`-prefixed property names. 

The attribute can be used on properties and classes: 

```csharp
[JsonSchemaExtensionData("x-ui-color", "blue")]
public class Person
{
    [JsonSchemaExtensionData("x-ui-multiline", "true")]
    public string Description { get; set;}
}
```

