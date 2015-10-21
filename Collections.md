### Generic Form Collection
**Generic Form Collection** is a collection that may contain forms of any kind. 

An example of **Generic Form Collection** is property `Items` of a [Form List](FLST) form. Helper methods such as  `Forms.FindAll()` return a **Generic Form Collection** as well.

##### Properties

Name | Description
-----|------------
`Count` | Gets the number of forms in the collection.

##### Methods

Name | Description
-----|------------
`Add(Form)` | Adds specified [Form](Forms) to the collection.
`Add(string)` | Adds [Form](Forms) with the specified Editor ID to the collection.
`Remove(Form)` | Removes specified [Form](Forms) from the collection.
`Remove(string)` | Removes [Form](Forms) with the specified Editor ID from the collection.
`Contains(Form)` | Determines whether specified [Form](Forms) is in the collection.
`Contains(string)` | Determines whether the form with specified Editor ID is in the collection.
`HavingTag(string)` | Produces a new form collection that contains only forms from the current collection that have been tagged with a specified text.
`Where(delegate)` | Produces a new form collection that contains only forms from the current collection that satisfy the specified predicate.
`TagAll(string)` | Tags all forms in the collection with specified text.

##### Remarks

If no form with the specified Editor ID can be found, nothing happens but a warning appears in the console.

Method `Where()` accepts a function [Delegate](Basics#delegates) that takes each form as the input and returns true if the form meets the criteria. [Delegates](Basics#delegates) are similar to inline functions in other programming languages. Following example uses method `Where()` to retrieve the collection of [armors](ARMO) with armor rating greater than 50:
```C#
var myArmors = Forms.FindAll().OfArmo().Where(a => a.ArmorRating > 50);
```
For more on delegates see [Basics](Basics). Notice method `OfArmo()` has two purposes: For one, `Where()` is called only on a subset of all forms, i.e. of kind `ARMO`, and second, it converts the `Generic Form Collection` retrieved by `Forms.FindAll()` into a `Specific Form Collection` which makes specific form properties, i.e. `ArmorRating`, available.

### Specific Form Collections
A specific **Form Collection** is a collection that may contain only forms of one specific kind. An example of a specific form collection is [Keyword](KYWD) **Form Collection** which represents property `Keywords` of an [Armor](ARMO) form which can only be assigned a [Keyword](KYWD) form.

An attempt to add a form of incompatible form type to a specific form collection will result in an error.

A **Generic Form Collection** can be specialized using a form type filter method, the name of which can be found in the appropriate row in the table of [forms](Forms). This is demonstrated in the following code:
```C#
var allArmors = Forms.FindAll().OfArmo();
var keywordsFromList = Forms.Find("MyList").AsFlst().Forms.OfKywd();
```
In example above, variable `allArmors` will become a specialized **Form Collection**, i.e. [Armor](ARMO) **Form Collection** containing all armors. Variable `keywordsFromList` will be a [Keyword](KYWD) **Form Collection** containing every keyword that is contained in the [Form List](FLST) form with Editor ID `MyList`. 

### Script Collection
A **Script Collection** represents a collection of [Script](Objects#script) that can be attached to any [Form](Forms) that supports Papyrus scripting.

##### Propterties

Name | Description
-----|------------
`Count` | Gets the number of [Scripts](Objects#script) in this collection.
`this[string]` | Retrieves a [Script](Objects#script) with specified name from the collection.

##### Methods

Name | Description
-----|------------
`Contains(string)` | Determines whether a [Script](Objects#script) with specified name exists in this collection.
`Add(string)` | Adds a new [Script](Objects#script) with specified name.
`Add(script)` | Adds an existing [Scripts](Objects#script) that has been retrieved from another collection. 
`Remove(string)` | Removes a [Script](Objects#script) with specified name from the collection.
`Clear()` | Removes all [Scripts](Objects#script) from this collection.

##### Remarks
A [Script](Objects#script) can appear in a **Script Collection** at most once.

Property `this[string]` represents an [Indexer](Basics#indexers) that can be used to retrieve a [Scripts](Objects#script) with a specific name. The following example will copy a [Script](Objects#script) (including all script properties and their values) from one form to another:

```C#
var amulet = Forms.Find("dunGauldurAmuletFragmentGeirmund");
Target.Scripts.Add(amulet.Scripts["defaultsetstageonplayeracquireitem"]);
```

### Effect Collection
A **Effect Collection** represents a collection of [Effects](Objects#effect) that can be used to define effects of items such as [Potions](ALCH).

##### Propterties

Name | Description
-----|------------
`Count` | Gets the number of [Effects](Objects#effect) in this collection.

##### Methods

Name | Description
-----|------------
`Add(effect)` | Adds an [Effect](Objects#effect) that has been retrieved from another collection or created using the [Engine](Helpers#engine) helper method `Engine.CreateEffect()`. 
`Remove(effect)` | Removes a [Effect](Objects#effect)  with specified name from the collection.
`Clear()` | Removes all [Effects](Objects#effect)  from this collection.

##### Remarks
The following code demonstrates how to create an [Effect](Objects#effect) and add it to a [Potion](ALCH):
```C#
var effect = Engine.CreateEffect(Forms.Find("AlchRestoreHealth"), 50, 0, 0);
Target.Effects.Add(effect);
```
The same result can be achieved with the following single statement as well:
```C#
Target.Effects.Add(Engine.CreateEffect(Forms.Find("AlchRestoreHealth"), 50, 0, 0));
```

### Using Collections

##### Item Iteration
Items in a collection can be iterated using the `foreach` statement:
```C#
// Tag all armatures used by this armor
foreach (var arma in armor.Models)
{
  // Cannot edit ARMA forms now but we can tag it to process in another rule
  arma.Tag("UsedByArmor_" + armor.EditorId);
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