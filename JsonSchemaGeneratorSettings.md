- **Package:** NJsonSchema
- **Type:** [NJsonSchema.Generation.JsonSchemaGeneratorSettings](https://apiverse.io/organizations/nuget-org/nuget-feeds/public/packages/NJsonSchema/versions/latest?type=NJsonSchema.Generation.JsonSchemaGeneratorSettings&namespace=NJsonSchema.Generation&assembly=netstandard-2.0)
- **Settings for:** [[JsonSchemaGenerator]]

Settings for the [[JsonSchemaGenerator]]. 

**Properties:** 

JSON shape:

- **SerializerSettings**
- **ExcludedTypeNames** 
- **IgnoreObsoleteProperties** 
- **GenerateEnumMappingDescription**

Type handling

- **DefaultReferenceTypeNullHandling**
- **DefaultDictionaryValueReferenceTypeNullHandling**
* **GenerateKnownTypes:** Specifies whether to generate schemas for types in `KnownTypeAttribute` attributes. 
* **FlattenInheritanceHierarchy:** Value indicating whether to flatten the inheritance hierarchy instead of using `allOf` to describe inheritance (default: false).
- **GenerateAbstractProperties**

Transformations

- **TypeMappers**
- **SchemaProcessors**
- **TypeNameGenerator** 
- **SchemaNameGenerator** 

Schema features

- **GenerateXmlObjects** 
- [GenerateExamples](https://github.com/RicoSuter/NJsonSchema/wiki/XML-Documentation#define-examples)
- **GenerateCustomNullableProperties** 
- **AlwaysAllowAdditionalObjectProperties** 

Internal

- **ReflectionService**
- **SchemaType** (used in NSwag)
- **AllowReferencesWithProperties**

Obsolete (should be controlled with the SerializerSettings property)

- **ContractResolver**
- **DefaultEnumHandling:** The default enum handling (default: Integer).
- **DefaultPropertyNameHandling:** The default property name handling: 
    * **Default:** Generates property name using reflection (respecting the `JsonPropertyAttribute` and `DataMemberAttribute`). 
    * **CamelCase:** Generates lower camel cased property names using [CamelCasePropertyNamesContractResolver](http://www.newtonsoft.com/json/help/html/t_newtonsoft_json_serialization_camelcasepropertynamescontractresolver.htm). 
