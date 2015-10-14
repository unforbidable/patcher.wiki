### Type
**Type** enumeration provides list of types that be used in several contexts, e.g. when declaring [Script](Objects#script) properties and when specifying the type of a [Global Variable](GLOB).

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

