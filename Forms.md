The following is the complete list of forms supported by the tool. See the respective column to see whether a form is supported for a specific game.

Follow the links to learn more about what methods and properties each form provides and other details.

Name            | Type   | Cast *     | Filter **  | Skyrim      | Notes
:---------------|:-------|:----------:|:----------:|:-----------:|:------
Form List       | `FLST` | `AsFlst()` | `OfFlst()` | [YES](FLST) | 
Global Variable | `GLOB` | `AsGlob()` | `OfGlob()` | [YES](GLOB) |
Game Setting    | `GMST` | `AsGmst()` | `OfGmst()` | [YES](GMST) |
Keyword         | `KYWD` | `AsKywd()` | `OfKywd()` | [YES](KYWD) |

Method in column **Cast** (*) can be used to cast a `Generic Form` (see [Objects](Objects)) into the respective form (so that its methods and properties can be accessed) and will return `null` if the `Generic Form` is not actually the requested kind of form.

Method in column **Filter** (**) can be used to create the respective specific form collection from a `Generic Form Collection` (see [Collections](Collections)) that will contain only forms of the specific kind. The result can be an empty collection in case the `Generic Form Collection` contained no forms of the specific kind.