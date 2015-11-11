This tool allows automatic creation of plugin files according to predefined [rules](Rules) provided either by the user or a third party.

Rules are stored in XML files located in the Data folder and consist largely of C# source [code](Coding) that is compiled and executed at run-time.

Feel free to download the compiled tool with some demos as a [Skyrim](http://www.nexusmods.com/skyrim/mods/70197/?) or a [Fallout 4](http://www.nexusmods.com/fallout4/mods/16/?) mod.

##### Usage
The tool is a console application which accepts several command line [options](Options). Unless the tool is run from `Patcher` folder in the game data folder it is necessary to specify the path to the game data folder using option `-d` or `--data` as follows:

    patcher --data="C:\Games\Steam\steamapps\common\skyrim\Data"

The tool can only override, copy and create the kind of [forms](Forms) it supports.

##### Documentation
This wiki provides general information about this tool and how to use it.

For specific implementation and API references please visit the [Skyrim](http://unforbidable.github.io/patcher/skyrim/index.html) or [Fallout4](http://unforbidable.github.io/patcher/fallout4/index.html) reference index. Pages on that site are automatically generated and are based on the actual Engine source code and the embedded XML documentation. 

##### Requirements
* [.NET Framework 4.0](http://www.microsoft.com/en-us/download/details.aspx?id=17718) or higher, very likely already installed on your computer.

##### Tools and resources
* [Creation Kit](http://www.creationkit.com/)
* [Unofficial Elder Scrolls Pages](http://www.uesp.net/wiki/Tes5Mod:Main_Page)
* [TES5Edit](http://www.nexusmods.com/skyrim/mods/25859/)