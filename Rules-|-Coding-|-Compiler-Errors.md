Compiler errors may appear during rule compilation right after rule files were loaded. An error (red text) will appear in the console similar to example below:

    Rule compilation error in file '...' at line 103: The name 'XYZ' does not exist in the current context.

The line number (`103` in example above) refers to the line in the generated rule source code where the error occurred - not the source XML rule file. To see the rule source code open the file `...` as indicated in the error above.