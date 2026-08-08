# Basic Information

This is what's been found out about modding RRO and how to actually make mods. Meant for people who already know C#, this isn't a programming tutorial. Ask on the Discord if you get stuck (link at the bottom).

This page is the normal-mod stuff, config edits, hotkeys, gameplay tweaks. Memory reading and engine internals got split off into [Making Mods (Advanced)](Making-Mods-Advanced) because it was drowning out everything else. Most people don't need that page.

# Modding Information

- Mods are C#, compiled to a .dll
- Your main class implements `IRromlMod` from `RROML.Abstractions`. RROML scans your dll for any non-abstract class implementing it and instantiates it. That's the whole discovery mechanism
- Reference `RROML.Abstractions.dll` to compile, it's tiny, lives in `RROML/RROML` after install
- Usings you'll basically always want:

```
using System;
using System.IO;
using RROML.Abstractions;
```

## IRromlMod

```
public interface IRromlMod
{
    string Id { get; }
    string Name { get; }
    string Version { get; }
    void OnLoad(IModContext context);
}
```

`Id` should be short and stable, no spaces, other mods reference it as a dependency and it's what goes in `DisabledMods`. Don't change it later, you'll orphan anyone's saved config for your mod. `Name` is just for logs. `Version` is a free string, RROML doesn't parse it. `OnLoad` runs once, that's your entry point.

## IModContext

```
public interface IModContext
{
    string GameRootPath { get; }
    string LoaderPath { get; }
    string ModsPath { get; }
    string UserGameConfigRootPath { get; }
    IModLogger Logger { get; }
    string GetConfigPath(string fileName);
    string GetUserGameConfigPath(string fileName);
}
```

`GameRootPath`/`LoaderPath`/`ModsPath` are the folders you'd expect. The two you'll actually use:

- `GetConfigPath(fileName)` — path inside `RROML/Configs/<YourModId>/`, created automatically. Your mod's own settings/state go here, don't hand-roll a path
- `GetUserGameConfigPath(fileName)` — path inside the game's own config folder (`Saved/Config/Windows` in AppData). Use for editing the game's actual settings

## IModLogger

```
public interface IModLogger
{
    void Info(string message);
    void Warn(string message);
    void Error(string message);
    void Error(string message, Exception exception);
}
```

All logging from every mod plus the loader itself lands in one file, `RROML/Logs/rroml.log`. Not per-mod. Prefix your messages or you'll get lost in everyone else's lines. Timestamped and level-tagged automatically. Don't use `Console.WriteLine`, there's no console attached, it goes nowhere.

## mod.json

Needs to sit next to your dll. Skip it and your mod loads anyway *if* it's the only dll in the folder, but no dependency resolution and nobody can disable it by name. Might make this a hard error eventually.

```
{
  "Id": "TimeWarpMod",
  "Name": "Time Warp Mod",
  "EntryDll": "TimeWarpMod.dll",
  "Version": "1.0.0",
  "Dependencies": []
}
```

`EntryDll` can be omitted if there's only one dll in the folder anyway. `Dependencies` is other mods' `Id`s that need to load first, RROML sorts by it, but a missing dependency only logs a warning, doesn't stop your mod from loading, so check for what you need yourself too.

Folder with a mod.json is the normal way to ship. A loose dll in `Mods` with no manifest also works if you really don't care about any of the above.

## Loading order and disabling mods

Dependency order, topological sort. Cycle in the dependency graph just gets a warning, not a hard failure.

`DisabledMods` in `RROML.config.json` takes folder name, mod.json `Id`, or class `Id`/`Name`, all three work. If everything a mod depends on is disabled, it gets skipped too.

## RROML.config.json

Next to `RROML.Core.dll`. Written fresh with these defaults if missing:

```
{"Enabled":true,"VerboseLogging":true,"ShowOverlay":true,"OverlayPosition":"TopLeft","DisabledMods":[]}
```

`Enabled` is the master switch, `false` and nothing loads, RROML logs it's off and stops before scanning mods. Check this first if your mod "isn't loading." `VerboseLogging` does nothing currently, it's declared but nothing reads it. `ShowOverlay`/`OverlayPosition` control the little boot-status box in the corner. `DisabledMods` is covered above.

## Talking to the game

Most common thing a mod does: edit one of the game's ini files.

```
var settingsPath = context.GetUserGameConfigPath("GameUserSettings.ini");
var text = File.ReadAllText(settingsPath);
const string oldLine = "fBrightness=2.200000";
const string newLine = "fBrightness=2.000000";
if (text.Contains(oldLine))
{
    File.WriteAllText(settingsPath, text.Replace(oldLine, newLine));
}
```

Check the old line exists before writing, don't assume. Game updates change defaults, and if `oldLine` doesn't match you just silently do nothing instead of writing garbage.

Memory reads and time-scale stuff live on the [Advanced page](Making-Mods-Advanced).

## Hotkeys

No hotkey system built in, mods poll key state on their own background thread. TimeWarpMod's version:

```
using System.Runtime.InteropServices;
using System.Threading;

var thread = new Thread(delegate() { RunLoop(context); });
thread.IsBackground = true;
thread.Name = "YourModName";
thread.Start();

private static void RunLoop(IModContext context)
{
    var wasDown = false;
    while (true)
    {
        try
        {
            var isDown = IsKeyDown(0x70); // F1
            if (isDown && !wasDown)
            {
                // do the thing
            }
            wasDown = isDown;
        }
        catch (Exception exception)
        {
            context.Logger.Error("YourModName loop failed.", exception);
        }

        Thread.Sleep(50);
    }
}

private static bool IsKeyDown(int virtualKey)
{
    return (GetAsyncKeyState(virtualKey) & 0x8000) != 0;
}

[DllImport("user32.dll")]
private static extern short GetAsyncKeyState(int virtualKey);
```

The `wasDown`/`isDown` check matters, without it your action fires every tick the key's held instead of once per press. Also check window focus before acting on a hotkey, or it'll fire while someone's alt-tabbed into Discord.

# Compiling

Plain .NET Framework class library. Build script uses csc.exe directly:

```
csc.exe /target:library /out:YourMod.dll /reference:RROML.Abstractions.dll YourMod.cs
```

`JavaScriptSerializer` for config needs `System.Web.Extensions.dll` too, this is the recommended way to do JSON since RROML itself uses it internally, so it's guaranteed available. .csproj + Visual Studio/Rider works exactly as well, csc.exe is just what the repo's build script happens to use.

(Random find: `build-managed.bat` references ExampleMod, ModsMenuMod, MenuPauseMod, RealRailroading, and BackgroundAudioMod, none of which have public source. RealRailroading has a release zip but the README says it's broken and was never pushed. Don't go hunting for that code.)

# Best Practices

Log properly, not just "MOD NAME Failed":

```
catch (Exception exception)
{
    context.Logger.Error("MOD_NAME_HERE failed.", exception);
}
```

Wrap loop iterations individually, one bad exception shouldn't kill the loop for the rest of the session:

```
while (true)
{
    try
    {
        // per-tick logic
    }
    catch (Exception exception)
    {
        context.Logger.Error("MOD_NAME_HERE loop failed.", exception);
    }

    Thread.Sleep(50);
}
```

Use `context.GetConfigPath` for settings, write sane defaults on first run instead of crashing on a missing file.

Other stuff:
- Focus-check before acting on input
- Name your background threads, `IsBackground = true`
- Don't trust that a listed dependency actually loaded, check yourself
- Give the game a few seconds after `OnLoad` before assuming anything's ready, mods boot alongside the game itself, not after it