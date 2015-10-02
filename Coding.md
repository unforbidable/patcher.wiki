When rules are compiled from XML the content of XML elements is used as the bodies of the new methods. Compiled methods are called when the rule is run.

###Where
`where` rule property is compiled into a method that accepts the argument `Source` and returns `true` or `false`. However, the property value consists only of the expression without a `return` statement and without `;` at the end, for example:

    <where>
    Source.HasKeyword("LightArmor")
    </where>

The expression can consist of several operands and logical operators such as `!`, `&&` and `||` but remember that inside a XML element you cannot use `&` directly (unless you use CDATA but that may look even uglier):

    <where>
    Source.Name.Contains("Iron") &amp;&amp; Source.HasKeyword("WeaponTwoHanded")
    </where>

`Source` argument represents the form that is being evaluated. Performance cost of the `where` method should be considered because it will be called for each form of the queried type. Note that the engine will optimize some expressions that check only one indexed property, such as `Source.EditorId == "..."`.

