Type mappers allow you to generate a custom JSON Schema for a given .NET type. 

## Primitive type mapper

**Example:** Set the JSON Schema type to `string` for the .NET type `NodaTime`: 

```csharp
var schema = JsonSchema.FromType<Person>(new JsonSchemaGeneratorSettings
{
  TypeMappers =
  {
    new PrimitiveTypeMapper(typeof(NodaTime), s => s.Type = JsonObjectType.String)
  }
});
```

[NJsonSchema.Generation.TypeMappers.PrimitiveTypeMapper](https://apiverse.io/organizations/nuget-org/nuget-feeds/public/packages/NJsonSchema/versions/latest?type=NJsonSchema.Generation.TypeMappers.PrimitiveTypeMapper&namespace=NJsonSchema.Generation.TypeMappers&assembly=netstandard-2.0)

## Object type mapper

**Example:** Generate a custom object JSON Schema for the .NET type `MyType`: 

```csharp
var schema = JsonSchema.FromType<Person>(new JsonSchemaGeneratorSettings
{
  TypeMappers =
  {
    new ObjectTypeMapper(typeof(MyType), new JsonSchema
      {
        Type = JsonObjectType.Object,
        Properties =
        {
          {
            "Prop",
            new JsonSchemaProperty
            {
              IsRequired = true,
              Type = JsonObjectType.String
            }
          }
        }
      }
    )
  }
});
```

[NJsonSchema.Generation.TypeMappers.ObjectTypeMapper](https://apiverse.io/organizations/nuget-org/nuget-feeds/public/packages/NJsonSchema/versions/latest?type=NJsonSchema.Generation.TypeMappers.ObjectTypeMapper&namespace=NJsonSchema.Generation.TypeMappers&assembly=netstandard-2.0)