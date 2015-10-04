There is several kinds of lists that share the same functionality and differ only in the kind of item they contain. Lists may contain primitive values (such is `int` or `sting`), forms of mixed or a specific type, and various structures (such as `Effect` entries in `ALCH` forms).

Methods and properties:
* `int Count` - Gets the number of items in the list.
* `bool Contains(var item)` - Checks whether an item is in the list or not.
* `void Add(var item)` - Adds an item to the list. Some lists may complain when added item is already in the list.
* `bool Remove(var item)` - Removes an item from the list. Method returns `true` on success and `false` on failure.

Lists can be iterated using the `foreach` statement:

    // Tag all armatures used by this armor
    foreach (var armature in armor.Armatures)
    {
      armature.Tag("Used by armor: " + armor.Name);
    }

List items can be removed during an iteration:

    // Remove an unwanted effect from the potion
    var unwantedEffect = Forms.Find("BadEffect");
    foreach (var effect in potion.Effects)
    {
      if (effect.BaseEffect == unwantedEffect)
        potion.Effects.Remove(effect);
    }