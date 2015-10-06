This tool allows automatic creation of plugin files according to predefined [rules](Rules) provided either by the user or a third party.

Rules are stored in XML files located in the Data folder and consist largely of C# source [code](Rules | Coding) that is compiled and executed at run-time.

The tool is a console application which accepts several command line [options](Options). Unless the tool is run from the game folder is is necessary to specify the path to the game data folder using option `-d` or `--data` as follows:

    patcher --data="C:\Program Files\Steam\steamapps\common\skyrim\Data"

Note that the tool can only override or copy the kind of forms it supports. Supported forms for The Elder Scrolls V: Skyrim are listed [here](Skyrim | Supported Forms).