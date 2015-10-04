`FLST` forms represent Form Lists, not to be confused with leveled lists.

Properties:
* `string EditorId` - Editor ID associated with this form
* `list Forms` - The [list](Common | List) of forms of any type

Because `Forms` property represents a [list](Common | List) of form of unknown type, when retrieving forms from the list it is necessary to case each form into a specific type before the from properties can be accessed. The following example demonstrates how to iterate through the Form List `SilverWeapons` and print the name of each weapon in the console:

    var silverWeaponsList = Forms.Find("SilverWeapons");
    foeach (var form in silverWeaponsList.Forms)
    {
      var armor = form.AsArmo();
      if (armor != null)
        Debug.Message("Silver weapon: " + armor.Name);
    }