The following forms are supported for game The Elder Scrolls: Skyrim.

Beside form type specific properties and methods the following properties and methods are available to every form type:
* `readonly uint FormId` - Form ID associated with this form.
* `var As*()` - Cast a form of unknown type to a specific form. Method will return `null` if the actual type of the unknown form is not the same as the requested type.

`*` stands for a 4-letter form type name with the first letter capitalized, such as `AsGlob()` which will try to cast a given form as a `GLOB`.

Specific forms:
* [FLST](Skyrim | Forms | FLST) - Form List
* [GLOB](Skyrim | Forms | GLOB) - Global Variable
* [GMST](Skyrim | Forms | GMST) - Game Setting
* [KYWD](Skyrim | Forms | KYWD) - Keyword
