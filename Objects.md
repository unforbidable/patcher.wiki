### Script
**Scripts** can be attached to any [Form](Forms) that support Papyrus scripting via a [Script Collection](Collections#script-collection) that belongs to the specific [Form](Forms).

##### Properties

Name | Description
-----|------------
`Name` | Gets the name of this script.

##### Methods

Name | Description
-----|------------
`AddProperty(string, Type)` | Adds a property with a specific name and [Type](Constants#type) to this script.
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
When a new **Script** is added to a [Script Collection](Collections#script-collection) with method `Add(string)` properties are not added automatically. Properties must be added manually with method `AddProperty(string, Type)`. 

The [Type](Constants#type) of a property can be any of the following: `Type.Int`, `Type.Float`, `Type.String`, `Type.Bool`, `Type.Object`, `Type.ArrayOfInt`, `Type.ArrayOfFloat`, `Type.ArrayOfString`, `Type.ArrayOfBool`, `Type.ArrayOfObject`. 

[Types](Constants#type) `Type.Object` and `Type.ArrayOfObject` represent a pair of Alias ID and a [Form](Forms) reference, but currently Alias IDs are not used.

Methods `SetProperty` will raise an error if a value of a wrong type is being set to a property. A `float` value can be assigned to a property of `Type.Int` however the value might get truncated. 

When index `-1` is specified when adding a value to an array property the new value will be added at the end of the array:
```XML
Target.Scripts.Add("MyScript");
Target.Scripts["MyScript"].AddProperty("MyProperty", Type.ArrayOfInt);
Target.Scripts["MyScript"].SetProperty("MyProperty", 10, -1);
Target.Scripts["MyScript"].SetProperty("MyProperty", 20, -1);
Target.Scripts["MyScript"].SetProperty("MyProperty", 30, -1);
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