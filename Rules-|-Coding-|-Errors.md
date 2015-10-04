This page lists some common errors that may occur while loading and running rules.

### Compiler errors
Compiler errors may appear during rule compilation, i.e. when rules are loaded. An error (red text) will appear in the console similar to example below:

    Rule compilation error at line 103: The name 'XYZ' does not exist in the current context.

The line number (`103` in example above) refers to the line in the generated rule source code where the error occurred - not your XML rule file. To see the rule source code in the console it is necessary to enable `fine` console logging using the following program [option](Options):

    --consoleloglevel=4

The rule source code will have appeared above the error then. Alternatively, it is possible to view the rule source code by opening the log file.

