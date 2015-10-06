Form List forms (`FLST`) represent a arbitrary list of forms of any kind, not to be confused with leveled lists.

Properties:
```C#
string EditorId    // Editor ID associated with this form
var Forms          // The [list](Common | List) of forms of any type
```

Because the `Forms` property represents a `Generic Form Collection` (see [Collections](Common | Collections)), when retrieving forms from the collection it is necessary to cast each form into its specific type before their properties can be accessed. The following example demonstrates how to iterate through the Form List for with Editor ID `SilverWeapons` and then prints the name of each weapon in the console:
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