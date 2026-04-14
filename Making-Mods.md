

# Basic Information

This will be some basic info on what has been found out about modding RRO and how to make mods. This wiki is meant for people who already know enough about C# to make things (mods or anything else unrelated) with minimal assistance.

# Modding Information

- Mods are coded in C#
- Mods must be compiled from C# into a .dll to function
- ALL MODS must use these 3 references at the least for it to function:
```
using System;
using System.IO;
using RROML.Abstractions;
```
- To edit the .ini files in your local appdata through a mod, just use a simple few lines to get the config path and replace the line:
Finding the file:

`var settingsPath = context.GetUserGameConfigPath("GameUserSettings.ini");`

To edit the file:
```
var text = File.ReadAllText(settingsPath);
const string oldLine = "fBrightness=2.200000";
const string newLine = "fBrightness=2.000000";
```