Coding rules requires only the basic knowledge of the C# programming language. This page is hoping to introduce the language to users who are strangers to it. 

[Rule samples](Rules | Samples) may provide further help and inspiration. 

### Value Assignment 
The most common statement is value assignment (or copying). The following code assigns new Editor ID `"MyNewForm"` to property `EditorId` of the `Target` form and then copies the value of property `Color` from the `Source` form to the `Target` form:

    Target.EditorId = "MyNewForm";
    Target.Color = Source.Color;

### Variables
`Source` and `Target` are variables that refer to forms. `Source` refers to the form being queried or read from and `Target` refers to the form that is being overridden or created. They are special variables provided by the engine that should not be reassigned.

New local variables can be declared, such as `myVariable` in the following construct:

    var myVariable = "Hello World!"; // I know, right!

Keyword `var` allows the variable type to be inferred from the type of the value that is assigned to it, `string` in this case. This is quite handy but keep it is important to remember that the variable will not accept a value of any other type, event though the keyword `var` might seem to suggest otherwise. Assigning a number to `myVariable` will result in a compiler error:

    myVariable = 42;

So, the type of a variable is decided with its first value assignment (when it is declared), and it cannot be changed later.
