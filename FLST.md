**Form List** forms have the following properties:
```C#
// Gets the Form ID associated with this form.
uint FormId { get; }

// Gets or sets the Editor ID associated with this form.
string EditorId { get; set; }

// Tags the form with the specified text.
void Tag(string text)

// Checks whether the form has been tagged with the specified text.
bool HasTag(string text)

// Gets or sets the collection of forms of unspecified kind.
var Items { get; set; }
```
Because the `Items` property represents a `Generic Form Collection` (see [Collections](Common | Collections)) items retrieved from the the collection must be to cast each form into its specific type before their properties and methods can be accessed. The following example demonstrates how to iterate through the **Form List**  `SilverWeapons` and then print the name of each weapon in the console:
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

Method `AsFlst()` first turns `Generic Form` retrieved by `Forms.Find()` into a **Form List** form so that that its `Items` property can be accessed. Then, method `OfArmo()` turns the `Generic Form Collection` of property `Items` into an `Armor Collection` that contains only [Armor](ARMO) forms.