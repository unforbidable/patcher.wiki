The following forms are supported for game The Elder Scrolls: Skyrim.

Beside form type specific properties and methods the following properties and methods are available to every form type:
* `readonly uint FormId` - Form ID associated with this form.
* `var As*()` - Tries to cast a form of generic type to a specific form type. Method will return `null` if the actual type of the form is not the same as the requested type.

`*` stands for a 4-letter form type name with the first letter capitalized, such as `AsGlob()` which will try to cast a given form as a `GLOB`.

Supported form types:
* [FLST](Skyrim | Forms | FLST) - Form List
* [GLOB](Skyrim | Forms | GLOB) - Global Variable
* [GMST](Skyrim | Forms | GMST) - Game Setting
* [KYWD](Skyrim | Forms | KYWD) - Keyword
