GLOB (Global Variable)

Properties:
* `readonly uint FormId` - Form ID associated with this form
* `string EditorId` - Editor ID associated with this form
* `char Type` - Type of the value
* `dynamic Value` - The value of this Game Setting

Supported `Type` values are `'s'` for `short` (`Int16`), `'l'` for `int` (`Int32`) and `'f'` for `float` (`Single`). When creating a new GLOB form `Type` has to be set before `Value` can be set.

`Value` should be set a value of type specified in `Type`. The framework will try to convert incompatible type to avoid run-time errors but large numbers may get truncated and precision lost.

Note that the value is always saved as a `float` internally, meaning large numbers may loose some precision.