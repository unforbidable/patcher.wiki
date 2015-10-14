### Skyrim

`ARMO` forms represent **Armor** and clothing articles and also shields.

##### Properties

Name | Description
-----|------------
`FormId` | Gets the Form ID of this **Armor**.
`EditorId` | Gets or sets the Editor ID of this **Armor**.
`Scripts` | Gets or sets the [Script Collection](Collections#script-collection) containing scripts attached to this **Armor**.
`ObjectBounds` | Gets or sets the [Object Bounds](Objects#object-bounds) of this **Armor**.
`FullName` | Gets or sets the in-game name of this **Armor**.
`Enchantment` | Gets or sets the [Enchantment](ENCH) of this **Armor**.
`MaleWorldModel` | Gets or sets the path to the world model (`.nif` file) that will be used by male player characters.
`FemaleWorldModel` | Gets or sets the path to the world model (`.nif` file) that will be used by female player characters. If not specified the male world model will be used.
`Skill` | Gets or sets the [Skill](Constants#skill) that is used when this **Armor** is worn.
`BodyNodes` | Gets or sets the [Body Nodes](Constants#body-nodes) used to determine which body parts this **Armor** uses.
`IsPlayable` | Gets or sets the value that indicates whether this **Armor** can be worn by the player character.
`IsShield` | Gets or sets the value that indicates whether this item is a shield.
`PickUpSound` | Gets or sets the [Sound](SNDR) that plays when this **Armor** is picked up.
`PutDownSound` | Gets or sets the [Sound](SNDR) that plays when this **Armor** is put down.
`EquipType` | Gets or sets the shield [Equip Type](EQUP) (shields only).
`BlockImpactDataSet` | Gets or sets the shield bash [Impact Data Set](IPDS) (shields only).
`AlternateBlockMaterial` | Gets or sets the alternate [Material](MATT) used when blocking (shields only).
`Race` | Gets or sets the [Race](RACE) that is allowed to wear this **Armor**.
`Keywords` | Gets or sets the [Keyword](KYWD) [Form Collection](Collections#specific-form-collections).
`Description` | Gets or sets the description that may override the enchantment description.
`Models` | Gets or sets the [ArmorAddon](ARMA) [Form Collection](Collections#specific-form-collections).
`Value` | Gets or sets the value (`int`) of this **Armor**.
`Weight` | Gets or sets the weight (`float`) of this **Armor**.
`ArmorRating` | Gets or sets the armor rating (`float`) of this **Armor**.
`TemplateArmor` | Gets or sets the **Armor** that is used as the template.

##### Methods

Name | Description
-----|------------
`Tag(string)` | Tags the form with a text.
`HasTag(string)` | Determines whether the form has been tagged with a text.

##### Remarks
Property `Skill` can be assigned values `Skill.LightArmor`, `Skill.HeavyArmor` and `Skill.None` only. If no value is assigned the value will default to `Skill.LightArmor` for newly created **Armors**.

Property `BodyNodes` can be assigned a set of values as follows:
```C#
Target.BodyNodes = BodyNodes.Hair | BodyNodes.Head;
```

To determine whether a specific body node has been set (in a `if` statement or a `where` clause) method `HasFlag()` can be used as follows:
```C#
Source.BodyNodes.HasFlag(BodyNodes.Feet)
```

> Setting alternate textures is not supported at the moment.