Following classes and methods may be used from inside of rule methods.

### Forms
This class provides methods that retrieve forms.

    var Forms.Find(string editorId)

Finds and returns a form with the specified Editor ID or null if no form with the specified Editor ID could be found. The returned form is that of generic type and only generic form type properties are available (such as `FormId`). To convert the returned generic type form to a specific type use the appropriate casting method (such as `AsGlob()`).

The following one-liner can be used to find and cast a form of a specific type, i.e. `GLOB`:

    // Beware, myGlobalVariable will be null if Editor ID is not found
    // or if Editor ID refers to a form that is not a GLOB
    var myGlobalVariable = Forms.FindForm("MyGlobalVariable").AsGlob();

While Editor IDs are not strictly unique this method never returns more than one form. In the event when two forms share the same Editor ID the form loaded or created last will be returned.

While any form can be retrieved this way, they cannot be modified, just like the `Source` form. They can only be tagged, evaluated or assigned as a reference or its parts copied to the `Target` form. 

### Math
This class provides some handy mathematical functions.

    int Math.Min(int a, int b)
    short Math.Min(short a, short b)
    float Math.Min(float a, float b)

Returns either `a` or `b`, whichever is lesser.

    int Math.Max(int a, int b)
    short Math.Max(short a, short b)
    float Math.Max(float a, float b)

Returns either `a` or `b`, whichever is greater.

### Debug
This class provides methods that may assist during rule development and troubleshooting.

    void Debug.Message(string text)

Prints `text` on the console.

    void Debug.Assert(bool expression, string text)

Raises an error with message `text` if `expression` evaluates as `false`. This causes the rule execution to abort and any changes made by the rule are discarded.
