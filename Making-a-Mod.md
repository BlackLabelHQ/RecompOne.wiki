Mods are shipped as C# source, the port will compile them on startup, so there is no build step on your side!

## Requirements
- A text editor of your preference
- Optionally: the dotnet SDK

## Mod Layout
The mod is placed in the `mods/` directory, and its structure should look like the following:

```
mods/
    mymod/
        mod.json
        mod-icon.png
        source/
            MyMod.cs
```

All cs files will be compiled automatically, `source/` is just a convention.
You can also package your mod as a zip with the same structure.

## Manifest
The mod.json is the `manifest` file, it defines the information of the mod, and it should be structured as follows:

```json
{
    "id": "mymod",
    "name": "My Mod",
    "version": "1.0.0",
    "author": "you",
    "description": "what the mod does",
    "defaultEnabled": false,
    "dependencies": []
}
```

`id` must be unique, mods are identified by it, so if another mod uses the same id it will be ignored
`name` what is shown in the mod menu
`dependencies` the list of mod IDs that should be loaded and enabled before this mod
`defaultEnabled` if this mod should enable itself after installing

## The Mod Class
Any class that implements `IMod` will be loaded and instantiated:

```csharp
using RecompOne.Runtime.Modding;

public class MyMod : IMod
{
    public void OnLoad()
    {
    }

    public void OnUnload()
    {
    }

    public void DrawSettings()
    {
    }
}
```

`OnLoad` runs once when the mod gets activated
`OnUnload` runs once when the mod is deactivated
`DrawSettings` renders the mod's UI elements in its page (see [Settings](#settings) further below)

> Only `OnLoad` is mandatory

Players can disable a mod without restarting the game, so everything you register in `OnLoad` must be cleared in `OnUnload`, otherwise it will keep running. Hooks are removed automatically.

## Hooks
A hook is a method that will run around the game's functions, to create one use the following function attributes:

```csharp
using RecompOne.Runtime.Context;
using RecompOne.Runtime.Memory;
using RecompOne.Runtime.Modding;

public class MyMod : IMod
{
    public void OnLoad() { }

    [PostHook("dra", "LoadRoomLayer")]
    public static void OnRoomLoad(CpuContext c, IMemory m)
    {
        //custom code goes here
    }
}
```

> The overlay and function names come from the port's config and function maps, if you do not know them you can use the addresses directly (see further below)

`PreHook` runs **before** the function, if it returns false the original function will be skipped, a void prehook defaults to returning true (never skips the function)
`PostHook` runs **after** the function
`Replace` runs in place of the function, if you add an `Action<CpuContext, IMemory>` as the first parameter you get the original function, so it can be called if you need it

```csharp
[Replace("dra", "SomeFunction")]
public static void MyVersion(Action<CpuContext, IMemory> orig, CpuContext c, IMemory m)
{
    //code before the original
    orig(c, m);
    //code after the original
}
```

As mentioned above, you can also use the address directly:

```csharp
[PreHook("dra", Address = 0x800FE044)]
```

### Important to know

When multiple mods hook the same function, every prehook will run (even if one of them returns false, and if it does the function will be skipped), and every posthook will run too, even if the original was skipped.

Only one replace can own a function at a time, if more than one mod tries to replace the same function the first one will win, and the others will be logged and ignored, a priority system will be added in the future.

Hook methods must be static.

A single method can have more than one attribute and hook several functions.

The function arguments are in registers A0 through A3, and the return value is placed in V0.

Keep in mind that the recompiled code is a mirror of the assembly, so modding in this environment is more similar to rom hacking than source modding, if a decompilation is available you can use it as a reference to better understand the code.

Wrappers can make this process much easier (see [Wrappers](#wrappers) further below).

## Calling Game Functions
To call a game function you have to:

1. Save the CPU context with `Snapshot()`.
2. Set the arguments in A0 through A3.
3. Call the function through the dispatcher.
4. Read the return value from V0.
5. Restore the context with `Restore()`.

```csharp
using RecompOne.Runtime.Dispatch;

var snap = c.Snapshot();
c.A0 = 0x12;
Dispatcher.Call(c, m, 0x800FE044);
uint ret = c.V0;
c.Restore(snap);
```

> Always restore the context, the hook uses the same CPU context the game is running on, so leaving the registers dirty will break whatever the game was executing when the hook ran

Outside of a hook (when clicking a menu, for example) you can use `RecompOne.Runtime.Runtime.Cpu` and `RecompOne.Runtime.Runtime.Mem`.

### Important to know

Be aware that code outside of a hook runs on the main thread while the game keeps running on its own thread, so keep the writes small there.

## Events
Events are dispatched by the runtime and by the port, listening to them is usually simpler than hooking a function:

```csharp
using RecompOne.Runtime.Events;

public void OnLoad()
{
    Event.AddListener<VSyncEvent>(OnVSync);
}

public void OnUnload()
{
    Event.RemoveListener<VSyncEvent>(OnVSync);
}

static void OnVSync(VSyncEvent e)
{
    //runs once per frame
}
```

> Ports can declare their own events, so check what the port exposes, the runtime events are listed in the [Runtime API](https://github.com/BlackLabelHQ/RecompOne/wiki/Runtime-API#events)

## Settings
Options are created with `Options`, and will be saved to the player's `settings.json` automatically:

```csharp
using RecompOne.Runtime.Config;
using RecompOne.UI;

public class MyMod : IMod
{
    static readonly Option<bool> Enabled = Options.Bool("mods.mymod.enabled", true);
    static readonly Option<float> Speed = Options.Float("mods.mymod.speed", 1f);

    public void OnLoad() { }

    public void DrawSettings()
    {
        var on = Enabled.Value;
        if (Ui.Toggle("Enabled", ref on)) Enabled.Value = on;

        var speed = Speed.Value;
        if (Ui.Slider("Speed", ref speed, 0.5f, 2f)) Speed.Value = speed;
    }
}
```

`Options.Bool`, `Options.Int`, `Options.Float`, `Options.String` and `Options.Enum` create an option with a key and a default value
`Value` reads and writes the option
`Changed` is called when the value changes

> Prefix your keys with the mod id so two mods never collide

The `Ui` components work on both the desktop interface and Big Picture, raw ImGui calls will also work, but they will look out of place in Big Picture.

## Menus
A mod can also add entries to the menu bar, just remember to remove them in `OnUnload`:

```csharp
using RecompOne.UI;

public void OnLoad() => MenuRegistry.BarItem("My Mod", OpenWindow);
public void OnUnload() => MenuRegistry.Remove("My Mod");
```

> Text that is not a localization key will be shown as is, so plain text works fine for mods

See [Setting up the Runtime](https://github.com/BlackLabelHQ/RecompOne/wiki/Setting-up-the-Runtime#menus) for everything the menus support.

## Assets
Mods can replace XA audio and reload asset packs through `AssetApi`, see [Asset Packs](https://github.com/BlackLabelHQ/RecompOne/wiki/Asset-Packs#for-mods).

> For art, ship an asset pack along with the mod, it needs no code and the player can disable it separately

## Wrappers
Hooks give you a `CpuContext` and an `IMemory`, which means using raw addresses everywhere, wrappers hide those addresses behind named properties, so instead of:

```csharp
int hp = (int)m.ReadU32(0x80012340);
```

you can write:

```csharp
int hp = Player.Hp;
```

> SymphonyRecomp has a full set of wrappers, see [SymphonyRecomp Modding Wrappers](https://github.com/BlackLabelHQ/SymphonyRecomp/wiki/Modding-Wrapers) for what a finished set can look like

### Writing Wrappers for a Port
Wrappers are plain C# in the port, here are some patterns that cover most of what a game needs:

**Values at a fixed address**, a static class with properties over a base address and offsets:

```csharp
public static class Player
{
    const uint Base = 0x80012340;
    static IMemory M => RecompOne.Runtime.Runtime.Mem!;

    public static int Hp { get => (int)M.ReadU32(Base + 0x00); set => M.WriteU32(Base + 0x00, (uint)value); }
    public static int HpMax { get => (int)M.ReadU32(Base + 0x04); set => M.WriteU32(Base + 0x04, (uint)value); }
}
```

**A struct with many instances**, take the address in the constructor, so the same class works for any instance:

```csharp
public sealed class Enemy(uint addr)
{
    public const int Stride = 0x40;
    public readonly uint Addr = addr;
    static IMemory M => RecompOne.Runtime.Runtime.Mem!;

    public int PosX { get => (int)M.ReadU32(Addr + 0x00); set => M.WriteU32(Addr + 0x00, (uint)value); }
    public int Hp { get => (short)M.ReadU16(Addr + 0x10); set => M.WriteU16(Addr + 0x10, (ushort)value); }
    public bool IsAlive => Hp > 0;
}

public static class Enemies
{
    const uint Table = 0x80020000;
    public const int Count = 64;

    public static Enemy At(int i) => new(Table + (uint)(i * Enemy.Stride));
}
```

**Constants as enums**, for the ids the game uses:

```csharp
public enum Weapon { None = 0, Sword = 1, Axe = 2, Spear = 3 }
```

**Game functions**, a method that does the call for you (see [Calling Game Functions](#calling-game-functions)):

```csharp
public static class GameApi
{
    const uint PlaySfxAddr = 0x80045678;

    public static uint Call(uint addr, uint a0 = 0, uint a1 = 0, uint a2 = 0, uint a3 = 0)
    {
        var c = RecompOne.Runtime.Runtime.Cpu;
        var m = RecompOne.Runtime.Runtime.Mem;
        if (c == null || m == null) return 0;

        var snap = c.Snapshot();
        c.A0 = a0; c.A1 = a1; c.A2 = a2; c.A3 = a3;
        Dispatcher.Call(c, m, addr);
        uint ret = c.V0;
        c.Restore(snap);
        return ret;
    }

    public static void PlaySfx(int id) => Call(PlaySfxAddr, (uint)id);
}
```

> If you are making a port, try to provide wrappers for at least the player, the entity table and the game state

## Editor Support
You can create a .csproj referencing the port's DLLs to get autocompletion and error checking working, this is not needed, but it helps.

## Next Steps
- [Runtime API](https://github.com/BlackLabelHQ/RecompOne/wiki/Runtime-API)
- [Asset Packs](https://github.com/BlackLabelHQ/RecompOne/wiki/Asset-Packs)
- TODO