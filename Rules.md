Rules are stored in XML files called rule files. Multiple rule files may be associated with a plugin and multiple rules may be stored in a single rule file. The order in which rules are run depends on the plugin load order, file name and position in the rule file.

The tool will look for rules using the following path and pattern: `{DataFolder}/Patcher/rules/{RuleSet}/{plugin.ext}/*.rules`

By default, a folder named `Data` located where the tool is installed will be used as the Data Folder and rule set named `default` will be used as the rule set to run, but another data folder and rule set name may be specified via command line options. Note that only folders named after active plugins will be run.

Each rule may contain the following properties:

 • `FROM` informs the engine which type of forms will be queried, e.g. GLOB, ARMO, ALCH. When `FROM` property is not provided the rule will run only once, which is handy for creating new forms from scratch (not by making copies of existing forms). Note that when `FROM` property is not provided properties `WHERE`, `SELECT` and `UPDATE` properties are ignored.

 • `WHERE` specifies the criteria on which forms are queried, e.g. `Source.HasKeyword("ArmorLight")`. When `WHERE` property is not provided the rule will run on all forms of type specified by the `FROM` property.

 • `SELECT` makes no actual change and can be used for debugging or to tag a form for further processing.

 • `UPDATE` overrides an existing form or edits the form if it has been already overridden during an update operation of a previous rule. 

 • `INSERT` creates a new form either based on an existing form or entirely form scratch. The type of the new form has to be specified as well. A rule may contain any number of `INSERT` properties.

The value of `WHERE`, `SELECT`, `UPDATE` and `INSERT` is an actual C# code which is checked for anything potentially dangerous and basically restricted to manipulate the form content only.
