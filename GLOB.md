**Global Variable** are forms that can be assigned a numeric value.

##### Properties

Name | Description
-----|------------
`FormId` | Gets the Form ID associated with this form.
`EditorId` | Gets or sets the Editor ID associated with this form.
`Type` | Gets or sets the [Types](Constants#types) of this **Global Variable**.
`Value` | Gets or sets the value of this **Global Variable**.
`IsConstant` | Indicates whether this **Global Variable** is a constant.

##### Methods

Name | Description
-----|------------
`Tag(string)` | Tags the form with the specified text.
`HasTag(string)` | Determines whether the form has been tagged with the specified text.

##### Remarks
Allowed [Types](Constants#types) for **Global Variables** are: `Types.Short`, `Types.Int` and `Types.Float`. When creating a new **Global Variable** form `Type` must be set before `Value` can be set.

`Value` should be set to a value of the correct type as specified by `Type`. The framework will try to convert the value if necessary to avoid run-time errors but large numbers may get truncated or precision may get lost if the type cannot contain such a value.

Changing a constant **Global Variable** value will result in a warning.

Note that the value is always saved as a `float` internally, meaning large numbers may loose some precision. (More at [uesp.net](http://www.uesp.net/wiki/Tes5Mod:Mod_File_Format/GLOB).)