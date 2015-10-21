**Constructible Object** [Forms](Forms) represent various recipes that can be used to craft items.

##### Properties

Name | Description
-----|------------
`FormId` | Gets the Form ID associated with this form.
`EditorId` | Gets or sets the Editor ID associated with this form.
`Materials` | Gets or sets the **Material Collection** that specifies which and how many items are needed to craft the item.
`Conditions` | Gets or sets the [Condition Collection](Conditions#condition-collection) which determines whether this recipe is available.
`Workbench` | Gets or sets the [Keyword](KYWD) that represents the crafting object where this recipe can be used.
`Result` | Gets or sets the [Form](Forms) that represents the object that will be produced with this recipe.
`ResultCount` | Gets or sets the number of object created.

##### Methods

Name | Description
-----|------------
`Tag(string)` | Tags the form with the specified text.
`HasTag(string)` | Determines whether the form has been tagged with the specified text.

### Material Collection

**Material Collection** is a simple collection that can be used to add, remove and change materials required by a recipe.

##### Propterties

Name | Description
-----|------------
`Count` | Gets the number of **Materials** in this collection.

##### Methods

Name | Description
-----|------------
`Add(item,int)` | Adds a new **Material** to the collection.
`Add(material)` | Adds an existing **Material** retrieved from another collection to this collection. 
`Remove(material)` | Removes a **Material** from the collection.
`Clear()` | Removes all **Materials** from the collection.

##### Remarks
To add a new material to the collection both the item and the number have to be specified. The following example adds 2 pieces of firewood as the required material to a recipe:
```C#
Target.Materials.Add(Forms.Find("Firewood01"), 2);
```
Materials in a collection can be edited and removed within a `foreach` iteration. The following example demonstrates how to double the required number of ingots in a recipe and remove firewood:
```C#
foreach (var material in Target.Materials)
{
    if (material.Item.EditorId.Contains("Ingot"))
        material.Count = material.Count * 2;
    else if (material.Item.EditorId == "Firewood01")
        Target.Materials.Remove(material);
}
```

### Material
**Material** represents an item in a **Material Collection**.

##### Properties

Name | Description
-----|------------
`Item` | Gets or sets the [Form](Forms) that represents the kind of material needed.
`Count` | Gets or sets the number of materials needed.

##### Remarks
**Materials** can be created by adding them directly to a **Material Collection** with method `Add(Form,int)` or using the [Engine](Helpers#engine) method `Engine.CreateMaterial(Form,int)`.