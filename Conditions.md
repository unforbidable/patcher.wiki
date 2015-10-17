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

