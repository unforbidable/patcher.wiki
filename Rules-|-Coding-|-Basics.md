Coding rules requires only the basic knowledge of the C# programming language. This page is hoping to introduce the language to users who are strangers to it. 

[Rule samples](Rules | Samples) may provide further help and inspiration. 

### Value Assignment
The most common statement is value assignment. The following code assigns a new Editor ID `"MyNewForm"` to property `EditorId` of the `Target` form and then copies the value of property `Color` from the `Source` form to the `Target` form:

    Target.EditorId = "MyNewForm";
    Target.Color = Source.Color;

Value assignment always make a copy of the original value and places in to the target variable or property, be it a number, `string`, an arbitrary data structure or a whole [list](Common | List). Because form variables (including `Source` and `Target`) are actually references to forms, when assigned only the references is copied and not the whole form. That is why the following assignment will NOT copy data of the `Source` form into the `Target` form:

    Target = Source;

What happens then is that `Target` refers to the same form as `Source` which means `Target` form can no longer be edited. The following assignment will work as intended, however, which is that it will copy all `Effects` from one Consumable (`ALCH`) to another.

    Target.Effects = Source.Effects;

> TIP: Keep in mind lists and data structures are copied on assignment so avoid copying them to temporary local variable unnecessarily.

### Local Variables
`Source` and `Target` are variables that refer to forms. `Source` refers to the form being queried or read from and `Target` refers to the form that is being overridden or created. They are special variables provided by the engine that should never be reassigned.

New local variables can be declared, such as `myVariable` in the following construct:

    var myVariable = "Hello World!"; // I know, right!

Keyword `var` allows the variable type to be inferred from the type of the value that is being assigned to it, i.e. `string` in this case. This is quite handy however it is important to remember that the variable will not accept a value of any other type, event though the keyword `var` might seem to suggest otherwise. Assigning a number to `myVariable` will result in a compiler error:

    myVariable = 42;

In other words, the type of a variable is decided with its first value assignment (when it is declared), and it cannot be changed later.

> TIP: Consider naming local variables with descriptive names composed of a few words when appropriate as opposed to short ones, acronyms or even single letters, unless the variable will be used only in a very small scope.

> TIP: Consider naming local variables following the *camelCase* style, capitalizing the first letter of each word except the first word. This will help you distinguish local variables from special variables `Target` and `Source`, properties, methods and helper classes that follow the *PascalStyle*, capitalizing the first letter of every word.