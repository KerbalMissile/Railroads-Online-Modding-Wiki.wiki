

# Basic Information

This will be some basic info on what has been found out about modding RRO and how to make mods.

# Modding Information

- Mods are coded in C#
- Mods must be compiled from C# into a .dll to function
- ALL MODS must use these 3 references at the least for it to function:
```
using System;
using System.IO;
using RROML.Abstractions;
```