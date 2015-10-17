Conditions are used in various contexts, such as to specify when an effect is active or when a [Constructible Object](COBJ) is available to the player. 

### Condition Collection
A **Condition Collection** represents a collection of **Conditions**.

##### Propterties

Name | Description
-----|------------
`Count` | Gets the number of [Scripts](Objects#script) in this collection.

##### Methods

Name | Description
-----|------------
`Add(condition)` | Adds an existing **Condition** retrieved from another collection or a new **Condition** created using the **Conditions** helper class. 
`Remove(condition)` | Removes a **Condition** from the collection.
`Clear()` | Removes all **Conditions** from the collection.

##### Remarks
**Conditions** can be removed from a collection using the `Remove(condition)` function only during a `foreach` iteration.

### Condition
A **Condition** represents a function with parameters, operand (value to compare with), operator used to compare the operand and the value returned from the function and information on which object the function will be run. Conditions are created with the **Condition** helper and set up with various methods.

##### Methods

Name | Description
-----|------------
`RunOnSubject()` | Causes the function to run on the subject. This is the default behavior.
`RunOnTarget()` | Causes the function to run on the target.
`RunOnCombatTarget()` | Causes the function to run on the current combat target.
`RunOn(reference)` | Causes the function to run on a reference.
`IsTrue()` | Sets the operator to `==` and operand to `1`.
