Following classes and methods are at the disposal of rule methods.

### Debug
This class provides methods that may assist during rule development and troubleshooting. Note that debugging must be enabled for a specific rule for these methods to do anything.

    void Debug.Message(string message)

Prints `message` on the console.

    void Debug.Assert(bool expression, string message)

Prints `message` on the console only if `expression` evaluates as `false`.

### Math
This class provides some mathematical functions.

    int Math.Min(int a, int b)
    short Math.Min(short a, short b)
    float Math.Min(float a, float b)

Returns either `a` or `b`, whichever is lesser.

    int Math.Max(int a, int b)
    short Math.Max(short a, short b)
    float Math.Max(float a, float b)

Returns either `a` or `b`, whichever is greater.
