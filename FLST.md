**Form List** forms represent lists of forms.

##### Properties

Name | Description
-----|------------
`FormId` | Gets the Form ID associated with this form.
`EditorId` | Gets or sets the Editor ID associated with this form.
`Items` | Gets or sets the collection of forms of unspecified kind associated with this **Form List**.

##### Methods

Name | Description
-----|------------
`Tag(string)` | Tags the form with the specified text.
`HasTag(string)` | Determines whether the form has been tagged with the specified text.

##### Remarks

Because the `Items` property represents a [Generic Form Collection](Collections#generic-form-collection) items retrieved from the the collection must be to cast each form into its specific type before their properties and methods can be accessed. The following example demonstrates how to iterate through the **Form List**  `SilverWeapons` and then print the name of each weapon in the console:
```C#
var silverWeaponsList = Forms.Find("SilverWeapons").AsFlst();
foreach (var form in silverWeaponsList.Items)
{
  var armor = form.AsArmo();
  if (armor != null)
    Debug.Message("Silver weapon: " + armor.Name);
}
```
Following example does exactly the same but is more effective, because it iterates only items that are needed:
```C#
var silverWeaponsList = Forms.Find("SilverWeapons").AsFlst();
foreach (var armor in silverWeaponsList.Items.OfArmo())
{
  Debug.Message("Silver weapon: " + armor.Name);
}
```

Method `AsFlst()` first turns the generic [Form](Forms) retrieved by `Forms.Find()` into a **Form List** form so that that its `Items` property can be accessed. Then, method `OfArmo()` turns the [Generic Form Collection](Collections#generic-form-collection) from property `Items` into an [Armor](ARMO) [Form Collection](Collections#specific-form-collections) that contains only [Armor](ARMO) forms.