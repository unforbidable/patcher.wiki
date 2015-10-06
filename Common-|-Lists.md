There is several kinds of collections and all are based on the `Generic Collection`.

### Generic Collection
`Generic Collection` serves as the base for more specific collections. The type of parameter `item` is variable (i.e. generic) and depends what type of items the specific collection can contain. 

`Generic Collection` (and also every other collection) has the following properties and methods:
```C#
int Count                 // Gets the number of items in the collection
bool Contains(var item)   // Checks whether an item is in the collection
void Add(var item)        // Adds an item into the collection
void Remove(var item)     // Removes an item from the collection
```

### Generic Form Collections
`Generic Form Collection` is a collection that may contain forms of any kind. 

An example of `Generic Form Collection` is property `Forms` of a Form List (`FLST`) form. Helper methods such as  `Forms.FindAll()` return a `Generic Form Collection` as well.

In addition to properties and methods inherited from `Generic Collection`, `Generic Form Collection` provides the following methods:
```C#
bool Contains(string editorId)   // Checks whether a form with given `editorId` is in the collection.
void Add(string editorId)        // Adds a form with given `editorId` to the collection. 
void Remove(string editorId)     // Removes a form with given `editorId` from the collection.
```
If no form with the specified `editorId` can be found, an error will occur.

### Specific Form Collections
A specific form collection is a collection that may contain only forms of one specific kind. An example is `Keyword Collection` which represents property `Keywords` of an armor form (`ARMO`) and of other forms that can be assigned a keyword i.e. Keyword form (`KYWD`).

An attempt to add a 

A `Generic Form Collection` can be specialized using a form type filter method into a specific form collection, which is demonstrated by the following code:
```C#
var allArmors = Forms.FindAll().AsArmo();
var keywordsFromList = Forms.Find("MyList").AsFlst().Forms.AsKeyword();
```
In example above, variable `allArmors` will be a specialized form collection, `Armor Collection` containing all armors. Variable `keywordsFromList will be a `Keyword Collection` containing every keyword that is in the Form List (`FLST`) `MyList`. 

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

