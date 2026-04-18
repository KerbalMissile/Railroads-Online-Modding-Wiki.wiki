

# Basic Information

This will be some basic info on what has been found out about modding RRO and how to make mods. This wiki is meant for people who already know enough about C# to make things (mods or anything else unrelated) with minimal assistance. You can also ask for help on the modding Discord (linked at the bottom) if needed.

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
- To edit game speed via code you send a simple, well known, game speed command to the game engine (UE5):

`slomo` with a number (Look at the [source code](https://github.com/KerbalMissile/RRO-Mods-KM/tree/main/TimeWarpMod) for the actual code).

All mods **MUST** have a mod.json file next to the .dll, this is how RROML recognizes the mod, what its version is, and its ID. Without it, the mod will load, but no logging will occur, in future, I may just make RROML spit out an error if no mod.json is present.

A mod.json must look like this (this one is from the Timewarp mod):
```
{
  "Id": "TimeWarpMod",
  "Name": "Time Warp Mod",
  "EntryDll": "TimeWarpMod.dll",
  "Version": "1.0.0",
  "Dependencies": []
}
```

# Best Practices

This section is just about best practices when making mods for RRO

- Please include PROPER logging inside your mod so that if something goes wrong either someone else or you can know exactly what went wrong. Do not just include "MOD NAME Failed." A simple way to do this is:
```
catch (Exception exception)
{
    context.Logger.Error("MOD_NAME_HERE failed.", exception);
}
```