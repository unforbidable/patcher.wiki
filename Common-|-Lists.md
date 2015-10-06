There is several kinds of collections and all are based on the `Generic Item Collection`.

### Generic Item Collection
`Generic Item Collection` and also every other collection has the following properties and methods:
```C#
int Count // Gets the number of items in the collection
bool Contains(var item) // Checks whether an item is in the collection
void Add(var item) // Adds an item into the collection
void Remove(var item) // Removes an item from the collection
```
`Generic Item Collection` serves as the base for every other collection. The type of `var`

### Generic Form Collection

There is several kinds of `lists` that share the same functionality and differ only in the kind of item they contain. `Lists` may contain primitive values (such is `int` or `sting`), forms of mixed or a specific type, and various structures (such as `Effect` entries in `ALCH` forms).

Every kind of `list` provides the following methods and properties:
* `int Count` - Gets the number of items in the `list`.
* `bool Contains(var item)` - Checks whether an item is in the `list` or not.
* `void Add(var item)` - Adds an item to the `list`. 
* `void Remove(var item)` - Removes an item from the `list`.

In addition, `list` of forms provides the following methods:
* `bool Contains(string editorId)` - Checks whether a form with given `editorId` is in the `list` or not.
* `void Add(string editorId)` - Adds a form with given `editorId` to the `list`. 
* `void Remove(string editorId)` - Removes a form with given `editorId` from the `list`.

##### Item Iteration
Items in a `list` can be iterated using the `foreach` statement:

    // Tag all armatures used by this armor
    foreach (var armature in armor.Armatures)
    {
      // Cannot edit armature but we can tag it for further processing
      armature.Tag("Used by armor: " + armor.Name);
    }

##### Removing Items During an Iteration
Items can be removed from a `list` during an iteration like so:

    // Remove an unwanted effect from a consumable (referred by Target)
    var unwantedEffect = Forms.Find("BadEffect");
    foreach (var effect in Target.Effects)
    {
      if (effect.BaseEffect == unwantedEffect)
        Target.Effects.Remove(effect);
    }

##### Removing Forms Without an Iteration
Forms can be removed from a `list` without an iteration like so:

    var armature = Forms.Find("BanditCuiras1AA");
    // Target is a Fur armor (ARMO)
    Target.Armatures.Remove(armature);

##### Adding and Removing Forms by Their Editor ID
Alternatively, forms can be removed and added from a `list` by their Editor ID like so:

    // Target is a Fur armor (ARMO)
    Target.Armatures.Remove("BanditCuiras1AA");

