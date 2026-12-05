## What is a Variant
A recompiled function reads and writes the game memory directly, sometimes you need the same function to see the memory differently, or to do a few things differently (like reading a script from somewhere else, or skipping one call).

Copying the function into your project and editing it works, but the copy is never updated by the recompiler again, and in a game that has the same routine in many overlays you end up with thousands of duplicated lines, which is not very good

With a variant you only write what changes, and the recompiler generates the new version from the same binary every time it runs.

## What Gets Generated
A function with a variant turns into three methods:

```csharp
public static void LoadText(CpuContext c, IMemory m)        // entry
{
    if (MyView.Enabled(m)) { LoadText_Variant(c, m); return; }
    LoadText_Impl(c, m);
}

public static void LoadText_Impl(CpuContext c, IMemory m)   // the original, untouched
{
    var mem = (PSMemory)m;
    ...
}

private static void LoadText_Variant(CpuContext c, IMemory m)  // generated from your rules
{
    var mem = new MyView(m);
    ...
}
```

- `LoadText` the entry, the condition decides if the variant runs
- `LoadText_Impl` the original function, untouched
- `LoadText_Variant` the version generated from your rules, every memory access goes through your view

> When the variant does not apply, the only cost is the `if`

The recompiler generates `_Variant` from your rules, the runtime provides `MemoryView` (a base class that forwards everything to the real memory), and your port provides the rules file, the view class and its helpers.

## Writing a View
Inherit from `MemoryView` and override only what you need:

```csharp
using RecompOne.Runtime.Memory;

namespace Recompiled;

internal sealed class MyView(IMemory memory, uint cursor) : MemoryView(memory)
{
    internal static bool Enabled(IMemory memory) => MyMod.Active;

    public override byte ReadU8(uint address)
    {
        return IsRedirected(address) ? MyMod.ReadText(address) : base.ReadU8(address);
    }

    private static bool IsRedirected(uint address) => address >= 0x40000000;
}
```

> `Memory` is the real memory underneath

## Writing the Rules
The rules go in their own file, usually `config/variants/<name>.json`, pulled in with `include` (see the [Config Reference](https://github.com/BlackLabelHQ/RecompOne/wiki/Config-Reference)):

```json
{
  "variants": [
    {
      "name": "text",
      "condition": "Recompiled.MyView.Enabled(m)",
      "view": "new Recompiled.MyView(m, {cursor})",
      "vars": { "mode": "true" },
      "rules": {
        "replaceCall": { "DrawGlyph": "Recompiled.MyMod.DrawGlyph(c, mem);" }
      },
      "roles": {
        "start": { "onEnter": "c.A0 = Recompiled.MyMod.Resolve(c.A0);" },
        "passive": { "vars": { "mode": "false" } }
      },
      "functions": {
        "LoadText": ["start"],
        "NextLine": [],
        "CloseBox": ["passive"]
      },
      "overlays": {
        "town": { "vars": { "cursor": "0x801B0000u" } },
        "castle": {
          "vars": { "cursor": "0x801C0000u" },
          "functions": { "func_801C1234": [] },
          "without": ["CloseBox"]
        }
      }
    }
  ]
}
```

- `name` shown in error messages
- `condition` a C# expression, the variant runs when it is true
- `view` a C# expression that builds the view, it is called `mem` inside the variant
- `vars` values you can use as `{name}` anywhere in the text (`{overlay}` is always available)
- `rules` applied to every function of the group
- `roles` named sets of rules, a function can have as many as you want
- `functions` the functions of the group and their roles, an empty list means only the group rules
- `overlays` where the group applies, each overlay can override `vars`, add functions (or change their roles) with `functions`, and skip functions from the main list with `without`

> Functions are found by name, and the overlay prefix and suffix are handled for you, so `LoadText` also matches `TOWN_LoadText` and `LoadText_town`, you can also use an address like `"0x801C1234"`

A role can also set `vars`, this is how one function gets a different `condition` or `view` argument from the others.

## Rules
The rules work on the instructions, not on the generated text, so they keep working if the code generator changes its formatting.

- `onEnter` code at the start of the function
- `onExit` code before each return
- `replaceCall` replaces a call to a function
- `guardCall` keeps a call, but only runs it when the condition is true
- `replaceImmediate` replaces the constant of an instruction

> Inside your code, `c` is the CPU, `m` is the real memory and `mem` is the view

### onEnter
Runs after `mem` is created and before the first instruction, so it is a good place to change the arguments (`A0` to `A3`) before the function reads them, with several roles they run in the role order.

```json
"onEnter": "c.A0 = Recompiled.MyMod.Resolve(c.A0);"
```

### onExit
Runs before every `jr ra` of the function, after its delay slot, so the stack is already restored and `V0` has the return value.

```json
"onExit": "Recompiled.MyMod.Finish(mem);"
```

> A function that leaves through a tail jump has no return on that path, so `onExit` does not run there, and if the function has no return at all the rule fails

### replaceCall

```json
"replaceCall": { "DrawGlyph": "Recompiled.MyMod.DrawGlyph(c, mem);" }
```

```csharp
SoTN_main.DrawGlyph(c, m);              // original
Recompiled.MyMod.DrawGlyph(c, mem);     // variant
```

- `key` the function name, without its class
- `value` a full statement

> Your code decides if the original still gets called, if you need it call it with the real memory

### guardCall

```json
"guardCall": { "DrawGlyph": "!Recompiled.MyMod.Handled(c, mem)" }
```

```csharp
if (!Recompiled.MyMod.Handled(c, mem)) SoTN_main.DrawGlyph(c, m);
```

`value` a condition, the original call only runs when it is true

> Use this when you only want to take over some of the calls

Both call rules match direct calls, branches and tail jumps, a call through a register (a function pointer, for example) has no known target, so it cannot be matched, for those use the `Dispatcher` in a `replace` patch.

### replaceImmediate

```json
"replaceImmediate": [
  { "op": "addiu", "value": 1, "occurrence": 1, "with": "(uint)mem.Step" }
]
```

```csharp
c.A3 = c.V0 + 0x1u;              // original
c.A3 = c.V0 + (uint)mem.Step;    // variant
```

- `op` the instruction name, like `addiu` or `ori`
- `value` its constant
- `with` a C# expression, it must be a `uint`
- `occurrence` picks one of the matches, counting from 1 in code order, leave it out to change all of them

### Important to know

Always set `occurrence` when the constant is small, values like 1 are everywhere.

Only constants written as a hex literal in the generated code can be replaced, a negative `addiu` becomes a subtraction, so it does not match.

## Text Expansion
`{name}` is replaced in `condition`, `view` and in the code of every rule, the value comes from these places (the later ones win):

1. The group `vars`
2. `{overlay}`, the overlay name
3. The `vars` of that overlay
4. The `vars` of each role of the function, in order

> The rules are applied per instruction in this order: `replaceImmediate`, then the call rules, then `onExit`

## Order With Patches
When a function has a variant and [patches](https://github.com/BlackLabelHQ/RecompOne/wiki/How-to-recompile-a-game%3F#patches), they run in this order:

1. `pre` patches
2. The variant (when it runs, everything below is skipped)
3. `pre` patches with `"afterVariant": true`
4. The original function
5. `post` patches

## Errors
The recompiler stops instead of generating something wrong:

- `variant rules that matched nothing` a rule found nothing, listed as `group/overlay: rule`
- `<function> not found in <overlay>` the function does not exist there, use `without`
- `already has a variant` the function is in two groups
- `unknown role` a typo in a role name
- `has no literal` `replaceImmediate` found the instruction, but its constant is not a plain hex literal
- `has a variant but is stubbed or replaced` there is no code to build a variant from, remove one of the two

```
variant rules that matched nothing:
  text/town: replaceCall DrawGlyph
```

### Important to know

Group rules only need to match once per overlay, role rules must match in every function that uses them.

The generated files are already written when this error shows up, so fix the rule and recompile before building.
