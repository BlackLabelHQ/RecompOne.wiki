## Requirements
- The dotnet 10 SDK
- The game disc as `.cue`/`.bin`
- Optionally: a decompilation of the game, as a source of function names

> Without a decomp the recompiler can still find the functions and name the SDK ones, but there will be more work to do by hand

## Project Layout
A port lives in its own folder, with RecompOne as a git submodule, and its structure should look like the following:

```
MyPort/
    RecompOne/
    config/
        mygame.json
        funcmaps/
        patches/
    patches/
    disc/
    generated/
    Program.cs
    MyPort.csproj
```

`config/mygame.json` the config that drives the recompiler
`config/funcmaps/` the function maps, one per overlay
`config/patches/` patch lists, loaded with `include`
`patches/` the C# patches
`disc/` the game disc
`generated/` the recompiled C#

> Add `disc/` and `generated/` to your `.gitignore`, the disc is copyrighted and `generated/` is derived from it, so regenerate it from the disc (or in CI) instead of committing it

The project file references the runtime and the interface:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <NoWarn>0162</NoWarn>
    <DefaultItemExcludes>$(DefaultItemExcludes);RecompOne/**</DefaultItemExcludes>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="RecompOne/RecompOne.Runtime/RecompOne.Runtime.csproj" />
    <ProjectReference Include="RecompOne/RecompOne.UI/RecompOne.UI.csproj" />
    <ProjectReference Include="RecompOne/RecompOne.UI.BigPicture/RecompOne.UI.BigPicture.csproj" />
  </ItemGroup>
</Project>
```

`DefaultItemExcludes` keeps the submodule's files out of your project, they already come from the project references
`NoWarn 0162` hides the unreachable code warnings, the generated code has many of them

> Remove the BigPicture reference if you only want the desktop interface

## Starting From the Disc
Before writing a config by hand, you can ask the recompiler what is on the disc:

```
dotnet run --project RecompOne/RecompOne.Recompiler -c Release -- --probe-disc disc/MyGame.cue
```

`--probe-disc` lists every file as executable, rawcode, media or data, and will not write anything
`-json <out.json>` saves the result to a file
`-all` lists every file, instead of only code files

Then you can let it write a first config:

```
dotnet run --project RecompOne/RecompOne.Recompiler -c Release -- --autoconfigure disc/MyGame.cue -out config
```

`--autoconfigure` finds the boot executable, sweeps each overlay for functions, names the PsyQ functions with the signature bank, and writes a config and the function maps into `-out`
`-name <game>` sets the config file name and `game.name`
`-signatures <psyq.json>` uses a different signature bank
`-sweep-all` sweeps every overlay, instead of only the ones detected as code

> Overlays where it could not find the load address will be listed instead of guessed, you have to fill in their `base` yourself

## The Config File
The config is a JSON file that tells the recompiler what to read and where to write, a minimal config looks like this:

```json
{
    "game": { "id": "SLUS-12345", "name": "MyGame", "output": "../generated" },
    "cue": "../disc/MyGame.cue",
    "funcMap": "funcmaps/main.json",
    "overlays": [],
    "include": ["patches/*.json"]
}
```

`game.name` the game name, also used as the prefix of the generated classes (`MyGame_main`, `MyGame_ovl`)
`game.output` the output folder, relative to the config
`cue` the disc
`funcMap` the function map of the main executable. `elf` and/or `map` read a decomp build directly instead
`main` the boot executable, when `SYSTEM.CNF` is not enough
`overlays` the other code files the game loads
`include` additional config files, whose lists are merged into this one

All fields are listed in the [Config Reference](https://github.com/BlackLabelHQ/RecompOne/wiki/Config-Reference).

### Overlays
An overlay is a piece of code that gets loaded in and out of memory as needed, most PS1 games split their code into several overlays that load over each other, each one is declared like this:

```json
"overlays": [
    { "name": "ovl", "file": "OVL.BIN", "base": "0x800A0000", "funcMap": "funcmaps/ovl.json" }
]
```

`name` the id used by patches and in the generated file name. It does not need to match the file name
`file` the path of the overlay inside the disc
`base` the load address
`funcMap` / `elf` / `map` the sources of function boundaries and names

For overlays that are not plain files on the disc use `lba`, `offset`, `skip` and `size`, compressed overlays use `compression` (`rnc`, `gzip`, `zlib` or `konami`), the common formats will also be detected automatically.

> The runtime finds out which overlay is loaded by itself, by watching the CD reads and the first write into the overlay region

## Function Maps
The recompiler needs to know where the functions start, and if possible what they are called, it reads this from a function map, which is a JSON file that maps addresses to names.

### From a Decomp
You can point `elf` and/or `map` at the decomp build and the recompiler will read them on every run, but this ties your port to the decomp, so prefer generating the map once and committing it:

```
dotnet run --project RecompOne/RecompOne.Recompiler -c Release -- --generate-function-file -elf mygame.elf -map mygame.map -out config/funcmaps/main.json
```

`-rebase <hex>` shifts the addresses, for overlays that load at a different address than the ELF

> Generate one file per overlay

### Without a Decomp
`--autoconfigure` already does this for you, but you can also sweep a single overlay by hand:

```
dotnet run --project RecompOne/RecompOne.Recompiler -c Release -- --generate-function-file -linear-sweep -disc disc/MyGame.cue -base 0x800A0000 -file OVL.BIN -out config/funcmaps/ovl.json
```

`-linear-sweep` requires `-disc`, `-base`, and either `-file` or `-lba` with `-size`
`-offset`, `-skip`, `-size` and `-rebase` take hex values. `-compression` takes a format name, as in the config

You can also use `linearSweep: true` in the config (globally or per overlay), so the recompiler will scan on every run, but a committed map is faster, does not change between runs, and lets you rename the functions as you figure out what they do.

> A patch on `HitDetection` in the overlay `ovl` also matches a function called `OVL_HitDetection`, so you can keep the prefix decomps use

### Important to know

Be aware that a sweep can read data as code, so if an overlay behaves oddly check its map first.

Functions missed by the sweep (usually functions only called through pointers) go in `functions`.

## SDK Functions
Games call the PsyQ SDK (libgpu, libcd, libpad and so on), the runtime has its own version of most of it, and when your function map has the real SDK names the recompiler will send the calls to the runtime automatically.

Without a decomp the names come from the signature bank, some SDK functions are identical byte by byte and only differ in what they call (`CdSync` and `CdReady` for example), so a wrong name can mislabel a whole group, if the game hangs somewhere that looks like SDK code check those names first.

The functions the signature bank could not name will stay generic, you have to route them to the runtime yourself with a `replace` patch.

> To keep an entire library as recompiled code, list it in `disableHle`

## Recompiling
1. Build the recompiler:
   ```
   dotnet build RecompOne/RecompOne.Recompiler -c Release
   ```
2. Run it on the config:
   ```
   dotnet run --project RecompOne/RecompOne.Recompiler -c Release --no-build -- config/mygame.json
   ```
3. Build the port:
   ```
   dotnet build MyPort.csproj -c Release
   ```

The recompiler writes the C# into `generated/`, including `Entry.cs`, which mounts the disc, registers the overlays, loads the mods and starts the game, but `Program.cs` is yours to write, the smallest one looks like this:

```csharp
using RecompOne.Runtime.Memory;
using Recompiled;

RecompOne.Runtime.Runtime.UserInterface = new RecompOne.UI.ImGuiInterface();
RecompOne.Runtime.Runtime.Run(() => Entry.Run(new PSMemory(), args.Length > 0 ? args[0] : null, "MyGame"));
return 0;
```

`Runtime.Run` starts the game on a separate thread and keeps the window on the main thread
The disc path is optional, without it the runtime will use the last disc the player picked, and ask for one on the first boot

See [Setting up the Runtime](https://github.com/BlackLabelHQ/RecompOne/wiki/Setting-up-the-Runtime) for everything else you can do in `Program.cs`.

> Changing a patch only needs a rebuild, changing the config needs a rerun of the recompiler

### Release Builds
Publish with ReadyToRun, so the game will start with native code instead of waiting for the JIT, without it the frame times are much less stable in the first seconds of every new area:

```
dotnet publish MyPort.csproj -c Release -r linux-x64 --self-contained false -p:PublishReadyToRun=true -p:NoWarn=0162
```

> You need one publish per RID (`win-x64`, `linux-x64`, `osx-arm64` and so on), SymphonyRecomp's `.github/workflows/release.yml` does all of this in CI

## Patches
A patch is a C# method that will run around a game function, write the method in `patches/`:

```csharp
using RecompOne.Runtime.Context;
using RecompOne.Runtime.Memory;

namespace Recompiled;

public static class MyPatch
{
    public static void OnRoomLoad(CpuContext c, IMemory m)
    {
        //custom code goes here
    }
}
```

Then wire it in the config:

```json
{
    "overlay": "ovl",
    "function": "LoadRoomLayer",
    "mode": "post",
    "target": "Recompiled.MyPatch.OnRoomLoad"
}
```

`overlay` the overlay of the function. Also accepts a list, or `*` for every overlay that has the function
`function` the function name (or `address` with a hex value)
`target` the full name of the C# method
`mode` one of the following:

`pre` runs **before** the function, if it returns false the original function will be skipped, a void pre defaults to returning true
`post` runs **after** the function
`replace` replaces the function completely
`precise` takes no target, it makes the function use the high precision GTE path

> If you only need to change a few things inside a function, use a [function variant](https://github.com/BlackLabelHQ/RecompOne/wiki/Function-Variants) instead of copying it into a `replace`

The function arguments are in registers A0 through A3, and the return value is placed in V0.

To call a game function from a patch, see [Calling Game Functions](https://github.com/BlackLabelHQ/RecompOne/wiki/Making-a-Mod#calling-game-functions).

## Troubleshooting
`debug` in the config makes every generated function print its name when it runs, so the last lines before a hang show where it stopped (it is slow and very noisy, so turn it off after)
`addressComments` and `disasmComments` add the original address and instruction next to each generated line

### Important to know

A call to an address with no function means the map is missing one, add it to `functions` and recompile.

A crash right after an overlay loads usually means a wrong `base`, `offset` or `skip`.

The runtime logs overlay loads, CD reads and disc checks to the console, so run the port from a terminal while working on it.

## Next Steps
- [Config Reference](https://github.com/BlackLabelHQ/RecompOne/wiki/Config-Reference)
- [Setting up the Runtime](https://github.com/BlackLabelHQ/RecompOne/wiki/Setting-up-the-Runtime)
- [Function Variants](https://github.com/BlackLabelHQ/RecompOne/wiki/Function-Variants)
- [Making a Mod](https://github.com/BlackLabelHQ/RecompOne/wiki/Making-a-Mod)