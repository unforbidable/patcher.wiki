### Types
**Types** enumeration provides the list of types that are used in several contexts, e.g. when declaring [Script](Objects#script) properties and when specifying the type of a [Global Variable](GLOB).

##### Values

Name | Description
-----|------------
`Int` | Represents an integer number.
`ArrayOfInt` | Represents a sequence of integer numbers.
`Short` | Represents a short integer number.
`ArrayOfShort` | Represents an array of short integer numbers.
`Float` | Represents a floating point number.
`ArrayOfFloat` | Represents a sequence of floating point numbers.
`String` | Represents a string of characters, i.e. a text.
`ArrayOfString` | Represents a sequence of strings of characters, i.e. a sequence of texts.
`Object` | Represents an arbitrary object, the specific kind of which depends on the context.
`ArrayOfObject` | Represents a sequence of arbitrary objects, the specific kind of which depends on the context. 
`Bool` | Represents a boolean value, i.e, `true` or `false`.
`ArrayOfBool` | Represents a sequence of boolean values, i.e. `true` or `false`.

##### Remarks
Not all types are valid in every context.

### Skill
**Skills** enumeration provides the list of skills.

Name | Description
-----|------------
`None` | Represents no skill.
`OneHanded` | Represents the One-handed weapon skill.
`TwoHanded` | Represents the Two-handed weapon skill.
`Marksman` | Represents the Marksman skill.
`Block` | Represents the Block skill.
`Smithing` | Represents the Smithing skill.
`HeavyArmor` | Represents the Heavy armor skill.
`LightArmor` | Represents the Light armor skill.
`Pickpocket` | Represents the Pickpocket skill.
`Lockpicking` | Represents the Lockpicking skill.
`Sneak` | Represents the Sneak skill.
`Alchemy` | Represents the Alchemy skill.
`Speechcraft` | Represents the Speechcraft skill.
`Alteration` | Represents the Alteration skill.
`Conjuration` | Represents the Conjuration skill.
`Destruction` | Represents the Destruction skill.
`Illusion` | Represents the Illusion skill.
`Restoration` | Represents the Restoration skill.
`Enchanting` | Represents the Enchanting skill.

### Potion Types
**Potion Types** determine the kind of a [Potion](ALCH).

Name | Description
-----|------------
`Auto` | Allows the game engine to assume the type of the [Potion](ALCH) based on its effects.
`Food` | Determines the [Potion](ALCH) is a actually a food.
`Medicine` | Determines the [Potion](ALCH) is a medicine.
`Poison` | Determines the [Potion](ALCH) is a poison.

