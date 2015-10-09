This tool allows automatic creation of plugin files according to predefined [rules](Rules) provided either by the user or a third party.

Rules are stored in XML files located in the Data folder and consist largely of C# source [code](Rules | Coding) that is compiled and executed at run-time.

Feel free to download the compiled tool with some demos as a mod at [nexusmods.com](http://www.nexusmods.com/skyrim/mods/70197/?).

> **!** Source files will be available the moment I figure this GIT out.

##### Usage
The tool is a console application which accepts several command line [options](Options). Unless the tool is run from `Patcher` folder in the game data folder it is necessary to specify the path to the game data folder using option `-d` or `--data` as follows:

    patcher --data="C:\Program Files\Steam\steamapps\common\skyrim\Data"

The tool can only work with (override or copy) the kind of [forms](Forms) it supports.

##### Requirements
* [.NET Framework 4.0](http://www.microsoft.com/en-us/download/details.aspx?id=17718) or higher, very likely already installed on your computer.
* [The Elder Scrolls V: Skyrim](http://store.steampowered.com/agecheck/app/72850/)