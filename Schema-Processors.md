With a schema processor, you can modify each generated schema after it has been generated. 

## Apply a processor to all schemas

Just implement the `ISchemaProcessor` and add an instance of the processor to the `SchemaProcessors` list of the `JsonSchemaGeneratorSettings`.

```csharp
public class MySchemaProcessor : ISchemaProcessor
{
    public Task ProcessAsync(SchemaProcessorContext context)
    {
        ...
    }
}

settings.SchemaProcessors.Add(new MySchemaProcessor());
```

## Apply a processor to a specific type

```csharp
[JsonSchemaProcessor(typeof(MySchemaProcessor))]
public class MyType
{
    ...
}
```

TODO: Add sample from here: https://github.com/RSuter/NSwag/wiki/Document-Processors-and-Operation-Processors#sample-add-additional-types-from-an-assembly