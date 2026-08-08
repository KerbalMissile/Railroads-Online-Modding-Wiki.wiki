# Advanced Modding

For the mods that need to go past config files. Memory reads, engine internals. If you haven't read [Making Mods](Making-Mods) yet, go do that first, this assumes you already know `IRromlMod`/`IModContext`.

Nothing here is required. TimeWarpMod uses two of these functions. UEBridgeMod uses almost all of them. SlightlyBetterVisuals uses none of it.

## How RROML gets into the game

The native half is a DLL literally named `XINPUT1_3.dll`, dropped into `arr/Binaries/Win64`. Windows loads DLLs from a program's own folder before System32, so the game picks up RROML's fake one. Standard proxying trick, nothing exotic.

Every real XInput call the game makes gets forwarded to the actual System32 dll after RROML's proxy is done with it, so controller support works exactly like normal and nothing looks different from outside. First XInput call triggers the boot: loads `mscoree.dll`, spins up the CLR via `CLRCreateInstance`/`ICLRRuntimeHost`, calls `RROML.Core.Bootstrap.InitializeForProxy`. Same boot path as everything else, just triggered from native code. Only runs once, guarded flag on the C# side.

Point is, your mod runs inside the actual game process. Not a helper, not a sandbox. That's why the reads below work with zero injection effort on your part, and also why an unhandled exception on your mod's thread can take the whole game down with it. `OnLoad` needs the same try/catch discipline as a loop body.

## Native exports

Small memory-scanning toolkit exported from the same `XINPUT1_3.dll`, on top of the XInput forwarding. Any mod can P/Invoke it. UEBridgeMod is the reference implementation, worth reading its source next to this table.

```
[DllImport("XINPUT1_3.dll", CallingConvention = CallingConvention.StdCall, CharSet = CharSet.Ansi, EntryPoint = "RROML_FindPatternA")]
private static extern bool FindPatternNative(string idaPattern, bool textSectionOnly, out ulong address);

public static bool FindPattern(string idaPattern, bool textSectionOnly, out ulong address)
{
    try { return FindPatternNative(idaPattern, textSectionOnly, out address); }
    catch { address = 0; return false; }
}
```

TimeWarpMod declares its two exports plainer, `Winapi`/`ExactSpelling`, no wrapper. Both work. UEBridgeMod's version just holds up better once you're calling a dozen of these instead of two.

| Export | Does |
|---|---|
| `RROML_GetMainModuleInfo(out ulong baseAddress, out uint imageSize)` | base + size of the exe module |
| `RROML_FindPatternA(string idaPattern, bool textSectionOnly, out ulong address)` | byte pattern scan, IDA-style, `?`/`??` wildcards, e.g. `"48 8D 05 ? ? ? ? C6 05"` |
| `RROML_FindAsciiString` / `RROML_FindWideStringW` | substring search, ASCII or UTF-16 |
| `RROML_FindAddressValueRefs(ulong target, ulong[] out, uint max)` | finds pointer slots holding a given address |
| `RROML_FindRipRelativeCodeRefs` / `...InRange` | finds instructions referencing an address via RIP-relative operand |
| `RROML_ResolveRipRelativeTarget` | turns instruction + displacement into the absolute address it points at |
| `RROML_FindRipRelativeLeaXref` | first code ref only, shortcut over the above |
| `RROML_FindLikelyFunctionStart` | walks backward from mid-function to guess where it actually starts |
| `RROML_ReadQword` / `RROML_ReadMemory` | bounds-checked reads, bad address returns false instead of crashing |
| `RROML_SetOverlayStatusW` / `RROML_SetOverlayPosition` | native side of the boot overlay, ignore this one |
| `RROML_SetTimeScale` / `RROML_GetTimeScale` | what TimeWarpMod uses |

Also, heads up: UEBridgeMod P/Invokes something called `RROML_FindAllAsciiStrings` that doesn't actually exist in the dll. Not in the .def, no implementation in the proxy source. Fails silently through the try/catch, just does nothing. Haven't fixed it yet.

Bad addresses come back empty, not a crash. Doesn't mean the data you get back is meaningful though.

## UEBridgeMod

Standalone mod, install it and read its output, don't write against it directly.

On load it scans every pak/ini/exe/dll in the game folder for gameplay-looking strings, `/Game/` paths, `.uasset` refs, keywords like `Train`/`Traction`/`Sander`, `SM_`/`BP_` prefixes. Not disassembly, just string fishing.

Separately, and this is the part that actually matters, it pattern-scans the exe for two Unreal Engine globals, `FNamePool` and `GUObjectArray`. Find both and you can read live object state out of memory instead of static file contents. It also searches for a fixed list of known-relevant symbol names (`OnMainMenuOpened`, `slomo`, `CheatManager`, etc), and for each hit walks two hops: what code references the string directly, and separately whether there's a pointer variable holding the string's address, and what references that pointer. Hits get scored, `OnMainMenuOpened`/`OpenMainMenuAction` score highest, and the winner becomes `PrimaryHookHint` in the output.

Once `GUObjectArray` resolves, a second thread walks it live looking for object names matching a shorter list (`MainMenu`, `Train`, `FrameCar`...). First pass waits 15 seconds to let the game actually finish loading.

Three files, all under `RROML/Configs/UEBridgeMod/`:

- `uebridge-paks.json` — raw dump, everything it found, biggest and messiest
- `uebridge-watchlist.json` — same strings sorted into buckets (RollingStock, Track, Industry, Physics, Save, Asset, plus a small Focus bucket for the highest-signal ones). Start here
- `uebridge-state.json` — live, updates ~once a second. Whether the engine globals resolved, current `Status` (`TargetsMissing`/`TargetsDiscovered`/`HookCandidatesReady`/`EngineGlobalsDiscovered`), `PrimaryHookHint`, current menu, live object matches

Workflow: install it, let the game run a bit, grep the watchlist for whatever you're chasing, cross-check against the state file while the game's actually running to confirm it's live and not just a dead string in a pak somewhere.

## Also

- Resolved addresses aren't stable across updates or even relaunches, don't cache them to disk and trust them forever
- In-process means in-process, a crash here takes the game with it, no safety net
- Check `uebridge-watchlist.json` before writing your own string scanner, it might already be in there