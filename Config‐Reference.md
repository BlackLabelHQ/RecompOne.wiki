## Splitting the Config
A real port ends up with hundreds of entries, so you can keep the main file small with `include`:

```json
{
    "game": { "id": "SLUS-12345", "name": "MyGame", "output": "../generated" },
    "cue": "../disc/MyGame.cue",
    "funcMap": "funcmaps/main.json",
    "include": ["overlays.json", "patches/*.json", "variants/*.json"]
}
```

- `*` matches the files in that folder, sorted by name
- An included file has the same format, and only needs the lists it adds, like `{ "patches": [] }`

### Important to know

Only `functions`, `overlays`, `stubs`, `ignored`, `patches`, `relocations` and `variants` are merged, every other field is only read from the main file.

The lists keep the include order, this matters when two `pre` patches hook the same function.

## Main Fields
- `game.id` the disc id, like `SLUS-00067`
- `game.name` the game name, also the prefix of the generated classes (`MyGame_ovl`)
- `game.output` the folder the C# is written to, defaults to `./Recompiled`
- `cue` the disc
- `main` the boot executable inside the disc, when `SYSTEM.CNF` is not enough
- `funcMap` the function map of the main executable
- `elf` / `map` read the names from a decomp build instead of a function map
- `functions` extra functions to recompile, each one as `{ "address": "0x80012345", "name": "Optional" }`
- `overlays` the code loaded at runtime (see below)
- `stubs` functions (names or addresses) replaced with an empty body
- `ignored` addresses that are never treated as functions
- `patches` hooks into functions (see below)
- `variants` generated versions of functions, see [Function Variants](https://github.com/BlackLabelHQ/RecompOne/wiki/Function-Variants)
- `relocations` moves data to a new address (see below)
- `disableHle` SDK libraries that stay as recompiled code instead of using the runtime version
- `linearSweep` finds functions by scanning the code, this can read data as code, use with care
- `pointerScan` follows pointers between overlays to find more functions and jump tables, slower
- `debug` every generated function prints its name when it runs
- `addressComments` puts the original address next to each generated line
- `disasmComments` puts the original instruction next to each generated line
- `include` other config files (see above)

> `disableHle` takes library names: `libapi`, `libcd`, `libcdstream`, `libds`, `libetc`, `libgpu`, `libgte`, `libmcrd`, `libpad` and `libpress`, only use it if the runtime version breaks something, the recompiled SDK usually talks to hardware the runtime does not emulate at that level

## Overlays

```json
{ "name": "ovl", "file": "OVL.BIN", "base": "0x800A0000", "funcMap": "funcmaps/ovl.json" }
```

- `name` the id of the overlay, used by patches, variants and the generated file name, it is not used to find the data
- `file` the path inside the disc
- `base` the address it loads at
- `offset` where the overlay starts inside the file, in bytes, this is also the disc position the runtime watches to know it was loaded
- `skip` bytes to skip inside the overlay before the code starts (a header, for example)
- `size` bytes of code, defaults to the end of the file
- `lba` raw disc sector, for games without a filesystem, needs `size` and wins over `file`
- `compression` `rnc`, `gzip`, `zlib` or `konami`, the common formats are also detected automatically (up to four layers)
- `rebase` shifts the names from a map or ELF by this amount, for the same code loaded at another address
- `funcMap` / `elf` / `map` the sources of function names for this overlay
- `functions` / `stubs` / `ignored` same as the main fields, only for this overlay
- `linearSweep` / `pointerScan` override the main value for this overlay

> One file can hold several overlays at different `offset`s, and if the game loads the same code in two places you can declare it twice with different `base`s

## Patches

```json
{ "overlay": "ovl", "function": "LoadRoomLayer", "mode": "post", "target": "Recompiled.MyPatch.OnRoomLoad" }
```

- `overlay` one overlay, a list, or `*` for every overlay that has the function
- `function` the function name, a function called `OVL_Name` in the overlay `ovl` also matches `Name`
- `address` the hex address, instead of `function`
- `target` the full name of the C# method
- `mode` `pre`, `post`, `replace` (the default) or `precise`
- `afterVariant` for `pre`, runs after the function's variant instead of before it

The method signature depends on the mode:

```csharp
public static void Post(CpuContext c, IMemory m) { }
public static bool Pre(CpuContext c, IMemory m) => true;
public static void Pre(CpuContext c, IMemory m) { }
public static void Replace(CpuContext c, IMemory m) { }
```

### Important to know

When a `pre` returns false the function returns right away, so the original and the `post` patches of that function are skipped (mod hooks work differently, see [Making a Mod](https://github.com/BlackLabelHQ/RecompOne/wiki/Making-a-Mod#hooks)).

`precise` takes no target, it switches the GTE projection of the function to the high precision path (`NativeProjection`), this helps with wobbly 3D in the functions that need it.

Changing a patch list needs a rerun of the recompiler, changing only the C# behind it needs a rebuild.

## Relocations
A relocation moves an array out of a crowded area, so it can grow:

```json
{ "overlay": "ovl", "name": "enemyTable", "address": "0x80190000", "size": "0x200", "to": "0x80700000" }
```

- `overlay` the overlays where the code is rewritten, one, a list, or `*`
- `name` a name for the logs
- `address` where the data is now
- `size` the size of the data, in hex or decimal
- `to` where the data goes

The code that builds the old address with `lui`/`addiu` is rewritten to point at the new one.

> Make sure there is memory at the destination, the retail 2 MB ends at `0x80200000`, so give `PSMemory` a bigger size (see [Setting up the Runtime](https://github.com/BlackLabelHQ/RecompOne/wiki/Setting-up-the-Runtime#memory))

## Variants

```json
{ "variants": [ { "name": "text", "condition": "...", "view": "...", "functions": {}, "overlays": {} } ] }
```

Variants have their own page, see [Function Variants](https://github.com/BlackLabelHQ/RecompOne/wiki/Function-Variants).

## Command Line

```
recompone <config.json>
recompone --probe-disc <disc> [-json <out.json>] [-all]
recompone --autoconfigure <disc> -out <dir> [-name <game>] [-signatures <psyq.json>] [-sweep-all]
recompone --generate-function-file -elf <path> -map <path> -out <output.json> [-rebase <hex>]
recompone --generate-function-file -linear-sweep -disc <cue> -base <hex> (-file <path> | -lba <n> -size <hex>) -out <output.json>
    [-offset <hex>] [-skip <hex>] [-compression <name>] [-rebase <hex>]
```

> `recompone` here is `dotnet run --project RecompOne/RecompOne.Recompiler -c Release --` or if you prefered to compile it into a file