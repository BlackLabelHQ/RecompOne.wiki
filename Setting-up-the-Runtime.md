> The recompiler writes `Entry.Run`, everything arround it lives in your `Program.cs`, this page shows what can be set up there (the full list of public classes is in the [Runtime API](https://github.com/BlackLabelHQ/RecompOne/wiki/Runtime-API)).

## Program.cs
This is close to what SymphonyRecomp uses, everything is optional except the `Runtime.Run` line:

```csharp
using RecompOne.Runtime.Memory;
using RecompOne.Runtime.Updates;
using Recompiled;

if (AutoUpdater.HandleRelaunch(args)) return 0;
args = AutoUpdater.ConsumeArguments(args);

RecompOne.Runtime.Config.PortSettings.PrimaryKind = RecompOne.Runtime.Config.PadKind.Digital;
RecompOne.Runtime.Runtime.UserInterface = RecompOne.UI.BigPicture.UserInterfaces.Create();
RecompOne.Runtime.Features.FrameInterpolation = false;

var asm = System.Reflection.Assembly.GetExecutingAssembly();
if (Array.Find(asm.GetManifestResourceNames(), n => n.EndsWith(".languages.json")) is { } strings)
    RecompOne.UI.Localization.MergeEmbedded(asm, strings);

MyPatches.Register();

AutoUpdater.Configure("MyOrg/MyPort");
RecompOne.Runtime.Hub.ModHub.Configure("MyOrg/MyPortModHub");

RecompOne.Runtime.Runtime.Run(() => Entry.Run(new PSMemory(0x00800000), args.Length > 0 ? args[0] : null, "MyPort"));
return 0;
```

> Set everything up before `Runtime.Run`, it only returns when the game closes

## Interface
`Runtime.UserInterface` is what the player sees on top of the game, without one the game will run with no menus (useful for testing).

- `new RecompOne.UI.ImGuiInterface()` the desktop interface, with the menu bar, settings, mods, packs, shaders and debug tools
- `RecompOne.UI.BigPicture.UserInterfaces.Create()` the desktop interface plus Big Picture, a fullscreen interface for controllers that the player can switch to in the settings

> New installs start on the desktop interface, unless a controller is connected on the first boot

## Memory
`new PSMemory()` gives the retail 2 MB, pass a bigger size if your relocations or patches need more room:

```csharp
new PSMemory(0x00800000)
```

> Anything past `0x80200000` only exists in the port, the original game never touches it, so it is a safe place for new data

## Settings
Settings are saved to `settings.json` next to the executable, define an option once as a static field and read it from anywhere:

```csharp
using RecompOne.Runtime.Config;

public static class MyOptions
{
    public static readonly Option<bool> SkipIntro = Options.Bool("mygame.skip_intro");
    public static readonly Option<int> Lives = Options.Int("mygame.lives", 3).Normalized(v => Math.Clamp(v, 1, 9));
    public static readonly Option<MyMode> Mode = Options.Enum("mygame.mode", MyMode.Normal);
}

if (MyOptions.SkipIntro) { }
MyOptions.Lives.Value = 5;
MyOptions.Mode.Changed += mode => Console.WriteLine(mode);
```

- `Options.Bool`, `Options.Int`, `Options.Float`, `Options.String` and `Options.Enum` create an option with a key and a default value
- `Value` reads and writes the option, an `Option<T>` also converts to `T` by itself
- `Normalized` fixes every value that goes in or out (clamping, for example)
- `Changed` is called when the value changes, including when it is reloaded from disk
- `Reset()` goes back to the default
- `IsSet` tells if the player ever changed it

> Saving is automatic, and you should prefix your keys with the game or mod id so they never collide

The runtime options are public too, so a port can change their defaults:

```csharp
RecompOne.Runtime.Config.DisplayOptions.Dithering.DefaultTo(false);
RecompOne.Runtime.Config.DisplayOptions.RenderScale.DefaultTo(2);
```

- `DisplayOptions` fullscreen, monitor, vsync, render scale, backend, dithering and true color
- `InterfaceOptions` language, accent, background, scale, fps counter and menu bar
- `InterpOptions.TargetFps` the frame interpolation target
- `AutoUpdater.CheckOnStartup` if the updater checks for updates when the game opens
- `Settings.System` the disc path, memory cards, audio and input bindings

### Controllers
`PortSettings.PrimaryKind` picks which pad the game sees on port 1 by default, `PadKind.Digital` or `PadKind.Analog`.

> Some games that do not support the DualShock ignore the input of an analog pad, so use digital for those, the player can still change it

## Strings
The interface is translated with `Localization`, add a `languages.json` to your project:

```json
{
    "languages": { "en": "English", "pt-BR": "Português (Brasil)", "es-419": "Español (Latinoamérica)" },
    "strings": {
        "mygame.skip_intro": { "en": "Skip intro", "pt-BR": "Pular introdução", "es-419": "Saltar introducción" }
    }
}
```

Embed it and merge it at startup (see `MergeEmbedded` in the `Program.cs` above):

```xml
<EmbeddedResource Include="assets/languages.json" />
```

- `Localization.T(key)` returns the string in the player's language, falling back to English
- `Localization.T(key, args)` fills `{0}` style arguments

> Menus, settings pages and widgets all take keys instead of text

## Menus
`MenuRegistry` adds entries to the menu bar:

```csharp
using RecompOne.UI;

MenuRegistry.Menu("menu.mygame").After("menu.mods")
    .Check("mygame.skip_intro", () => MyOptions.SkipIntro, on => MyOptions.SkipIntro.Value = on)
    .Item("mygame.warp", Warp.Open, "F5")
    .Separator()
    .Submenu("mygame.debug")
        .Panel<MyDebugPanel>("mygame.debug.panel")
    .End();
```

- `Item`, `Check`, `Panel<T>`, `Popup<T>`, `Label`, `Text`, `Separator`, `Custom` and `Submenu`/`End` build the menu
- `After` / `Before` place the menu next to another one
- `Enabled`, `Disabled`, `Icon` and `Tooltip` apply to the last entry added
- `MenuRegistry.BarItem(key, action)` a button directly on the bar
- `MenuRegistry.BarPanel<T>(key)` a button that opens a panel
- `MenuRegistry.Remove(key)` removes a menu, including the built in ones

> A panel is a class that implements `IPanel` (`Name`, `IsOpen`, `Draw`), if it should also show inside Big Picture implement `IEmbeddedPanel` and move its content to `DrawContent`

## Settings Pages
Options should go in the settings window, you can add a section to an existing page or create your own page:

```csharp
SettingsPages.Page("mygame", "mygame.settings", 50).WithIcon(FontSet.Gamepad)
    .Add("general", DrawGeneral, 0, "mygame.settings.general");

SettingsPages.Page(SettingsPages.Display).Add("mygame-widescreen", DrawWidescreen, 150);

static void DrawGeneral()
{
    SettingsWidgets.Toggle(MyOptions.SkipIntro, "mygame.skip_intro", "mygame.skip_intro_hint");
    SettingsWidgets.Slider(MyOptions.Lives, "mygame.lives", 1, 9);
}
```

- `SettingsPages.Interface`, `Language`, `Input`, `Display`, `Audio`, `Paths` and `Shaders` are the built in pages
- `SettingsWidgets` binds an `Option<T>` to a toggle, slider or combo, and saves when it changes
- `Ui` (`Ui.Toggle`, `Ui.Slider`, `Ui.Combo`, `Ui.Button`, `Ui.Note`...) for everything else

> The `Ui` components look right in both interfaces, raw ImGui calls only look right on desktop

## Disc Check
`Runtime.DiscValidator` runs on every disc the player picks, return `null` to accept it or a message to refuse it:

```csharp
RecompOne.Runtime.Runtime.DiscValidator = path => LooksLikeMyGame(path) ? null : "This is not MyGame (USA).";
```

> Without a disc, or with a refused one, the runtime opens a file picker before the game starts

## Window
- `Runtime.SetTitle(text)` sets the window title (the third argument of `Entry.Run` also does it)
- `Runtime.SetIcon(bytes)` sets the window icon from an `.ico`/`.png`, or `SetIcon(rgba, width, height)` from raw pixels
- `Runtime.ShowNotice(text)` shows a notice to the player
- `StartupNoticePopup.Set(messageKey, titleKey, ackKey)` shows a notice on boot until the player acknowledges it (a beta warning, for example)

## Auto Updater
The updater checks the GitHub releases of a repository and replaces the install in place:

```csharp
if (AutoUpdater.HandleRelaunch(args)) return 0;
args = AutoUpdater.ConsumeArguments(args);
AutoUpdater.Configure("MyOrg/MyPort");
```

- `HandleRelaunch` must be the first thing in `Program.cs`, it finishes an update that was just downloaded
- `AutoUpdater.CurrentTag` the running version, useful for the window title
- `AutoUpdater.Enabled = false` turns it off, for builds that should never update themselves

> The release assets are found by the name, like `MyPort-v1.0-windows-x64.zip`, `MyPort-v1.0-linux-x64.tar.gz` or `MyPort-v1.0-macos-arm64.zip`, the same names SymphonyRecomp's `release.yml` creates

## Mod Hub
The mod hub lists mods, asset packs and shaders from a git repository, and installs them with one click:

```csharp
RecompOne.Runtime.Hub.ModHub.Configure("MyOrg/MyPortModHub", "main");
```

If your community already uses a mod site, you can point the button there instead:

```csharp
RecompOne.Runtime.Hub.ModHub.ExternalUrl = "https://thunderstore.io/c/my-game/";
```

> With `ExternalUrl` set, **Mods > Mod Hub** opens that page in the browser instead of the built in hub

## Shaders
The Shaders menu downloads from the libretro slang shaders repository by default, a port can change it with `ShaderManager.ConfigureRepository(url, branch)`, see [Shaders](https://github.com/BlackLabelHQ/RecompOne/wiki/Shaders).

## Graphics
These need help from the port, since only the game knows where its screen edges and cameras are.

### Widescreen

```csharp
using RecompOne.Runtime.Hle;

Display.SourceAspect = 4f / 3f;
Display.OutputAspect = 4f / 3f;
Display.TargetAspect = 16f / 9f;
Display.WideAspect = 16f / 9f;
```

- `WideAspect` above zero turns widescreen on
- `Display.WideMargin(width)` how many extra pixels each side gets

> The runtime renders the margins, but the game still has to put something there, this means patches to widen culling, spawn ranges and anything sized to the screen, see the `patches/widescreen` of SymphonyRecomp (2D) and MediEvilRecomp (3D)

### Frame Interpolation
It is on by default and made for 3D games, so use `Features.FrameInterpolation = false` for 2D ones.

> The interpolator has to know which transform belongs to which object between frames, it guesses from where the GTE was called, and when it guesses wrong you can wrap the drawing code of an object in `InterpGroups.Push(id)` and `InterpGroups.Pop()`

### Texture Identity
Texture replacement hashes what the game uploads to VRAM, for art that is streamed into the same spot every frame (player sprites, tilesets) declare the area, so replacements follow the upload:

```csharp
using RecompOne.Runtime.Assets.Textures;

TextureSources.Declare("player", 0x200, 0x100, 0x40, 0x100, exclusive: true, snap: true);
TextureSources.Declare("tileset", 0x200, 0x000, 0x200, 0x100, 16, 16);
```

- `cellW` / `cellH` split the area into fixed tiles
- `snap` grows a sampled rect to the whole upload it came from

### Custom Drawing
`GpuPrims` draws triangles, quads and sprites into the game's ordering table, so they are sorted with the game's own primitives, see the [Runtime API](https://github.com/BlackLabelHQ/RecompOne/wiki/Runtime-API#drawing).

## Important to know
`Runtime.Run(boot)` starts `boot` on a thread called `game`, and keeps the window on the main thread.

A hard reset from the menu restarts `boot` on the game thread, so keep `Entry.Run` inside the lambda.

If the game thread crashes, the interface reports it instead of closing the window.