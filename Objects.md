### Effect
**Effects** can be attached to [Form](Forms) that support customized effects via an [Effect Collection](Collections#effect-collection) that belongs to the specific [Form](Forms), such as [Potions](ALCH). 

##### Properties

Name | Description
-----|------------
`BaseEffect` | Gets or sets the base [Magic Effect](MGEF) of this custom effect.
`Magnitude` | Gets or sets `float` value that determines the magnitude of this custom effect.
`Area` | Gets or sets `int` value that determines the area of effect of this custom effect.
`Duration` | Gets or sets `int` value that determines the duration of this custom effect.
`Conditions` | Gets or sets the [Condition Collection](Conditions#condition-collection) associated with the custom effect.

##### Remarks
**Effects** can be created using the [Engine](Helpers#engine) helper method `Engine.CreateEffect(Form, float, int, int)`. When a new custom effect has been created, [Conditions](Conditions) can be added to it, if desired. And finally, the new effect can be added to an [Effect Collection](Collections#effect-collection) associated with the `Target` form.

### Script
**Scripts** can be attached to any [Form](Forms) that support Papyrus scripting via a [Script Collection](Collections#script-collection) that belongs to the specific [Form](Forms).

##### Properties

Name | Description
-----|------------
`Name` | Gets the name of this script.

##### Methods

Name | Description
-----|------------
`AddProperty(string, Types)` | Adds a property with a specific name and [Types](Constants#types) to this script.
`SetProperty(string, int)` | Sets the value of a scalar property with a specific name.
`SetProperty(string, string)` | Sets the value of a scalar property with a specific name.
`SetProperty(string, float)` | Sets the value of a scalar property with a specific name.
`SetProperty(string, bool)` | Sets the value of a scalar property with a specific name.
`SetProperty(string, Form)` | Sets the value of a scalar property with a specific name.
`SetProperty(string, int, int)` | Sets a value of an array property with a specific name, at a given index, or appends the value at the end, if index is `-1`.
`SetProperty(string, string, int)` | Sets a value of an array property with a specific name, at a given index, or appends the value at the end, if index is `-1`.
`SetProperty(string, float, int)` | Sets a value of an array property with a specific name, at a given index, or appends the value at the end, if index is `-1`.
`SetProperty(string, bool, int)` | Sets a value of an array property with a specific name, at a given index, or appends the value at the end, if index is `-1`.
`SetProperty(string, Form, int)` | Sets a value of an array property with a specific name, at a given index, or appends the value at the end, if index is `-1`.
`ResetProperty(string)` | Resets a property so that the default value will be used.

##### Remarks
When a new **Script** is added to a [Script Collection](Collections#script-collection) with method `Add(string)` properties are not added automatically. Properties must be added manually with method `AddProperty(string, Types)`. 

The [Type](Constants#types) of a property can be any of the following: `Types.Int`, `Types.Float`, `Types.String`, `Types.Bool`, `Types.Object`, `Types.ArrayOfInt`, `Types.ArrayOfFloat`, `Types.ArrayOfString`, `Types.ArrayOfBool`, `Types.ArrayOfObject`. 

[Types](Constants#types) `Type.Object` and `Types.ArrayOfObject` represent a pair of Alias ID and a [Form](Forms) reference, but currently Alias IDs are not used.

Methods `SetProperty` will raise an error if a value of a wrong type is being set to a property. A `float` value can be assigned to a property of `Types.Int` however the value might get truncated. 

When index `-1` is specified when adding a value to an array property the new value will be added at the end of the array:
```C#
Target.Scripts.Add("MyScript");
Target.Scripts["MyScript"].AddProperty("MyProperty", Types.ArrayOfInt);
Target.Scripts["MyScript"].SetProperty("MyProperty", 10, -1);
Target.Scripts["MyScript"].SetProperty("MyProperty", 20, -1);
Target.Scripts["MyScript"].SetProperty("MyProperty", 30, -1);
```

A script can also be create first with [Engine](Helpers#engine) method `Engine.CreateScript()`, have its properties set up and then added:
```C#
var myScript = Engine.CreateScript("MyScript");
myScript.AddProperty("MyProperty", Types.ArrayOfInt);
myScript.SetProperty("MyProperty", 10, -1);
myScript.SetProperty("MyProperty", 20, -1);
myScript.SetProperty("MyProperty", 30, -1);
Target.Scripts.Add(myScript);
```

Methods can be chained together in the following fashion to produce a code that may be a bit easier to read:
```C#
var myScript = Engine.CreateScript("MyScript")
    .AddProperty("MyProperty", Types.ArrayOfInt)
    .SetProperty("MyProperty", 10, -1)
    .SetProperty("MyProperty", 20, -1)
    .SetProperty("MyProperty", 30, -1)
target.Scripts.Add(myScript);
```
The following is still exactly the same code, compacted into a single statement:
```C#
target.Scripts.Add(Engine.CreateScript("MyScript")
    .AddProperty("MyProperty", Types.ArrayOfInt)
    .SetProperty("MyProperty", 10, -1)
    .SetProperty("MyProperty", 20, -1)
    .SetProperty("MyProperty", 30, -1));
```

### Object Bounds
**Object Bounds** specify the dimension of an object.

##### Properties

Name | Description
-----|------------
X1 | Gets or sets the negative X dimension.
Y1 | Gets or sets the negative Y dimension.
Z1 | Gets or sets the negative Z dimension.
X2 | Gets or sets the positive X dimension.
Y2 | Gets or sets the positive Y dimension.
Z2 | Gets or sets the positive Z dimension.