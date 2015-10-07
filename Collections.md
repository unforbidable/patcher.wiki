### Generic Collection
`Generic Collection` serves as the base for more specific collections. The type of parameter `item` is variable (i.e. generic) and depends on which type of items the specific collection may contain. A collection may contain primitives types such as `int` and `string`, data structures (see [Objects](Objects)) or [forms](Forms).

`Generic Collection` (and also every other collection) has the following properties and methods:
```C#
// Gets the number of items in the collection.
int Count { get; }

// Checks whether an item is in the collection.
bool Contains(var item);

// Adds an item into the collection.
void Add(var item);

// Removes an item from the collection.
void Remove(var item);

// Removes all items from the collection.
void Clear();
```

### Generic Form Collections
`Generic Form Collection` is a collection that may contain forms of any kind. 

An example of `Generic Form Collection` is property `Forms` of a [Form List](FLST) form. Helper methods such as  `Forms.FindAll()` return a `Generic Form Collection` as well.

In addition to properties and methods inherited from `Generic Collection`, `Generic Form Collection` provides the following methods:
```C#
// Checks whether a form with specified Editor ID is in the collection.
bool Contains(string editorId);

// Adds a form with specified Editor ID to the collection.
void Add(string editorId);

// Removes a form with specified Editor ID from the collection.
void Remove(string editorId);

// Provides a new form collection that contains only froms from the original collection 
// that have been tagged with a specified text.
var HavingTag(string text)

// Provides a new form collection that contains only forms from the original collection 
// that satisfy the specified predicate.
var Where(delegate predicate);
```
If no form with the specified Editor ID can be found, an error will occur.

### Specific Form Collections
A specific form collection is a collection that may contain only forms of one specific kind. An example of a specific form collection is `Keyword Collection` which represents property `Keywords` of an [Armor](ARMO) form  and of other forms that can be assigned a [Keyword](KYWD).

An attempt to add a form of incompatible form type to a specific form collection will result in an error.

A `Generic Form Collection` can be specialized using a form type filter method, the name of which can be found in the appropriate row in the table of [forms](Forms). This is demonstrated in the following code:
```C#
var allArmors = Forms.FindAll().OfArmo();
var keywordsFromList = Forms.Find("MyList").AsFlst().Forms.OfKywd();
```
In example above, variable `allArmors` will become a specialized form collection, `Armor Collection` containing all armors. Variable `keywordsFromList` will be a `Keyword Collection` containing every keyword that is contained in the [Form List](FLST) form with Editor ID `MyList`. 

## Using Collections

##### Item Iteration
Items in a collection can be iterated using the `foreach` statement:
```C#
// Tag all armatures used by this armor
foreach (var armature in armor.Armatures)
{
  // Cannot edit armature but we can tag it for further processing
  armature.Tag("UsedByArmor_" + armor.EditorId);
}
```
##### Removing Items During an Iteration
Items can be removed from a `Generic Collection` during an iteration like so:
```C#
// Remove an unwanted effect from a consumable (referred by Target)
var unwantedEffect = Forms.Find("BadEffect");
foreach (var effect in Target.Effects)
{
  if (effect.BaseEffect == unwantedEffect)
    Target.Effects.Remove(effect);
}
```
##### Removing Forms Without an Iteration
Forms can be removed from a form collection without an iteration like so:
```C#
var armature = Forms.Find("BanditCuiras1AA");
// Target is a Fur armor (ARMO)
Target.Armatures.Remove(armature);
```
##### Adding and Removing Forms by Their Editor ID
Alternatively, forms can be removed from (and added to) a form collection by their Editor ID like so:
```C#
// Target is a Fur armor (ARMO)
Target.Armatures.Remove("BanditCuiras1AA");
```