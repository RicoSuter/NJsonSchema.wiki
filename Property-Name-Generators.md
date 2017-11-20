TBD.

## Usage

```csharp
var settings = new CSharpGeneratorSettings();
settings.PropertyNameGenerator = new MyPropertyNameGenerator();

public class MyPropertyNameGenerator : IPropertyNameGenerator
{
    public string Generate(JsonProperty property)
    {
        ...
    }
}
```