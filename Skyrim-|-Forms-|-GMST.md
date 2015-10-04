`GMST` forms represent Game Settings.

Properties:
* `string EditorId` - Editor ID associated with this form
* `dynamic Value` - The value of this Game Setting

The type of `Value` is inferred from the first letter of the Editor ID assigned to the form. For this reason it in necessary to assign `EditorId` property first so that the type is known when `Value` property is assigned.