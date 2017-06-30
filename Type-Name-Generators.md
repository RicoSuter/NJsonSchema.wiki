You can provide an implementation of [ITypeNameGenerator](https://github.com/NJsonSchema/NJsonSchema/blob/master/src/NJsonSchema/ITypeNameGenerator.cs) via the **[[CodeGeneratorSettingsBase]].TypeNameGenerator** setting to customize the class or interface name generation. 

Usage: 

```
public class MyTypeNameGenerator : ITypeNameGenerator
{
    ...
}

settings.TypeNameGenerator = new MyTypeNameGenerator();
```