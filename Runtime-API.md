This page lists the public classes of `RecompOne.Runtime` and `RecompOne.UI` that patches, ports and mods can use, only the important stuff is here, check the source for the rest.

> The game runs on its own thread (`game`), the window, OpenGL and the interface run on the main thread. Hooks, `GameEvent` events and anything that touches `IMemory` run on the game thread, menus, settings pages and `DrawSettings` run on the main thread

## CPU and Memory

### CpuContext
`RecompOne.Runtime.Context`, the MIPS registers.

- `At`, `V0`, `V1`, `A0`-`A3`, `T0`-`T9`, `S0`-`S7`, `K0`, `K1`, `GP`, `SP`, `FP`, `RA`, `HI`, `LO` the registers
- `c[index]` reads a register by its number
- `Snapshot()` copies every register
- `Restore(snapshot)` puts them back

> Always take a snapshot before changing the registers to call game code, and restore it after

### IMemory
`RecompOne.Runtime.Memory`, the PS1 memory.

- `ReadU8`, `ReadU16`, `ReadU32` / `WriteU8`, `WriteU16`, `WriteU32` read and write using PS1 addresses (`0x80xxxxxx`, `0xA0xxxxxx` and `0x00xxxxxx` all reach the same RAM, `0x1F800000` is the scratchpad)
- `LoadBytes(address, bytes)` / `ZeroRange(address, length)` for bulk writes
- `ReadWordLeft` / `ReadWordRight` / `WriteWordLeft` / `WriteWordRight` the `lwl`/`lwr`/`swl`/`swr` instructions

> Signed values are up to you: `(short)m.ReadU16(addr)`, `(sbyte)m.ReadU8(addr)`

### PSMemory
`new PSMemory(ramSize)`, it defaults to 2 MB.

### MemoryView
The base class for [function variants](https://github.com/BlackLabelHQ/RecompOne/wiki/Function-Variants), every method is virtual and forwards to `Memory`, so you only override what you needs.

## Calling Game Code

### Dispatcher
`RecompOne.Runtime.Dispatch`.

- `Call(c, m, address)` runs the function at `address`, in whatever overlay is loaded there
- `CanCall(address)` tells if something is loaded there
- `ActiveNames` the loaded overlays
- `Overlays` every registered overlay
- `Load(name)` / `TryLoad(name)` / `Unload(name)` force an overlay in or out (rarely needed, the loads are detected from the CD)

> The generated classes are plain C#, so `MyGame_ovl.SomeFunction(c, m)` calls a known function directly

### Runtime
`RecompOne.Runtime`.

- `Runtime.Cpu` / `Runtime.Mem` the current context and memory, for code outside a hook
- `Gpu`, `Spu`, `Cd`, `Timers`, `Mdec` the hardware
- `Run(boot)`, `HardReset()`, `Shutdown()` the game lifecycle
- `SetTitle`, `SetIcon`, `ClearIcon`, `ShowNotice` the window
- `UserInterface`, `DiscValidator`, `CardA`, `CardB` set up by the port
- `Features.FrameInterpolation` turns frame interpolation on or off for the port

## Events
`RecompOne.Runtime.Events.Event` is the event bus:

```csharp
Event.AddListener<VSyncEvent>(OnVSync);
Event.RemoveListener<VSyncEvent>(OnVSync);
Event.Dispatch(new MyEvent());
```

- `HasListeners<T>()` is cheap, use it before building an event that is expensive
- `AddListener("id", fn)` listens to an event by its name, for events you do not have the type of

These are the events from the runtime:

- `RuntimeReadyEvent` when `Entry.Run` set up the window, audio and memory cards (and again after a hard reset)
- `VSyncEvent` every game frame, has `Frame`
- `OverlayLoadedEvent` an overlay was loaded, has `Name`
- `PadReadEvent` the game read the pads through the BIOS `PadRead`, has `Port` and `Buttons` (`Buttons` can be changed)
- `DrawEnvEvent` on `PutDrawEnv`, has the clip rect, offset and `IsBackground`
- `DispEnvEvent` on `PutDispEnv`, has `X`, `Y`, `W`, `H`
- `VramTransferEvent` on `LoadImage`, `StoreImage` and `MoveImage`, has the rect and `Direction`
- `RenderPrimEvent` every primitive drawn, has the vertices, texpage, clut, flags and `Skip`
- `KeyboardEvent`, `MouseEvent`, `ControllerEvent` raw input, on the main thread

### Important to know

`GameEvent` events also have `Context` and `Memory`.

`RenderPrimEvent` runs for every single primitive, so keep the listener short and change `X`/`Y` or set `Skip` directly.

`PadReadEvent` only runs for games that read the pads through the BIOS `PadRead`, for games that use libpad or the pad port directly, hook their own read function.

Ports declare their own events the same way, by implementing `IEvent` (or extending `GameEvent`) and calling `Event.Dispatch`.

## Modding
`RecompOne.Runtime.Modding`, see [Making a Mod](https://github.com/BlackLabelHQ/RecompOne/wiki/Making-a-Mod).

- `IMod` with `OnLoad`, `OnUnload` and `DrawSettings`
- `[PreHook]`, `[PostHook]`, `[Replace]` take `(overlay, function)` or `Address = 0x...`
- `ModLoader.Mods`, `LoadedMods`, `SetEnabled(id, on)`, `Reload(id)`, `Rescan()`
- `SymbolRegistry.Resolve(overlay, function, address)` finds the generated method of a function

## Settings
`RecompOne.Runtime.Config`, see [Setting up the Runtime](https://github.com/BlackLabelHQ/RecompOne/wiki/Setting-up-the-Runtime#settings).

- `Options.Bool`, `Int`, `Float`, `String`, `Enum<T>`, `Define<T>` create an `Option<T>`
- `Option<T>` has `Value`, `Default`, `IsSet`, `Changed`, `Normalized(fn)`, `DefaultTo(value)` and `Reset()`
- `Settings.Get` / `Set` / `Has` / `Remove` / `Keys(prefix)` for raw keys
- `Settings.Save()`, `Settings.FirstBoot`, `Settings.System` (disc, memory cards, audio, input)
- `DisplayOptions`, `InterfaceOptions`, `InterpOptions` the runtime options
- `PortSettings.PrimaryKind` digital or analog for pad 1

## Graphics

### Display
`RecompOne.Runtime.Hle`.

- `Display.SourceAspect`, `OutputAspect`, `TargetAspect`, `WideAspect` the aspect ratios
- `Display.WideMargin(width)` the extra pixels on each side in widescreen
- `NativeProjection.Enabled` turns the high precision GTE projection on or off
- `NativeGeometry.Enabled` if the 3D goes through the native path (needed for interpolation)

### Drawing
`GpuPrims` adds primitives to the game's ordering table, so they are sorted with the game:

```csharp
GpuPrims.SetOrderingTable(otAddress, otLength);
int image = GpuPrims.RegisterImage(rgba, width, height);
GpuPrims.Sprite(order, image, x, y, w, h);
GpuPrims.Quad(order, a, b, c, d, image, semiTrans: true, blend: 1);
GpuPrims.Tri(order, a, b, c);
```

- `PrimVertex(x, y, u, v, r, g, b)` a vertex, the UVs go from 0 to 1 over the image, use `image = -1` for flat or gouraud shading
- `blend` the PS1 blend mode, 0 average, 1 add, 2 subtract, 3 add a quarter
- `Capture(order, overlays)` captures the frame as drawn up to `order` (with the widescreen margins) and returns an image id
- `TryGetCapture` returns the size of a capture once the GPU has it
- `ReleaseImage(id)` frees an image
- `Clear()` drops everything queued

> Nothing stays on screen by itself, call these every frame you want something drawn

### Interpolation
- `InterpGroups.Push(id)`, `Push(id, part)`, `PushIgnore()`, `Part(part)`, `Pop()` group the transforms of an object, so the interpolator pairs it with the previous frame
- `Interp.Enabled`, `Interp.TargetFps`, `InterpOptions.TargetFps` read and set the target

### Textures
- `TextureSources.Declare(name, x, y, w, h, cellW, cellH, exclusive, snap)` marks VRAM areas whose art is streamed in, so replacements follow the upload
- `TextureSources.ClearDeclarations()` / `Reset()` undo it
- `AssetApi` replacements at runtime, see [Asset Packs](https://github.com/BlackLabelHQ/RecompOne/wiki/Asset-Packs#for-mods)

### Shader Data
`RecompOne.Runtime.Hle`, see [Shaders](https://github.com/BlackLabelHQ/RecompOne/wiki/Shaders).

- `ShaderScene.SetSun`, `SetFill`, `SetAmbient`, `SetFog`, `SetIndoor`, `SetViewDistance`, `SetWaterLevel`, `Clear` describe the scene
- `ShaderData.Set(name, value)`, `SetTexture(name, w, h, rgba)`, `Remove`, `Clear` send any other value
- `ShaderMaterials.Tag(tpage, clut, u0, v0, u1, v1, material)` tags a texture region as water, lava, metal and so on
- `ShaderManager` (`RecompOne.Runtime.Shaders`) has `Apply(preset)`, `Reload()`, `SetParam`, `ResetParams`, `ConfigureRepository(url, branch)` and `NativeInput`

## Audio and Input
`RecompOne.Runtime.Host`.

- `Audio.SetMasterVolume(volume)` the master volume
- `Audio.Preview(pcm, channels, rate)` / `StopPreview()` plays a sound outside the game
- `InputManager.IsKeyDown(key)`, `IsPadConnected(pad)`, `SetRumble(large, small)`

## Window
`HostWindow` (`RecompOne.Runtime.Host`).

- `SetFullscreen(on)`, `SetVSync(on)`, `ApplyMonitor()`, `Monitors()`
- `RequestQuit()` closes the game the same way the close button does (saves the settings and stops the audio), use it instead of `Environment.Exit`
- `DpiScale` the monitor scale the interface uses
- `UploadPng(bytes)` returns a GL texture id for an image (main thread only)

## Hub, Updates and Packs
- `ModHub.Configure(repository, branch)`, `ModHub.ExternalUrl`, `Available`, `Entries`, `Refresh()`, `Install(entry)`, `Uninstall(entry)`, `RegisterType(type)` (`RecompOne.Runtime.Hub`)
- `AutoUpdater.Configure(repo)`, `HandleRelaunch(args)`, `ConsumeArguments(args)`, `CurrentTag`, `CheckNow()`, `Enabled`, `CheckOnStartup` (`RecompOne.Runtime.Updates`)
- `AssetReplacerManager.Instance.RequestReload()` reloads the asset packs
- `PackAuthoring.OpenExternal(pathOrUrl)` opens a folder or link with the system

## Interface
`RecompOne.UI`, only available when the port references it.

- `MenuRegistry.Menu(key)`, `BarItem(key, action)`, `BarPanel<T>(key)`, `Remove(key)` and the `MenuBuilder` they return
- `SettingsPages.Page(id, titleKey, order)`, `Page(id)`, `Open(id)`, `SettingsPage.Add(id, draw, order, titleKey)`, `WithIcon(icon)`
- `SettingsWidgets.Toggle`, `Slider`, `Combo` bound to an `Option<T>`
- `Ui.Toggle`, `Slider`, `Combo`, `Input`, `Button`, `ColorEdit`, `Text`, `Note`, `Hint`, `Section`, `Separator`, `Dialog`, `Disabled(...)`
- `IPanel`, `IEmbeddedPanel`, `IFloatingPanel` for windows
- `PopupManager.Open<T>()` / `Close<T>()` for popups
- `ConfirmPopup.Ask(title, message, confirm, action)` a confirmation popup
- `ToastNotifications.Show(titleKey, messageKey)` / `ShowText(title, message)` a toast
- `Localization.T(key)`, `T(key, args)`, `MergeEmbedded(assembly, resource)`, `Merge(json)`, `SetLanguage(code)`
- `StartupNoticePopup.Set(messageKey, titleKey, ackKey)`
- `FontSet` the icon glyphs, like `FontSet.Gamepad`

> The interface uses [Hexa.NET.ImGui](https://github.com/HexaEngine/Hexa.NET.ImGui) (Dear ImGui 1.92), raw ImGui calls work anywhere you draw, but prefer `Ui` and `SettingsWidgets` so your options also look right in Big Picture