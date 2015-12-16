TODO

## Supported attributes

`Newtonsoft.Json.JsonPropertyAttribute`
`System.Runtime.Serialization.DataMemberAttribute`

One of the attributes define the name of the property (`JsonPropertyAttribute` wins). 

`System.ComponentModel.DataAnnotations.RequiredAttribute`

Adds the property to the list of required properties. 

`System.ComponentModel.DataAnnotations.RegularExpressionAttribute`

Sets the `pattern` regex validation field for the property. 

`System.ComponentModel.DataAnnotations.RangeAttribute`

Sets the `minimum` and `maximum` validation fields of the property. 

`System.ComponentModel.DescriptionAttribute`

Sets the `description` field of the property. Wins over an existing XML documentation for the property. 

## Specially handled types

**Exception:**

Only the properties "InnerException", "Message", "Source", "StackTrace" are generated. 

**object and JObject:**

Handled as any type (JSON type 'Object' and `AllowAdditionalProperties = true`).