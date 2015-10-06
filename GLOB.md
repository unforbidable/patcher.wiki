**Global Variable** forms represent Global Variables.

**Global Variable** forms inherit methods and properties from `Generic Form` (see [Objects](Objects)) and in addition have the following properties:
```C#
// Gets or sets the Editor ID associated with this form
string EditorId { get; set; }

// Gets or sets the type of the value
char Type { get; set; }

// Gets or sets the value
var Value { get; set; }
```
Supported `Type` values are `'s'` for `short` (`Int16`), `'l'` for `int` (`Int32`) and `'f'` for `float` (`Single`). When creating a new **Global Variable** form `Type` must be set before `Value` can be set.

`Value` should be set to a value of the correct type as specified by `Type`. The framework will try to convert the value if necessary to avoid run-time errors but large numbers may get truncated or precision may get lost if the type cannot contain such a value.

Note that the value is always saved as a `float` internally, meaning large numbers may loose some precision.