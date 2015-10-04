When rules are compiled from an XML rule file the content of XML elements `where`, `select`, `update` and `insert` is used as the bodies of the new methods. The compiled [methods](Rules | Coding | Methods) are called when the rule is run.

Each method has parameter `Source` and some also have parameter `Target`. Which form these parameters represent depends on the method. The `Source` form cannot be modified - only the `Target` form will ever accept any changes. Which properties and methods are available depends on which type of form each one represents.

Beside normal [C# language features](Rules | Coding | Basics) several predefined [classes and methods](Rules | Coding | Helpers) can be used from any of the methods. It is not permitted to directly use general classes that are part of .NET Framework, however.

See common errors that may occur during [compiling](Rules | Coding | Compiler Errors) and [running](Rules | Coding | Runtime Errors) rules for assistance while troubleshooting.

