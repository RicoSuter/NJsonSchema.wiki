(this is experimental)

Location: 

- [TypeScript templates](https://github.com/RSuter/NJsonSchema/tree/master/src/NJsonSchema.CodeGeneration.TypeScript/Templates/Liquid)
- [CSharp templates](https://github.com/RSuter/NJsonSchema/tree/master/src/NJsonSchema.CodeGeneration.CSharp/Templates/Liquid)

Template types:

- Extension points (i.e. empty templates): Can be safely overwritten
- Other templates (i.e. templates with content): Should be only overwritten for bugfixing (please provide a PR)

Tags: 

- `{% template Foo.Bar %}`

Filters: 

- `{{ foo | tab: 3 }}`
- `{{ bar | CSharpDocs }}`

## Visual Studio

DotLiquid templates

TextMate 

copy to `%USERPROFILE%\.vs\Extensions\`

https://github.com/Shopify/liquid-tmbundle

rename to liquid.plist
