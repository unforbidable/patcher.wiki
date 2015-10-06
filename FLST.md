**Form List** forms represent an arbitrary list of forms of any kind, not to be confused with forms providing leveled lists.

**Form List** forms inherit methods and properties from `Generic Form` (see [Objects](Objects)) and in addition have the following properties:
```C#
string EditorId { get; set; }  // Gets or sets Editor ID associated with this form
var Forms { get; set; }        // Gets or sets the collection of forms unspecified kind
```

Because the `Forms` property represents a `Generic Form Collection` (see [Collections](Common | Collections)) items retrieved from the the collection must be to cast each form into its specific type before their properties and methods can be accessed. The following example demonstrates how to iterate through the **Form List**  `SilverWeapons` and then print the name of each weapon in the console:
```C#
var silverWeaponsList = Forms.Find("SilverWeapons").AsFlst();
foreach (var form in silverWeaponsList.Forms)
{
  var armor = form.AsArmo();
  if (armor != null)
    Debug.Message("Silver weapon: " + armor.Name);
}
```
Following example does exactly the same but is more effective, because it iterates only items that are needed:
```C#
var silverWeaponsList = Forms.Find("SilverWeapons").AsFlst();
foreach (var armor in silverWeaponsList.Forms.AsArmo())
{
  Debug.Message("Silver weapon: " + armor.Name);
}
```

Method `AsFlst()` first turns `Generic Form` retrieved by `Forms.Find()` into a **Form List** form so that that its `Forms` property can be accessed. Then, method `AsArmo()` turns the `Generic Form Collection` of property `Forms` into an `Armor Collection` that contains only [Armor](ARMO) forms.