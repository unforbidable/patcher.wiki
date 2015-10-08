### Compiler Errors
Compiler errors may appear during rule compilation right after rule files were loaded. An error (red text) will appear in the console similar to example below:

    Rule compilation error in file '...' at line 103: The name 'XYZ' does not exist in the current context.

The line number (`103` in example above) refers to the line in the generated rule source code where the error occurred - not the source XML rule file. To see the rule source code open the file `...` as indicated in the error above.

The source files can be found in the following folder:

    {Data}\Patcher\Cache\{rule-set}\{plugin.ext}\

### Run-time Errors
Run-time errors appear during rule execution. The following error or similar will occur if you try to add a `null` form to a `FLST` (Form List) form:

    An error occurred while executing rule Test.esp/10-my.rules@Create_form_list: Argument cannot be null.

The error message includes the location and name of the rule if the rule that caused the error had been given a name. Even rules without name can be identified used the number after the rule file name and the rule number after `@` symbol.

Run-time errors might prove a quite difficult to solve. Look into any warning that might have appeared before the error occurred for clues.

Sometimes a look at the stack trace will help. The stack trace will appear below the error message when `fine` console logging is enabled. To enable `fine` console logging the tool needs to be run with `--consoleloglevel` [option](Options) set to `4` as follows:

    patcher --consoleloglevel=4

The stack trace will be written to the log file regardless of whether this option is used or not. A stack trace might look something like this:
```
2015.10.08 21:15:00.041622 Fine [Patcher.Rules.RuleEngine.Run] System.ArgumentNullException: Cannot add null to form collection.
Parameter name: item
   at Patcher.Rules.Proxies.FormCollectionProxy`1.Add(IForm formProxy) in ...\src\Patcher\Rules\Proxies\FormCollectionProxy.cs:line 61
   at Patcher.Rules.Compiled.Rule_0.Insert_0(Object __Source, Object __Target) in ...\data\Patcher\cache\default\Test.esp\10-my.rules@Rule_0.cs:line 34
   at Patcher.Rules.RuleRunner.DoInserts(FormProxy sourceProxy) in ...\Patcher\Rules\RuleRunner.cs:line 132
   at Patcher.Rules.RuleRunner.Run() in ...\src\Patcher\Rules\RuleRunner.cs:line 37
   at Patcher.Rules.RuleEngine.Run() in ...\src\Patcher\Rules\RuleEngine.cs:line 145
```
The most telling piece of information is probably `10-my.rules@Rule_0.cs:line 34` which tells you the error occurred while executing the first `insert` operation of the first rule in rule file `10-my.rules`. The line `34` refers to exact line in the source file.

Sometimes it is very difficult to know exactly what is going on in a complex rule code and that's where the `Debug` helper object comes in. It provides `Debug.Message()` method that allows an arbitrary text to be printed in the console and also `Debug.Assert()` method which will stop the rule execution unless a condition is met. Consider the following code:
```C#
// Find form ArmorBanditCuirass0
var form = Forms.Find("ArmorBanditCuirass0");
Debug.Assert(form != null, "ArmorBanditCuirass0 was NOT found!");
// Convert to form of type ARMO
var armor = form.AsArmo();
Debug.Assert(armor != null, "ArmorBanditCuirass0 is NOT an armor!");
// Only now you can access armor properties such as ArmorRating
Debug.Message("Armor rating is " + armor.ArmorRating);
```
Using `Debug.Assert()` is basically making sure the program will stop as soon as it detects something what should have been is not.

Note that this concept should be used to find errors in rule code only and standard conditional statements such as `if` should be used instead when appropriate:
```C#
var armor = Forms.Find("ArmorBanditCuirass0").AsArmo();
if (armor != null)
{
  // Do something fun with the armor that was found
}
else
{
  // Do something else if armor was not found
}
```
After all, `Debug` helper object functionality is disabled by default so relying on it for any other purpose than to troubleshoot a rule code is not possible. Use the `--debug` [option](Options) to enable debug mode for a specific rule as follows:

    patcher --debug="Test.esp/10-my.rules"