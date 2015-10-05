The following forms are supported for game The Elder Scrolls: Skyrim.

Beside specific form type properties and methods the following properties and methods are available to every form type, including generic type forms:
* `readonly uint FormId` - Form ID associated with this form.
* `void Tag(string tag)` - [Tag](Rules | Coding | Tags) the form with a text `tag`.
* `bool HasTag(string tag)` - Check whether the form has been [tagged](Rules | Coding | Tags) with text `tag`.
* `var As*()` - Tries to cast a form of generic type to a specific form type. Method will return `null` if the actual type of the form is not the same as the requested type.

`*` stands for a 4-letter form type name with the first letter capitalized, such as `AsGlob()` which will try to cast a generic form to a `GLOB` from.

Forms of generic type are retrieved by the [helper](Rules | Coding | Helpers) function `Forms.Find()` and by iterating a `list` of generic forms, such as list of forms associated with a Form List form (`FLST`).

Supported form types:
* [FLST](Skyrim | Forms | FLST) - Form List
* [GLOB](Skyrim | Forms | GLOB) - Global Variable
* [GMST](Skyrim | Forms | GMST) - Game Setting
* [KYWD](Skyrim | Forms | KYWD) - Keyword
