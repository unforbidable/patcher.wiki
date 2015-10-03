Following classes and methods may be used from inside of rule methods.

### Debug
This class provides methods that may assist during rule development and troubleshooting.

    void Debug.Message(string text)

Prints `text` on the console.

    void Debug.Assert(bool expression, string text)

Raises an error with message `text` if `expression` evaluates as `false`. This causes the rule execution to abort and any changes made by the rule are discarded.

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
