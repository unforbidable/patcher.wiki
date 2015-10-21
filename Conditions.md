Conditions are used in various contexts, such as to specify when an effect is active or when a [Constructible Object](COBJ) is available to the player. 

### Condition Collection
A **Condition Collection** represents a collection of **Conditions** that will be evaluated together when needed.

##### Properties

Name | Description
-----|------------
`Count` | Gets the number of **Conditions** in this collection.

##### Methods

Name | Description
-----|------------
`Add(condition)` | Adds an existing **Condition** retrieved from another collection or a new **Condition** created using the [Functions Helper](Helpers#functions). 
`Remove(condition)` | Removes a **Condition** from the collection.
`Clear()` | Removes all **Conditions** from the collection.

##### Remarks
**Conditions** can be removed from a collection using the `Remove(condition)` method only during a `foreach` iteration.

### Condition
A **Condition** represents a function with parameters, operand, operator used to compare the result of the function with the specified operand and information on which object the function will be run. Conditions can be created using the [Functions Helper](Helpers#functions) and then set up using various methods.

##### Methods

Name | Description
-----|------------
`RunOnSubject()` | Causes the function to run on the subject. This is the default behavior.
`RunOnTarget()` | Causes the function to run on the target.
`RunOnCombatTarget()` | Causes the function to run on the current combat target.
`RunOnPlayer()` | Causes the function to run on the player.
`RunOn(reference)` | Causes the function to run on a reference.
`IsTrue()` | Sets the operator to `==` and the operand to `1`.
`IsFalse()` | Sets the operator to `!=` and the operand to `1`.
`IsEqualTo(float)` | Sets the operator to `==` and the operand to the specified `float` value.
`IsEqualTo(glob)` | Sets the operator to `==` and the operand to the specified [Global Variable](GLOB).
`IsNotEqualTo(float)` | Sets the operator to `!=` and the operand to the specified `float` value.
`IsNotEqualTo(glob)` | Sets the operator to `!=` and the operand to the specified [Global Variable](GLOB).
`IsLessThen(float)` | Sets the operator to `<` and the operand to the specified `float` value.
`IsLessThen(glob)` | Sets the operator to `<` and the operand to the specified [Global Variable](GLOB).
`IsLessThenOrEqualTo(float)` | Sets the operator to `<=` and the operand to the specified `float` value.
`IsLessThenOrEqualTo(glob)` | Sets the operator to `<=` and the operand to the specified [Global Variable](GLOB).
`IsGreaterThen(float)` | Sets the operator to `>` and the operand to the specified `float` value.
`IsGreaterThen(glob)` | Sets the operator to `>` and the operand to the specified [Global Variable](GLOB).
`IsGreaterThenOrEqualTo(float)` | Sets the operator to `>=` and the operand to the specified `float` value.
`IsGreaterThenOrEqualTo(glob)` | Sets the operator to `>=` and the operand to the specified [Global Variable](GLOB).
`SwapSubjectAndTarget()` | Causes the condition to swap the subject and the target when it is evaluated.
`OrNext()` | Indicates that logical `or` operation should be performed between this and the consecutive condition when the **Condition Collection** is evaluated.
`AndNext()` | Indicates that logical `and` operation should be performed between this and the consecutive condition when the **Condition Collection** is evaluated. This is the default behavior.

##### Remarks

When a condition is created with the [Functions Helper](Helpers#functions) its default state is as if the following methods where used: `RunOnSubject()`, `IsEqualTo(0)` and `AndNext()`. The methods can still be used to modify an existing conditions.

Method `RunOnPlayer()` is equivalent to `RunOn(Forms.Find(0x14))` and however many functions will run on the player reference by default since the player is the subject. 

Methods can be used in any order and when multiple methods that change the same aspect are called the changes made by the last one will be kept.

In the following example, a simple condition that verifies the player's presence in the world map is created:
```C#
// Acquire location
var tamriel = Forms.Find("TamrielLocation");
// Create new condition
var condition = Functions.GetInCurrentLoc(tamriel);
// Set up the condition
condition.RunOnPlayer();
condition.IsTrue();
// Attach the finished condition to the Target form
Target.Conditions.Add(condition);
```
Methods can be chained together in the following fashion to produce a code that may be a bit easier to read:
```C#
// Acquire location
var tamriel = Forms.Find("TamrielLocation");
// Create new condition and set it up
var condition = Functions.GetInCurrentLoc(tamriel).RunOnPlayer().IsTrue();
// Attach condition to Target
Target.Conditions.Add(condition);
```
The following is still exactly the same code, compacted on a single statement (and a single line):
```C#
Target.Conditions.Add(Functions.GetInCurrentLoc(Forms.Find("TamrielLocation")).RunOnPlayer().IsTrue());
```
> Feel free to compact your code as much as you feel comfortable but keep in mind that it could make troubleshooting a bit more difficult.

When chaining the methods together they needn't be on one single line. To improve the readability of a more complex conditions the following style can be employed:
```C#
Target.Conditions.Add(Functions.GetFactionRankDifference(Forms.Find("MyFaction"))
    .RunOnCombatTarget()
    .IsGreaterThanOrEqualTo(Forms.Find("MyGlobalValue"))
    .SwapSubjectAndTarget()
    .OrNext());
```