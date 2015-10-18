**Constructible Object** [Forms](Forms) represent various recipes that can be used to craft items.

##### Properties

Name | Description
-----|------------
`FormId` | Gets the Form ID associated with this form.
`EditorId` | Gets or sets the Editor ID associated with this form.
`Materials` | Gets or sets the **Material Collection** that specifies which and how many items are needed to craft the item.
`Conditions` | Gets or sets the [Condition Collection](Conditions#condition-collection) which determines whether this recipe is available.
`Workbench` | Gets or sets the [Keyword](KYWD) that represents the crafting object where this recipe can be used.
`Result` | Gets or sets the item that will be produced with this recipe.
`ResultCount` | Gets or sets the number of items created.

##### Methods

Name | Description
-----|------------
`Tag(string)` | Tags the form with the specified text.
`HasTag(string)` | Determines whether the form has been tagged with the specified text.

### Material Collection

**Material Collection** is a simple collection that can be used to add, remove and change materials required by a recipe.

