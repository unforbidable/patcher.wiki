**Game Setting** forms inherit methods and properties from `Generic Form` (see [Objects](Objects)) and in addition have the following properties:
```C#
// Gets or sets the Editor ID associated with this form
string EditorId { get; set; }

// Gets or sets the value of this Game Setting
var Value { get; set; }
```
The type of `Value` is inferred from the first letter of the Editor ID assigned to the form. For this reason it in necessary to set `EditorId` property first so that the type is known when `Value` property is set.