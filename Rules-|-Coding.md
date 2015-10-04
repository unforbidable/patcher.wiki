When rules are compiled from an XML rule file the content of XML elements `where`, `select`, `update` and `insert` is used as the bodies of the new methods. The compiled methods are called when the rule is run.

Each method has parameter `Source` and some also have parameter `Target`. Which form these parameters represent depends on the method. The `Source` form cannot be modified - only the `Target` form will ever accept any changes. Which properties and methods are available depends on which type of form each one represents.

Beside normal [C# language features](Rules | Coding | Basics) several predefined [classes and methods](Rules | Coding | Helpers) can be used from any of the methods. It is not permitted to directly use general classes that are part of .NET Framework, however.

See common errors that may occur during [compiling](Rules | Coding | Compiler Errors) and [running](Rules | Coding | Runtime Errors) rules to assistance while troubleshooting.

### Where
`where` element is compiled into a method that has a single parameter `Source` and returns `true` or `false`. `Source` parameter represents the form that is being evaluated.

The `where` element value consists only of the expression without a `return` keyword and without `;` at the end, for example:

    <where>
    Source.HasKeyword("LightArmor")
    </where>

The expression is evaluated and the result is passed back to the engine indicating whether the form meets the criteria of the rule. Only if the returned value is `true` the operations associated with this rule will be applied to the form.

The expression may consist of several operands and logical operators such as `!`, `&&` and `||` but remember that inside an XML element you cannot use `&` directly (unless you use CDATA but that may look even uglier):

    <where>
    Source.Name.Contains("Iron") &amp;&amp; Source.HasKeyword("WeaponTwoHanded")
    </where>

> TIP: Performance cost of `where` methods should be considered because it will be called for each form of the queried type. The engine will try to optimize expressions when it can, such as when a single indexed property is being compared, such as `Source.EditorId == "SomeEditorID"`, however.

### Select
`select` element is compiled into a method that has a single parameter `Source` and returns no value.  `Source` parameter represents the form that has met the criteria of the rule.

This operation does not make any actual changes to the form, i.e. it does not override or copy the form. The following example demonstrates a `select` element that adds a tag to the form:

    <select>
    Source.Tag("WillProcessLater");
    </select>

A `select` operation may also assist during rule development because it allows printing information about the form without overriding or copying:

    <select>
    Debug.Message("Found form: " + Source.EditorId);
    </select>

### Update
`update` element is compiled into a method that has two parameters, `Source` and `Target` and returns `true` or `false`. `Source` parameter represents the form that has met the criteria of the rule and `Target` parameter represents a copy of that form that will accept changes made inside the method. If the method returns `true` the copy will replace the original form.

It is not necessary to add an explicit `return true;` statement at the end because it will be added automatically. Using a `return` statement in an update operation is only useful in case, based on some condition, the update operation needs to be cancelled and the modified copy thrown away.

    <update>
    if (Source.Type != 'i')
      return false; // Cancel update if not integer type
    Target.Value = Source.Value + 10;
    </update>

### Insert
`insert` elements are compiled into methods that have two parameters, `Source` and `Target` and return `true` or `false`. `Source` parameter represents the form that has met the criteria of the rule and `Target` parameter represents a new form that will accept changes made inside the method. If the method returns `true` the new form will be accepted as a new form.

As with the update operation it is not necessary to add an explicit `return true;` statement at the end.

When `insert` elements that are part of a non-query rule (meaning a rule that lacks the `from` element) the `Source` parameter will not be available. 

There is no limit how many insert operations one rule can do.

Each `insert` element must specify the type of the form that will be created with attribute `into`:

    <insert into="GLOB">
    Target.EditorID = "NewGlobal";
    Target.Type = `f`;
    Target.Value = 0.3f;
    </insert>

At the beginning of an insert operation the form represented by parameter `Target` is empty and all properties that are supposed to be set must be assigned a value.