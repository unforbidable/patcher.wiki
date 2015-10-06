### Generic Form
`Generic Form` serves as the base for all [forms](Forms) and provides the following methods and properties:
```C#
// Gets the Form ID associated with this form.
uint FormId { get; }

// Tags the form with the specified text.
void Tag(string text);

// Checks whether the form has been tagged with the specified text.
bool HasTag(string text);
```

When a variable or property is a `Generic Form` it means than the variable or property is a form of unknown kind and only the properties and methods above are available. In order to access all properties of the form the property or value must to be cast using the appropriate method. While these methods are provided by `Generic Form` they are not listed here, instead they can be found in the appropriate row in the table of [forms](Forms).

`Generic Forms` can be retrieved from the [helper](Helpers) function `Forms.Find()` or by iterating a `Generic Form Collection` (see [collections](Collections)) such as the collection of forms associated with a [Form List](FLST) form.
