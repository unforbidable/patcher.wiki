Following global objects and methods may be used in the source code of rule methods.

### Forms
`Forms` object provides methods that can be used to retrieve forms.
```C#
// Finds form with the specified Form ID in the main plugin.
var Forms.Find(uint formId)

// Finds form with the specified Form ID in the specified plugin.
var Forms.Find(uint formId, string plugin)

// Finds form with the specified Editor ID.
var Forms.Find(string editorId)
```
These methods return the appropriate form or null if no such form could be found. The returned form is a `Generic Form` (see [Objects|Opbjects]) and only generic properties are available (such as `FormId` and `EditorId`). To convert the returned generic type form to a specific type use the appropriate casting method (such as `AsGlob()`).

The following one-liner can be used to find and cast a form of a specific type, i.e. `GLOB`:
```C#
// Beware, myGlobalVariable will be null if Editor ID is not found
// or if Editor ID refers to a form that is not a GLOB
var myGlobalVariable = Forms.FindForm("MyGlobalVariable").AsGlob();
```
While Editor IDs are not strictly unique method `Forms.Find(string editorId)` never returns more than one form. In the event when two or more forms share the same Editor ID the form loaded or created last will be returned.

Following methods of `Forms` helper object can be used to retrieve form [collections](Collections):
```C#
// Retrieves the collection of all forms.
var Forms.FindAll()

// Retrieves a collection of forms that have been tagged with specified text.
var Forms.FindAllHavingTag(string tag)
```
This set of methods return a collection of forms. `Forms.FindAll()` retrieves every single form while `Forms.FindAllHavingTag()` retrieves any form that has been tagged with a certain tag. A returned forms collection may be empty, but never `null`.

Method `Forms.FindAll()` will retrieve a huge number of forms and on its own is not very practical and and working with such a huge list is not very effective. This method is used as a starting point in a chain of filters that is used to retrieve a very specific set of forms. Consider the following one-liner that will retrieve a list armors that have armor rating greater than `100`:
```C#
var toughArmors = Forms.FindAll().OfArmo().Where(a => a.ArmorRating > 100);
```
Method `OfArmo()` filters the list to forms that are of type `ARMO` and method `Where()` applies another filter based on condition `a.ArmorRating > 100`. The result is a much more specific list of forms of known type, i.e. `ARMO`, that should be much more fun to work with.

> TIP: Do not hesitate to use the method `Forms.FindAll()` even if you know you will end up with a collection containing only a handful of forms once all filers are applied. This methods never actually works with a huge list of forms and the final collection of forms is created only then when it is assigned to a property of a form (such as `Items` property of `FLST`) or during a `foreach` iteration.

> TIP: Consider using list filters such as `Where()` as much as possible and avoid iterating huge list when you know in advance you only need a more specific collection of forms.

While any form can be retrieved with the help of the `Forms` helper object, remember they cannot be modified. They can only be tagged or assigned as a reference or its parts copied to the properties of the `Target` form. 

### Math
`Math` object provides some handy mathematical functions.
```C#
int Math.Min(int a, int b)
short Math.Min(short a, short b)
float Math.Min(float a, float b)
```
Returns either `a` or `b`, whichever is lesser.
```C#
int Math.Max(int a, int b)
short Math.Max(short a, short b)
float Math.Max(float a, float b)
```
Returns either `a` or `b`, whichever is greater.

### Debug
`Debug` object provides methods that may assist during rule development and troubleshooting.
```C#
// Prints any text on the console.
void Debug.Message(string text)

// Prints various details about an object.
// Since: 1.1.0
void Debug.Dump(var variable)

// Prints various details about an object preceded by the object name.
// Since: 1.1.0
void Debug.Dump(var variable, string name)

// Raises an error with the specified message if the specified expression 
// is false.
void Debug.Assert(bool expression, string text)
```

Method `Debug.Dump()` will print useful information of just about any object - variables, properties, forms and collections.

When method `Debug.Assert()` raises an error the rule execution is aborted and any changes made by the rule are discarded.