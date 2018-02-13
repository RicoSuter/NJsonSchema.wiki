The enums in JSON Schema are only used to validate JSON data. This is why you can only define the enum values but not their names. NJsonSchema adds the `x-enumNames` property to the schema so that the enum value names are also available to the consumer. These names are required to generate meaningful code (CSharp or TypeScript). 

Also see [Integer vs String enumerations](https://github.com/RSuter/NJsonSchema/wiki/JsonSchemaGenerator#integer-vs-string-enumerations)

## Globally enable string enum serialization in ASP.NET Core

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc()
        .AddJsonOptions(options => 
            options.SerializerSettings.Converters.Add(new StringEnumConverter()));
```