When rules are compiled from XML the content of XML elements is used as the bodies of the new methods. Compiled methods are the executed when the rule is run.

`where` rule property is compiled into a method that accepts the argument `Source` and returns true or false. However, the property value consists only of the expression without a `return` statement and without `;` at the end, for example:

    <where>
    Source.HasKeyword("LightArmor")
    </where>
