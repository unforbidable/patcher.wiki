**Game Setting** forms have the following properties:
```C#
// Gets the Form ID associated with this form.
uint FormId { get; }

// Gets or sets the Editor ID associated with this form.
string EditorId { get; set; }

// Tags the form with the specified text.
void Tag(string text)

// Checks whether the form has been tagged with the specified text.
bool HasTag(string text)

// Gets or sets the value of this Game Setting.
var Value { get; set; }
```
The type of `Value` is inferred from the first letter of the Editor ID assigned to the form. For this reason when creating a new **Game Setting** form it in necessary to set `EditorId` property first (with the proper first letter) so that the type is known when `Value` property is set.

`Value` should be set to a value of the correct type as specified by `Type`. The framework will try to convert the value if necessary to avoid run-time errors but large numbers may get truncated or precision may get lost if the type cannot contain such a value.