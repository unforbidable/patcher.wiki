Following global objects and methods may be used in the source code of rule methods.

### Engine
**Engine** helper provides methods that allow new objects be created.

##### Methods

Name | Description
-----|------------
`Engine.CreateEffect(Form,float,int,int)` | Creates a new [Effect](Objects#effect) based on a [Magic Effect](MGEF) with given magnitude, area and duration, that can be added to an [Effect Collection](Collections#effect-collection).
`Engine.CreateMaterial(Form,int)` | Create a new [Material](COBJ#material) based on specified item and count.
`Engine.CreateScript(string)` | Creates a new [Script](Objects#script) with specified script name.


### Forms
**Forms** helper provides methods that can be used to retrieve forms.

##### Methods

Name | Description
-----|------------
`Forms.Find(uint)` | Acquires a form with the specified Form ID in the main plugin.
`Forms.Find(uint,string)` | Acquires a form with the specified Form ID in the specified plugin.
`Forms.Find(string)` | Acquires a form with the specified Editor ID.
`Forms.FindAll()` | Retrieves the collection of all forms.
`Forms.FindAllHavingTag(string)` | Retrieves a collection of forms that have been tagged with specified text.

##### Remarks
Methods `Form.Find()` return the appropriate form or null if no such form could be found. The returned form is a [Generic Form](Forms#generic-form) and only generic properties are available (such as `FormId` and `EditorId`). To convert the returned generic type form to a specific type use the appropriate casting method (such as `AsGlob()`).

The following one-liner can be used to find and cast a form of a specific type, i.e. a [Global Variable](GLOB):
```C#
// Beware, myGlobalVariable will be null if Editor ID is not found
// or if Editor ID refers to a form that is not a GLOB
var myGlobalVariable = Forms.FindForm("MyGlobalVariable").AsGlob();
```
While Editor IDs are not strictly unique method `Forms.Find(string editorId)` never returns more than one form. In the event when two or more forms share the same Editor ID the form loaded or created last will be returned.

Method `Forms.FindAll()` retrieves every single form and `Forms.FindAllHavingTag()` retrieves any form that has been tagged with a certain tag. A returned forms collection may be empty, but never `null`.

Method `Forms.FindAll()` will retrieve a huge number of forms and on its own is not very practical and iterating such a huge list is not very effective. This method is used as a starting point in a chain of filtering methods that are used to retrieve a very specific set of forms instead. Consider the following one-liner that will retrieve a list armors that have armor rating greater than `100`:
```C#
var toughArmors = Forms.FindAll().OfArmo().Where(a => a.ArmorRating > 100);
```
Method `OfArmo()` filters the list to forms that are of type `ARMO` and method `Where()` applies another filter based on condition `a.ArmorRating > 100`. The result is a much more specific list of forms of known type, i.e. `ARMO`, that should be much more fun to work with.

> TIP: Do not hesitate to use the method `Forms.FindAll()` even if you know you will end up with a collection containing only a handful of forms once all filers are applied. This methods never actually works with a huge list of forms and the final collection of forms is created only then when it is assigned to a property of a form (such as `Items` property of `FLST`) or during a `foreach` iteration.

> TIP: Consider using list filters such as `Where()` as much as possible and avoid iterating huge list when you know in advance you only need a more specific collection of forms.

While any form can be retrieved with the help of the **Forms** helper object, remember they cannot be modified. They can only be tagged or assigned as a reference or its parts copied to the properties of the `Target` form. 

### Functions
**Functions** helper provides methods that can be used to create new [Conditions](Conditions#condition).

##### Methods

Name | Description
-----|------------
`Functions.GenericFunction(int)` | Creates a new condition based on a function that has the specified number and no parameters.
`Functions.GenericFunction(int,var)` | Creates a new condition based on a function that has the specified number and one parameter.
`Functions.GenericFunction(int,var,var)` | Creates a new condition based on a function that has the specified number and two parameters.

##### Remarks
This set of methods can be used to create a new condition based on basically any function when the proper function number and appropriate arguments are provided. 

The engine knows what arguments each function requires and will issue a warning when it detects an error in the number of the type of arguments. In the following example, a condition based on the `GetItemCount` function:
```C#
var condition = Functions.GenericFunction(47, Forms.Find("IngotIron"))
    .RunOnPlayer()
    .IsNotEqual(0);
```
Specific methods that create conditions based on commonly used functions have been added and eventually all functions will be added. These methods are part of the **Functions** helper but are (or will be) too many to list here and are instead listed at [Functions](Functions) page.

### Math
**Math** helper provides some handy mathematical functions.

##### Methods

Name | Description
-----|------------
`Math.Min(int,int)` | Retrieves the lesser of two numbers.
`Math.Min(short,short)` | Retrieves the lesser of two numbers.
`Math.Min(float,float)` | Retrieves the lesser of two numbers.
`Math.Max(int,int)` | Retrieves the greater of two numbers.
`Math.Max(short,short)` | Retrieves the greater of two numbers.
`Math.Max(float,float)` | Retrieves the greater of two numbers.

### Debug
**Debug** helper provides methods that may assist during rule development and troubleshooting.

##### Methods

Name | Description
-----|------------
`Debug.Message(string)` | Prints any text message on the console.
`Debug.Dump(var)` | Prints various details about an object. (Since: 1.1.0)
`Debug.Dump(var,string)` | Prints various details about an object preceded by the object name. (Since: 1.1.0)
`Debug.Assert(bool,string)` | Raises an error with the specified message if the specified expression is false.

##### Remarks
Method `Debug.Dump()` will print useful information just about any object - variables, properties, forms and collections.

When method `Debug.Assert()` raises an error, the rule execution is aborted and any changes made by the rule are discarded.