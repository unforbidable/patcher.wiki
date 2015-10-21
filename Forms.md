### Supported Forms
The following is the complete list of forms supported by the tool. See the respective column that indicates whether a form is supported for a specific game.

Follow the links to learn more about which methods and properties each form provides and other details.

Kind   |  Name           | Cast       | Filter     | Skyrim      | Since
:------|:----------------|:----------:|:----------:|:-----------:|:------
`ALCH` | Potion          | `AsAlch()` | `OfAlch()` | [Yes](ALCH#skyrim) | 1.3.0
`ARMO` | Armor           | `AsArmo()` | `OfArmo()` | [Yes](ARMO#skyrim) | 1.1.0
`COBJ` | Constructible Object |  `AsCobj()` | `OfCobj()` | [Yes](COBJ#skyrim) | 1.2.0
`FLST` | Form List       | `AsFlst()` | `OfFlst()` | [Yes](FLST#skyrim) | 1.0.0
`GLOB` | Global Variable | `AsGlob()` | `OfGlob()` | [Yes](GLOB#skyrim) | 1.0.0
`GMST` | Game Setting    | `AsGmst()` | `OfGmst()` | [Yes](GMST#skyrim) | 1.0.0
`KYWD` | Keyword         | `AsKywd()` | `OfKywd()` | [Yes](KYWD#skyrim) | 1.0.0

Method in column **Cast** can be used to cast a `Generic Form` (see below) into the respective form (so that its methods and properties can be accessed) and will return `null` if the `Generic Form` is not actually the requested kind of form.

Method in column **Filter** can be used to create the respective specific form collection from a `Generic Form Collection` (see [Collections](Collections#generic-form-collection)) that will contain only forms of the specific kind. The result can be an empty collection in case the `Generic Form Collection` contained no forms of the specific kind.

### Unsupported Forms
Unsupported forms differ from supported forms in that they cannot be overridden, copied or created and their properties other than `FormId` and `EditorId` are not available - they will be treated as a `Generic Form` that cannot be cast to a specific kind of form. 

They can still be retrieved by methods such as `Forms.Find()` and `Forms.FindAll()` and assigned to properties of supported forms as a reference, or added to form collections.

### Unresolved Forms
Unresolved forms are treated much like unsupported forms except they have only the property `FormId`.

Unresolved forms come about from references to forms that do not exist, or because the tool will deliberately skip these forms while loading plugin.

Saving plugin that reference unresolved forms will produce a warning, but will work as intended as long as the form really exists.

### Generic Form
`Generic Form` serves as the base for all [forms](Forms).

##### Properties

Name | Description
-----|------------
`FormId` | Gets the Form ID associated with this form.
`EditorId` | Gets or sets the Editor ID associated with this form.

##### Methods

Name | Description
-----|------------
`Tag(string)` | Tags the form with the specified text.
`HasTag(string)` | Checks whether the form has been tagged with the specified text.

##### Remarks
When a variable or property is a `Generic Form` it means than the variable or property is a form of unknown kind and only the properties and methods above are available. In order to access all properties of the form the property or value must to be cast using the appropriate method, the name of which can be found in the appropriate row in the table of [forms](Forms).

`Generic Forms` can be retrieved from the [helper](Helpers) method `Forms.Find()` or by iterating a `Generic Form Collection` (see [collections](Collections)) such as the collection of forms associated with a [Form List](FLST) form.