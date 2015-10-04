The following forms are supported for game The Elder Scrolls: Skyrim.

Beside form type specific properties and methods the following properties and methods are available to every form type:
* `readonly uint FormId` - Form ID associated with this form
* `var AsGlob()` - Converts a form of unknown type to GLOB form.

### GLOB
GLOB forms represent Global Variables.

Glob properties:
* `string EditorId` - Editor ID associated with this form
* `char Type` - Type of the value
* `dynamic Value` - The value of this Game Setting

Supported `Type` values are `'s'` for `short` (`Int16`), `'l'` for `int` (`Int32`) and `'f'` for `float` (`Single`). When creating a new GLOB form `Type` has to be set before `Value` can be set.

`Value` should be set to a value of the correct type as specified by `Type`. The framework will try to convert the value if necessary to avoid run-time errors but large numbers may get truncated or precision may get lost if the type cannot contain such a value.

Note that the value is always saved as a `float` internally, meaning large numbers may loose some precision.