**Potions** are [Forms](Forms) that represent potions but also food.

##### Properties

Name | Description
-----|------------
`FormId` | Gets the Form ID associated with this form.
`EditorId` | Gets or sets the Editor ID associated with this form.
`ObjectBounds` | Gets or sets the [Object Bounds](Objects#object-bounds) of this **Potion**.
`FullName` | Gets or sets the in-game name of this **Potion**.
`Keywords` | Gets or sets the [Keyword](KYWD) [Form Collection](Collections#specific-form-collections).
`Description` | Gets or sets the description that may override the enchantment description.
`WorldModel` | Gets or sets the path to the world model (`.nif` file) that will be used.
`PickUpSound` | Gets or sets the [Sound](SNDR) that plays when this **Potion** is picked up.
`PutDownSound` | Gets or sets the [Sound](SNDR) that plays when this **Potion** is put down.
`UseSound` | Gets or sets the [Sound](SNDR) that plays when this **Potion** is used.
`Value` | Gets or sets the value (`int`) of this **Potion**.
`Weight` | Gets or sets the weight (`float`) of this **Potion**.
`Type` | Gets or sets the [Potion Types](Constants#potion-types) of this **Potion**.
`Effects` | Gets or sets the [Effect Collection](Collections#effect-collection) of this **Potion**.

