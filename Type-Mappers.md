- **Package:** NJsonSchema
- **Usage:** Attribute is processed by the [[JsonSchemaGenerator]]

Type mappers allow you to generate a custom JSON Schema for a given .NET type. 

## Primitive type mapper

**Example:** Set the JSON Schema type to `string` for the .NET type `NodaTime`: 

```csharp
var schema = JsonSchema4.FromType<Person>(new JsonSchemaGeneratorSettings
{
	TypeMappers =
	{
		new PrimitiveTypeMapper(typeof(NodaTime), s => s.Type = JsonObjectType.String)
	}
});
```
## Object type mapper

**Example:** Generate a custom object JSON Schema for the .NET type `MyType`: 

```csharp
var schema = JsonSchema4.FromType<Person>(new JsonSchemaGeneratorSettings
{
	TypeMappers =
	{
		new ObjectTypeMapper(typeof(MyType), new JsonSchema4
			{
				Type = JsonObjectType.Object,
				Properties =
				{
					{
						"Prop",
						new JsonProperty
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