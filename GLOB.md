**Global Variable** forms have the following properties:
```C#
// Gets the Form ID associated with this form.
uint FormId { get; }

// Gets or sets the Editor ID associated with this form.
string EditorId { get; set; }

// Tags the form with the specified text.
void Tag(string text)

// Checks whether the form has been tagged with the specified text.
bool HasTag(string text)

// Gets or sets the type of the value.
char Type { get; set; }

// Gets or sets the value of this Global Variable.
var Value { get; set; }

// Indicates whether the Global Variable is a constant.
// Since: 1.1.0
bool IsConstant { get; set; }
```
Supported `Type` values are `'s'` for `short`, `'l'` for `int` and `'f'` for `float`. When creating a new **Global Variable** form `Type` must be set before `Value` can be set.

`Value` should be set to a value of the correct type as specified by `Type`. The framework will try to convert the value if necessary to avoid run-time errors but large numbers may get truncated or precision may get lost if the type cannot contain such a value.

Changing a constant **Global Variable** value will result in a warning.

Note that the value is always saved as a `float` internally, meaning large numbers may loose some precision. (More at [uesp.net](http://www.uesp.net/wiki/Tes5Mod:Mod_File_Format/GLOB).)