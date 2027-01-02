# DuckStation Cheat File Format

This document describes the format of the cheat and patch files in this repository, the metadata that can be attached
to each code, and every GameShark code type supported by DuckStation.

## Contents

- [File Layout](#file-layout)
- [Code Metadata](#code-metadata)
- [Code Types](#code-types)
  - [Gameshark](#gameshark)
  - [Assembly](#assembly)
- [Activation Modes](#activation-modes)
- [User Choices](#user-choices)
- [Setting Overrides (Patches Only)](#setting-overrides-patches-only)
- [Authoring Guidelines](#authoring-guidelines)
- [GameShark Code Reference](#gameshark-code-reference)
  - [Opcode Summary](#opcode-summary)
  - [Conventions](#conventions)
  - [32-Bit Code Types](#32-bit-code-types)
  - [16-Bit Code Types](#16-bit-code-types)
  - [8-Bit Code Types](#8-bit-code-types)
  - [Copy Data Code Types](#copy-data-code-types)
  - [Block Write Code Types](#block-write-code-types)
  - [Block Conditionals](#block-conditionals)
  - [Other Code Types](#other-code-types)
  - [Register Code Types](#register-code-types)
  - [Register Block Conditionals](#register-block-conditionals)

---

## File Layout

A file for each game is located in either the `patches` or `cheats` subdirectory, depending on the category. Each file
is named either `SERIAL.cht` or `SERIAL-HASH.cht`, where `HASH` is the XXHash hash provided by DuckStation. The hash
variant should only be used where multiple revisions of the game exist and the executable has different offsets, which
result in codes for one version not working with another.

Files follow a syntax similar to the INI format:

- Lines that begin with a semicolon (`;`) or hash (`#`) are comments and are ignored by the parser.
- Anything after a semicolon or hash later in a line is also a comment. To use one of these characters in a metadata
  value such as a `Description`, `Author` or `Option` name, escape it with a backslash (`\;` or `\#`).
- Each code begins with its name in square brackets, followed by its metadata as `Key = Value` lines.
- After all metadata, the code body is written without any escaping or additional characters.

```ini
[My Patch Code]
Type = Gameshark
Activation = EndFrame
Description = Additional text about what the code does, displayed as a tooltip.
Author = Name of patch author, optional.
A7001234 12345678
```

A backslash (`\`) in the name groups codes under a common heading in the UI, e.g. `[Asteroids\P1 Infinite Lives]`.

## Code Metadata

| Key | Description |
| --- | --- |
| `Type` | How the body is interpreted: `Gameshark` (default) or `Assembly`. See [Code Types](#code-types). |
| `Activation` | When the code is applied: `Manual`, `EndFrame` (default) or `StartFrame`. See [Activation Modes](#activation-modes). |
| `Description` | Text describing the code, displayed as a tooltip. |
| `Author` | Name of the code's author. Optional. |
| `Option` | A named choice, as `Name:Value`. May be repeated. See [User Choices](#user-choices). |
| `OptionRange` | A numeric range of choices, as `min:max`. See [User Choices](#user-choices). |
| `Ignore` | When `true`, the code is skipped when loading. |

The following keys only apply to patches. See [Setting Overrides](#setting-overrides-patches-only) for details.

| Key | Description |
| --- | --- |
| `OverrideAspectRatio` | Sets the display aspect ratio. |
| `OverrideCPUOverclock` | Sets the CPU overclock percentage. |
| `OverrideCPUOverclockWith` | Sets the CPU overclock percentage while another patch is also active, as `Name:Percentage`. May be repeated. |
| `OverrideVideoTiming` | Sets the video timing, i.e. the NTSC or PAL vertical refresh rate. |
| `DisableWidescreenRendering` | Disables widescreen rendering. |
| `ForcePGXPPreserveProjectionPrecision` | Enables PGXP "Preserve Projection Precision". |
| `OverridePGXPCPUMode` | Enables or disables PGXP CPU mode. |
| `ForceVSyncTimeoutScaling` | Enables scaling of the vsync wait timeout when overclocking. |
| `ForceSPUImmediateKeyOnOff` | Starts and stops SPU voices as soon as the game requests it. |
| `DrawOversizedPolygons` | Draws polygons which are too large for the console's GPU. |
| `OverrideCDROMMaxReadSpeedupCycles` | Enables maximum CD-ROM read speedup, with the given cycles between sectors. |
| `OverrideRAMSize` | Selects the CPU RAM size and whether to force full mapping. |
| `OverrideVRAMSize` | Selects the GPU VRAM size and whether to keep the upper bank addressable. |
| `Enable8MBRAM` | Legacy shorthand for `OverrideRAMSize = 8MB`. |
| `Enable16MBRAM` | Legacy shorthand for `OverrideRAMSize = 16MB`. |
| `ForceFullRAMMapping` | Legacy key that applies the `Forced` variant to a preceding expanded RAM override. |
| `DisallowForAchievements` | Prevents use in RetroAchievements hardcore mode. |
| `EnableWithPGXP` | Enables the patch automatically whenever PGXP is enabled. |
| `EnableWithPGXPDepth` | Enables the patch automatically whenever PGXP and the PGXP depth buffer are enabled. |
| `EnableWithWidescreen` | Enables the patch automatically whenever widescreen rendering or a widescreen patch is enabled. |
| `RequiresRestart` | Defers enabling or disabling the patch until the game starts or resets. |
| `Requires` | Enables another patch along with this one. May be repeated. See [Patch Relationships](#patch-relationships-patches-only). |
| `ExclusiveGroup` | Only one patch with the same group can be enabled. See [Patch Relationships](#patch-relationships-patches-only). |
| `Hidden` | Hides the patch from the patch list. See [Patch Relationships](#patch-relationships-patches-only). |

## Code Types

The `Type` key selects how the code body is interpreted. If it is omitted, `Gameshark` is assumed.

### Gameshark

The body is a list of GameShark-style hexadecimal codes, one per line, in the formats described in the
[GameShark Code Reference](#gameshark-code-reference). These support every [activation mode](#activation-modes).

```ini
[Infinite Health]
Type = Gameshark
Activation = EndFrame
8005DF0A 0000
```

### Assembly

The body is written as MIPS R3000A assembly, which DuckStation assembles when the code is loaded. Each instruction
becomes a 32-bit word written to memory, so large ASM patches can be written readably without hand-assembling them into
`90`/`A9` codes.

```ini
[Example Assembly Code]
Type = Assembly
Activation = EndFrame
.org 0x80010000
  lui   v0, 0x8001
  lw    v0, 0x10(v0)
  beq   v0, zero, done
  nop
  addiu v0, v0, 1
done:
  jr    ra
```

Syntax:

- **Starting address**: `.org 0x80010000`, or an address followed by a colon (`80010000:`), sets the address of the next
  instruction. Each instruction then advances the address by 4 bytes. Addresses must be word-aligned, and several
  `.org` lines can be used to patch separate locations in a single code. An instruction must have a starting address
  before it.
- **Instructions**: standard R3000A mnemonics (including `nop` and GTE instructions), using register names such as
  `v0`, `a0`, `ra` or `zero`. The `$` prefix is optional.
- **Labels**: `name:` defines a label at the current address, which can be used as a branch or jump target. Labels may be
  referenced before they are defined. Label names cannot start with a digit, `+` or `-`, and cannot contain `?` or
  whitespace.
- **Comments**: anything after `;` or `#` on a line is ignored.
- **User choices**: one contiguous group of up to 8 `?` characters may be used in an operand, and is replaced by the
  user's chosen value. The `?` digits must map to a single contiguous field of the instruction (e.g. an immediate).
  See [User Choices](#user-choices).

Behaviour:

- Assembly codes only support automatic activation (`EndFrame` or `StartFrame`); `Manual` is rejected.
- Each frame, any word that does not hold the assembled instruction is overwritten, and its previous value is remembered.
- When the code is disabled, each word that still holds the assembled instruction is restored to its previous value,
  similar to the `A7`/`AA` GameShark types.
- Each address may only be written once per code.

## Activation Modes

The `Activation` key selects when a code is applied. If it is omitted, `EndFrame` is assumed.

| Value | UI name | Behaviour |
| --- | --- | --- |
| `Manual` | Manual | Applied once, only when the user explicitly triggers it from the cheats menu. Not supported for `Assembly` codes. |
| `EndFrame` | Automatic (Frame End) | Applied automatically every frame at the end of the frame (the start of vertical blank, "vsync"). This is the usual choice. |
| `StartFrame` | Automatic (Frame Start) | Applied automatically every frame at the start of the frame (the end of vertical blank). |

`StartFrame` exists because some codes rely on the handler running at the end of vblank rather than the start, after the
game's own vblank processing, and some hardware cheat devices also behave this way. Use it only when a code does not work
correctly with `EndFrame`: while any `StartFrame` code is active, DuckStation has to schedule an additional event every
frame to run it.

## User Choices

Cheats can allow users to pick a specific value for a code, either from a developer-specified range or from a list of
pre-determined options. A range is shown as a spinbox in the UI, and a list as a dropdown box. This reduces the number of
codes required for a game, as multiple codes can be replaced by a single choice.

- **Range**: add the `OptionRange` key with the range as `min:max`, e.g. `OptionRange = 0:255`.
- **List**: add an `Option` key for each choice, with the displayed name and value separated by a colon, e.g.
  `Option = NameOfWeapon:50`.

Values are in decimal by default; `0x` or `0b` prefixes can be used for hexadecimal or binary values respectively.

To use the chosen value in your code, replace the nibbles in the value with question marks. DuckStation shifts the
chosen value into the correct bit position if the `?` does not appear in the least significant position.

```ini
[Number of Lives]
Type = Gameshark
Activation = EndFrame
Description = Overrides the number of lives.
OptionRange = 1:100
80001234 00??
```

This writes whichever value the user chose in the spinbox to address `0x80001234`.

Question marks cannot be used in the data lines of [block write codes](#block-write-code-types). For `Assembly` codes,
see [Assembly](#assembly).

## Setting Overrides (Patches Only)

Patches can change emulator settings while they are enabled, such as the CPU overclock or aspect ratio. These keys are
only honoured for codes in the `patches` directory; they have no effect on cheats. They should be specified before the
code body (e.g. `OverrideCPUOverclock = 200`).

A patch that overrides at least one setting does not need a code body:

```ini
[Widescreen Fix]
Description = Draws walls which go missing at the sides of the screen.
EnableWithWidescreen = true
DrawOversizedPolygons = true
```

| Key | Value | Effect |
| --- | --- | --- |
| `OverrideAspectRatio` | Aspect ratio, e.g. `16:9` | Sets the display aspect ratio, if the user's aspect ratio is set to Auto. |
| `OverrideCPUOverclock` | Percentage, e.g. `200` | Sets the CPU overclock percentage. Has no effect if the user's setting or another enabled patch already specifies a higher percentage. |
| `OverrideCPUOverclockWith` | Patch name and percentage, e.g. `120 FPS:800` | Sets the CPU overclock percentage while the named patch in the same file is also active. May be repeated. See [Combined Overclocks](#combined-overclocks). |
| `OverrideVideoTiming` | `NTSC`, `PAL`, `NTSC120`, `PAL100` | Sets the video timing, if the user's frame rate is set to Auto-Detect. `NTSC` and `PAL` force a 60 Hz or 50 Hz vertical refresh rate regardless of the game's region. `NTSC120` and `PAL100` also double the rate of the video timers, for patches that make the game run at 120 Hz or 100 Hz. |
| `DisableWidescreenRendering` | `true`/`false` | Disables widescreen scaling for the GTE, if the user has it enabled. |
| `ForcePGXPPreserveProjectionPrecision` | `true`/`false` | Enables the PGXP "Preserve Projection Precision" option. |
| `OverridePGXPCPUMode` | `true`/`false` | Enables (`true`) or disables (`false`) PGXP CPU mode, if the user's setting is Automatic. Takes precedence over the GameDB, so a patch can disable CPU mode in a game that otherwise needs it. Has no effect when PGXP is disabled. |
| `ForceVSyncTimeoutScaling` | `true`/`false` | Enables the "Scale Idle Timeout" option, if the user has disabled it. While overclocking, the countdown in the detected vsync wait loop is scaled by the overclock, so it lasts the same real time and does not expire before vertical blank. Has no effect without an overclock, or with the interpreter. Usually combined with `OverrideCPUOverclock`. |
| `ForceSPUImmediateKeyOnOff` | `true`/`false` | Enables the "SPU Immediate Key On/Off" option. Writes to the SPU key on/off registers take effect immediately instead of at a following 44.1 kHz sample, and the ADSR volume of a voice reads as non-zero as soon as it is keyed on. Fixes missing or stuck sounds in games that write these registers several times within a sample when overclocked, or look for free voices by checking for a volume of zero. The voice's start address must be written before key on. Usually combined with `OverrideCPUOverclock`. |
| `DrawOversizedPolygons` | `true`/`false` | Draws polygons over the console's size limit (vertices more than 1023 pixels apart horizontally, or 511 vertically), which the GPU otherwise skips. Fixes walls and floors that go missing near the camera, usually with widescreen rendering. Does not affect lines. |
| `OverrideCDROMMaxReadSpeedupCycles` | Cycles, e.g. `30000` | Sets the CPU cycles between sectors for maximum CD-ROM read speedup, and enables maximum speedup if the user has not enabled a read speedup. Takes precedence over the GameDB, so a patch that fixes a game's loading code can use a lower value than the game otherwise needs. Has no effect if the user has selected a specific speed, e.g. 2x. |
| `OverrideRAMSize` | `2MB`, `4MB`, `4MBForced`, `8MB`, `8MBForced`, `16MB`, `16MBForced` | Selects the CPU RAM size. The standard size is 2MB. The `Forced` variants map all installed RAM regardless of the RAM window configured by the game. |
| `OverrideVRAMSize` | `1MB`, `2MB`, `2MBForced` | Selects the GPU VRAM size. The standard size is 1MB. With `2MB`, the game controls access to the upper bank through bit 0 of `GP1(09h)`. With `2MBForced`, the upper bank is always addressable. |
| `Enable8MBRAM` | `true`/`false` | Legacy shorthand for `OverrideRAMSize = 8MB` when set to `true`. |
| `Enable16MBRAM` | `true`/`false` | Legacy shorthand for `OverrideRAMSize = 16MB` when set to `true`. |
| `ForceFullRAMMapping` | `true`/`false` | When set to `true`, applies the `Forced` variant to the expanded RAM size already requested in this patch. Place it after the size setting when using the legacy syntax. |
| `DisallowForAchievements` | `true`/`false` | Prevents the patch being used in [RetroAchievements](https://retroachievements.org/) hardcore mode. |
| `EnableWithPGXP` | `true`/`false` | Enables the patch automatically whenever PGXP is enabled, without the user selecting it. For patches that fix or improve the game under PGXP; games that need CPU mode without the patch should still enable it through the GameDB. |
| `EnableWithPGXPDepth` | `true`/`false` | Enables the patch automatically whenever PGXP and the PGXP depth buffer are enabled, without the user selecting it. For patches that only matter with the depth buffer, such as moving backgrounds that would otherwise cover nearer geometry. |
| `EnableWithWidescreen` | `true`/`false` | Enables the patch automatically when widescreen rendering is enabled with an aspect ratio other than 4:3 (including Stretch To Fill), or when a patch with `OverrideAspectRatio` is enabled. Intended for fixes that complement the built-in widescreen rendering in games that do not require a patch for a specific aspect ratio, and for code common to all of a game's widescreen patches, so that it does not have to be duplicated in each of them. `OverrideAspectRatio` is ignored in a patch with this key. |

Patches with `EnableWithPGXP`, `EnableWithPGXPDepth` or `EnableWithWidescreen` are not enabled automatically when the
"Auto-Enable Patches" setting is disabled.

Memory size values are case-sensitive. Use `2MB` for standard RAM in place of the old `Default` value.
With a retail BIOS, the RAM window is normally 8MB. Use `OverrideRAMSize = 16MBForced` for a patch that needs
the upper 8MB starting at `$80800000`.

RAM and VRAM overrides each use the largest size among the user's settings and enabled patches. The same
precedence applies to repeated size keys within a patch. For RAM, a forced request applies full mapping to the
largest size, even if the forced request specified a smaller size. For VRAM, `2MBForced` takes precedence over
`2MB`.

A patch that needs more RAM or VRAM than is currently installed waits until the next reset.
If enough memory is already available, the patch can run immediately unless it sets `RequiresRestart = true`.

### Combined Overclocks

Some patches need a higher overclock together than either of them needs alone. Use `OverrideCPUOverclockWith` for this:

```ini
[120 FPS]
OverrideCPUOverclock = 500
...

[Widescreen Fix]
OverrideCPUOverclock = 400
OverrideCPUOverclockWith = 120 FPS:800
...
```

Here `120 FPS` alone uses 500%, `Widescreen Fix` alone uses 400%, and both together use 800%.

- The highest percentage is used out of the user's setting, `OverrideCPUOverclock` in all active patches, and every
  `OverrideCPUOverclockWith` whose named patch is active. The order of patches and keys does not matter.
- A combination can therefore only raise the overclock. Set `OverrideCPUOverclock` to what the patch needs on its own.
- Put the key in the patch that adds the cost, so the other patch does not have to know about it.
- The percentage is separated by the last `:`, so the patch name can contain one. Include the group in the name of a
  grouped patch, e.g. `Frame Rate\120 FPS:800`.
- Older versions of DuckStation ignore this key.

## Patch Relationships (Patches Only)

| Key | Value | Effect |
| --- | --- | --- |
| `RequiresRestart` | `true`/`false` | Apply changes to the enabled state only when the game starts or resets. |
| `Requires` | Name of another patch in the same file | Enables the named patch whenever this one is enabled. May be repeated. Requirements of the required patch are enabled too. |
| `ExclusiveGroup` | Any identifier, e.g. `FrameRate` | Only one patch with the same group can be enabled at a time. Disable the current patch before selecting another. If several are enabled in the settings file, only the first is used. |
| `Hidden` | `true`/`false` | Hides the patch from the patch list. Intended for code shared by several patches through `Requires`, such as the common part of 60 FPS and 120 FPS patches. |

The validator also checks that:

- Required patches exist, and requirements do not form a cycle.
- A hidden patch is required by another patch, and has no `Option` or `OptionRange`, as the user cannot set it.
- A required patch has no `ExclusiveGroup` or `OverrideAspectRatio`, as widescreen patches are selected by the aspect ratio.
- A patch requiring a `DisallowForAchievements` patch also has `DisallowForAchievements`.
- A patch must request at least as much RAM and VRAM as each patch it requires. For example, an 8MB patch can require a 4MB patch, but a 4MB patch cannot require an 8MB patch.
- Only top-level patches can set `RequiresRestart = true`. A patch named by `Requires` follows the restart behavior of the patch that enables it, even if the required patch is visible.
- Members of an exclusive group must agree on `RequiresRestart`. They can request different memory sizes. Automatically enabled patches (`EnableWithPGXP`, `EnableWithPGXPDepth`, `EnableWithWidescreen` or `OverrideAspectRatio`) cannot belong to an exclusive group.
- `OverrideCPUOverclockWith` names another patch in the same file that is not in the same exclusive group. There is a warning if it names the same patch twice, or if either patch already requests that percentage or more.

```ini
[Frame Rate\60 FPS]
Requires = Frame Rate Common
ExclusiveGroup = FrameRate
...

[Frame Rate\120 FPS]
Requires = Frame Rate Common
ExclusiveGroup = FrameRate
OverrideVideoTiming = NTSC120
...

[Frame Rate Common]
Hidden = true
...
```

As with cheats, a backslash in the name places patches in a collapsible group in the patch list.

## Authoring Guidelines

1. **Comments**: start any comment lines with a semi-colon. This can be useful to split up sections of cheats to improve
   readability, as well as to add comments to aid in understanding of the cheats. These comments do not appear in
   DuckStation, so remember to keep explanations in cheats for users. Try to keep comment lines under 80 characters.
2. **Naming**: the cheat naming convention for multiplayer games is `Px Cheat Description`, where `x` is the player
   number, e.g. `P1 Infinite Lives`. If the cheat is for all players, or you have only tested it for P1, then don't
   mention P1, e.g. `Infinite Lives`.
3. **Ordering**: try to order cheats in a logical order if possible, like so:
   - Cheats for all players for all levels
   - Cheats for P1 for all levels
   - Cheats for P2 for all levels
   - Cheats for P3 for all levels
   - Cheats for P4 for all levels
   - Cheats for all players for level 1
   - Cheats for P1 for level 1
   - Cheats for P2 for level 1
   - Cheats for P3 for level 1
   - Cheats for P4 for level 1
   - Cheats for all players for level 2
   - Cheats for P1 for level 2
   - Cheats for P2 for level 2
   - Cheats for P3 for level 2
   - Cheats for P4 for level 2
   - ...repeat for other levels
   - Cheats that you don't want to appear in the above list. These should be kept for Debug Mode Cheats, 60 FPS Cheats and
     the like.
4. **Grouping**: cheats should be grouped, if possible and worthwhile, using the backslash (`\`) character. This is
   especially true for cheats that poke the same address(es) with different value(s). This makes it
   easier to skip long option lists in the cheat menus when you only need to enable one option. Where possible, prefer a single code with
   [user choices](#user-choices).
5. **Header format** (`chtdb.txt` only): each game begins with a header comment and one line per serial:

   ```
   ; [ Game Name (Region) (Year) (Publisher) {GAME_ID Numbers} <mameshortname> ]
   :GAME_ID1
   :GAME_ID2
   ```

   with each cheat name prefixed by `#`, e.g. `#Infinite Health`.

---

## GameShark Code Reference

### Opcode Summary

Codes are identified by their first byte (or first two bytes for `51`/`52` register codes). Width is the size of the
memory access.

| Opcode | Width | Name | Notes |
| --- | --- | --- | --- |
| [`10`](#16-bit-code-types) | 16 | Increment Once | |
| [`11`](#16-bit-code-types) | 16 | Decrement Once | |
| [`1F`](#16-bit-code-types) | 16 | Scratchpad Constant Write | |
| [`20`](#8-bit-code-types) | 8 | Increment Once | |
| [`21`](#8-bit-code-types) | 8 | Decrement Once | |
| [`30`](#8-bit-code-types) | 8 | Constant Write | Common |
| [`31`](#8-bit-code-types) | 8 | Constant Bit Set | |
| [`32`](#8-bit-code-types) | 8 | Constant Bit Clear | |
| [`50`](#50-serial-repeaterslide) | 8/16 | Serial Repeater/Slide | 2 lines |
| [`51`](#register-code-types) | 8/16/32 | Register Operations | |
| [`52`](#register-block-conditionals) | 8/16/32 | Register Block Conditionals | Block |
| [`53`](#53-improved-serial-repeaterslide) | 8/16/32 | Improved Serial Repeater/Slide | 2 lines |
| [`60`](#32-bit-code-types) | 32 | Increment Once | |
| [`61`](#32-bit-code-types) | 32 | Decrement Once | |
| [`80`](#16-bit-code-types) | 16 | Constant Write | Common |
| [`81`](#16-bit-code-types) | 16 | Constant Bit Set | |
| [`82`](#16-bit-code-types) | 16 | Constant Bit Clear | |
| [`90`](#32-bit-code-types) | 32 | Constant Write | |
| [`91`](#32-bit-code-types) | 32 | Constant Bit Set | |
| [`92`](#32-bit-code-types) | 32 | Constant Bit Clear | |
| [`A0`](#32-bit-code-types) | 32 | If Equal To | Next code |
| [`A1`](#32-bit-code-types) | 32 | If Not Equal To | Next code |
| [`A2`](#32-bit-code-types) | 32 | If Less Than | Next code |
| [`A3`](#32-bit-code-types) | 32 | If Greater Than | Next code |
| [`A4`](#block-conditionals) | 32 | Master Code (Equal) | Block |
| [`A5`](#32-bit-code-types) | 32 | Scratchpad Constant Write | |
| [`A6`](#32-bit-code-types) | 16 | If Equal To Write | |
| [`A7`](#32-bit-code-types) | 16 | If Equal To Write with Restore | DuckStation |
| [`A8`](#8-bit-code-types) | 8 | If Equal To Write with Restore | DuckStation |
| [`A9`](#a9-32-bit-block-write) | 32 | Block Write | DuckStation, multi-line |
| [`AA`](#aa-32-bit-block-if-equal-to-write-with-restore) | 32 | Block If Equal To Write with Restore | DuckStation, multi-line |
| [`AB`](#ab-32-bit-block-if-equal-to-write) | 32 | Block If Equal To Write | DuckStation, multi-line |
| [`C0`](#block-conditionals) | 16 | Master Code (Equal) | Block |
| [`C1`](#other-code-types) | - | Activate Codes On Delay | |
| [`C2`](#c2-copy-memory) | - | Copy Memory | 2 lines |
| [`C3`](#block-conditionals) | 8 | Master Code (Less Than) | Block |
| [`C4`](#block-conditionals) | 8 | Master Code (Greater Than) | Block |
| [`C5`](#block-conditionals) | 16 | Master Code (Less Than) | Block |
| [`C6`](#block-conditionals) | 16 | Master Code (Greater Than) | Block |
| [`D0`](#16-bit-code-types) | 16 | If Equal To | Next code |
| [`D1`](#16-bit-code-types) | 16 | If Not Equal To | Next code |
| [`D2`](#16-bit-code-types) | 16 | If Less Than | Next code |
| [`D3`](#16-bit-code-types) | 16 | If Greater Than | Next code |
| [`D4`](#16-bit-code-types) | 16 | Universal Joker | Next code |
| [`D5`](#block-conditionals) | 16 | All Codes On | |
| [`D6`](#block-conditionals) | 16 | All Codes Off | |
| [`D7`](#d7-24-bit-universal-bit-joker) | 24 | Universal BIT Joker | Block |
| [`E0`](#8-bit-code-types) | 8 | If Equal To | Next code |
| [`E1`](#8-bit-code-types) | 8 | If Not Equal To | Next code |
| [`E2`](#8-bit-code-types) | 8 | If Less Than | Next code |
| [`E3`](#8-bit-code-types) | 8 | If Greater Than | Next code |
| [`E4`](#f6-multi-conditional) | 8 | If Bits Set | `F6` only |
| [`E5`](#f6-multi-conditional) | 8 | If Bits Clear | `F6` only |
| [`F0`](#32-bit-code-types) | 8 | Force Range | |
| [`F1`](#32-bit-code-types) | 16 | Force Range to Limit | |
| [`F2`](#32-bit-code-types) | 16 | Force Range to Opposite Limit | |
| [`F3`](#f3-16-bit-force-range) | 16 | Force Range | 2 lines |
| [`F4`](#f4-8-bit-find-and-replace) | 8 | Find and Replace | 5 lines |
| [`F5`](#32-bit-code-types) | 16 | Toggle | |
| [`F6`](#f6-multi-conditional) | - | Multi-Conditional | Block |
| `FB`-`FE` | - | Reserved | Internal use; codes using these won't load |

"Next code" conditionals only affect the code on the following line. "Block" conditionals affect every following code
until a `00000000 FFFF` line or the end of the cheat.

### Conventions

- `(address)` = the current value stored in the address.
- **Note:** codes will only ever contain hexadecimal characters (`0`-`F`). Any other characters (like `WXYZ`) in the
  following descriptions are for documentation purposes only.
- Addresses are written as `XXXXXX` and refer to `$80XXXXXX` in RAM unless otherwise stated.

### 32-Bit Code Types

8 Char by 8 Char code types (includes 32 bit codes). Several 8- and 16-bit types are also listed here, as they need the
longer format.

| Code | Name | Description |
| --- | --- | --- |
| `90XXXXXX YYYYYYYY` | 32-Bit Constant Write | Poke `$80XXXXXX` with `0xYYYYYYYY`. |
| `91XXXXXX YYYYYYYY` | 32-Bit Constant Bit Set | OR `($80XXXXXX)` with `0xYYYYYYYY` and Poke. |
| `92XXXXXX YYYYYYYY` | 32-Bit Constant Bit Clear | AND `($80XXXXXX)` with `~0xYYYYYYYY` and Poke. |
| `A0XXXXXX YYYYYYYY` | 32-Bit If Equal To | Activate next code if `(80XXXXXX) == 0xYYYYYYYY`. |
| `A1XXXXXX YYYYYYYY` | 32-Bit If Not Equal To | Activate next code if `(80XXXXXX) != 0xYYYYYYYY`. |
| `A2XXXXXX YYYYYYYY` | 32-Bit If Less Than | Activate next code if `(80XXXXXX) < 0xYYYYYYYY`. |
| `A3XXXXXX YYYYYYYY` | 32-Bit If Greater Than | Activate next code if `(80XXXXXX) > 0xYYYYYYYY`. |
| `60XXXXXX YYYYYYYY` | 32-Bit Increment Once | Poke `$80XXXXXX` with `($80XXXXXX) + 0xYYYYYYYY`. |
| `61XXXXXX YYYYYYYY` | 32-Bit Decrement Once | Poke `$80XXXXXX` with `($80XXXXXX) - 0xYYYYYYYY`. |
| `A5000XXX YYYYYYYY` | 32-Bit Scratchpad Constant Write | Poke `$1F800XXX` with `YYYYYYYY`, where `XXX` is between `000` & `3FF`. |
| `A6XXXXXX YYYYZZZZ` | 16-Bit If Equal To Write | If `(80XXXXXX) == 0xYYYY`, Poke `$80XXXXXX` with `0xZZZZ`. A single line alternative to a `D0`/`80` code pair which uses the same address. |
| `A7XXXXXX YYYYZZZZ` | 16-Bit If Equal To Write with Restore | If `(80XXXXXX) == 0xYYYY`, Poke `$80XXXXXX` with `0xZZZZ`. On disabling the cheat, if `(80XXXXXX) == 0xZZZZ`, Poke `$80XXXXXX` with `0xYYYY`. This can be used for an ASM cheat that has poked dynamic memory with less danger of crashing the game, or for 16:9 cheats to go back to 4:3 when disabled. |
| `F0XXXXXX HHSSULLL` | 8-Bit Force Range | If `(80XXXXXX) < 0xLL`, Poke `$80XXXXXX` with `0xSS`. If `(80XXXXXX) > 0xUL`, Poke `$80XXXXXX` with `0xHH`. |
| `F1XXXXXX ULULLLLL` | 16-Bit Force Range to Limit | If `(80XXXXXX) < 0xLLLL`, Poke `$80XXXXXX` with `0xLLLL`. If `(80XXXXXX) > 0xULUL`, Poke `$80XXXXXX` with `0xULUL`. |
| `F2XXXXXX ULULLLLL` | 16-Bit Force Range to Opposite Limit | If `(80XXXXXX) < 0xLLLL`, Poke `$80XXXXXX` with `0xULUL`. If `(80XXXXXX) > 0xULUL`, Poke `$80XXXXXX` with `0xLLLL`. |
| `F5XXXXXX YYYYZZZZ` | 16-Bit Toggle | If `(80XXXXXX) == 0xYYYY`, Poke `$80XXXXXX` with `0xZZZZ`. If `(80XXXXXX) == 0xZZZZ`, Poke `$80XXXXXX` with `0xYYYY`. |

#### `F3`: 16-Bit Force Range

```
F3XXXXXX ULULLLLL
F3000000 HHHHSSSS
```

If `(80XXXXXX) < 0xLLLL`, Poke `$80XXXXXX` with `0xSSSS`. If `(80XXXXXX) > 0xULUL`, Poke `$80XXXXXX` with `0xHHHH`.

#### `F4`: 8-Bit Find and Replace

```
F4XXXXXY 00WWSIZE
aabbccdd eeffgghh
iijjkkll mmnnoopp
AABBCCDD EEFFGGHH
IIJJKKLL MMNNOOPP
```

Find and Replace for 16 bytes.

| Field | Meaning |
| --- | --- |
| `WW` | Wildcard Byte. |
| `SIZE` | Size of Area to Search / 4, so `FFFF` = 256K. |
| `XXXXXY` | Address at the centre of the Search Area (`Y` must be even: `0/2/4/6/8/A/C/E`). |

Find `aa`,`bb`,`cc`,`dd`,`ee`,`ff`,`gg`,`hh`,`ii`,`jj`,`kk`,`ll`,`mm`,`nn`,`oo`,`pp` and replace with
`AA`,`BB`,`CC`,`DD`,`EE`,`FF`,`GG`,`HH`,`II`,`JJ`,`KK`,`LL`,`MM`,`NN`,`OO`,`PP`.

Any byte matching the `WW` character in the find bytes will be ignored. Any byte matching the `WW` character in the
replace bytes will be ignored; ideally all bytes in the replace line should be `WW`, with the exception of where an
actual replacement is required.

### 16-Bit Code Types

| Code | Name | Description |
| --- | --- | --- |
| `80XXXXXX YYYY` | 16-Bit Constant Write | Poke `$80XXXXXX` with `0xYYYY`. **COMMON** |
| `81XXXXXX YYYY` | 16-Bit Constant Bit Set | OR `($80XXXXXX)` with `0xYYYY` and Poke. |
| `82XXXXXX YYYY` | 16-Bit Constant Bit Clear | AND `($80XXXXXX)` with `~0xYYYY` and Poke. |
| `D0XXXXXX YYYY` | 16-Bit If Equal To | Activate next code if `(80XXXXXX) == 0xYYYY`. |
| `D1XXXXXX YYYY` | 16-Bit If Not Equal To | Activate next code if `(80XXXXXX) != 0xYYYY`. |
| `D2XXXXXX YYYY` | 16-Bit If Less Than | Activate next code if `(80XXXXXX) < 0xYYYY`. |
| `D3XXXXXX YYYY` | 16-Bit If Greater Than | Activate next code if `(80XXXXXX) > 0xYYYY`. |
| `D4000000 YYYY` | 16-Bit Universal Joker | Activates the next code when the buttons in `YYYY` are pressed. Add up the hex values to combine into a multi-button joker. See the [button table](#button-values). |
| `10XXXXXX YYYY` | 16-Bit Increment Once | Poke `$80XXXXXX` with `($80XXXXXX) + 0xYYYY`. |
| `11XXXXXX YYYY` | 16-Bit Decrement Once | Poke `$80XXXXXX` with `($80XXXXXX) - 0xYYYY`. |
| `1F000XXX YYYY` | 16-Bit Scratchpad Constant Write | Poke `$1F800XXX` with `YYYY`, where `XXX` is between `000` & `3FF`. |

### 8-Bit Code Types

| Code | Name | Description |
| --- | --- | --- |
| `30XXXXXX 00YY` | 8-Bit Constant Write | Poke `$80XXXXXX` with `0xYY`. **COMMON** |
| `31XXXXXX 00YY` | 8-Bit Constant Bit Set | OR `($80XXXXXX)` with `0xYY` and Poke. |
| `32XXXXXX 00YY` | 8-Bit Constant Bit Clear | AND `($80XXXXXX)` with `~0xYY` and Poke. |
| `E0XXXXXX 00YY` | 8-Bit If Equal To | Activate next code if `(80XXXXXX) == 0xYY`. |
| `E1XXXXXX 00YY` | 8-Bit If Not Equal To | Activate next code if `(80XXXXXX) != 0xYY`. |
| `E2XXXXXX 00YY` | 8-Bit If Less Than | Activate next code if `(80XXXXXX) < 0xYY`. |
| `E3XXXXXX 00YY` | 8-Bit If Greater Than | Activate next code if `(80XXXXXX) > 0xYY`. |
| `20XXXXXX 00YY` | 8-Bit Increment Once | Poke `$80XXXXXX` with `($80XXXXXX) + 0xYY`. |
| `21XXXXXX 00YY` | 8-Bit Decrement Once | Poke `$80XXXXXX` with `($80XXXXXX) - 0xYY`. |
| `A8XXXXXX YYZZ` | 8-Bit If Equal To Write with Restore | If `(80XXXXXX) == 0xYY`, Poke `$80XXXXXX` with `0xZZ`. On disabling the cheat, if `(80XXXXXX) == 0xZZ`, Poke `$80XXXXXX` with `0xYY`. This can be used for an ASM cheat that has poked dynamic memory with less danger of crashing the game, or for 16:9 cheats to go back to 4:3 when disabled. This is a byte type sister to `A7`, and just like the `A7` type this is unique to DuckStation. |

### Copy Data Code Types

#### `C2`: Copy Memory

```
C2XXXXXX YYYY
80ZZZZZZ 0000
```

Copy memory between `$80XXXXXX` and `$80XXXXXX+0xYYYY` to `$80ZZZZZZ`.

#### `50`: Serial Repeater/Slide

```
5000PPQQ TTTT
X0YYYYYY ZZZZ
```

Pokes multiple serially increasing addresses with a possibly increasing value.

| Field | Meaning |
| --- | --- |
| `poke_size` = `X0` | `30` for byte, `80` for word or `90` for longword. |
| `start_address` = `YYYYYY` | |
| `start_value` = `ZZZZ` | `ZZZZZZZZ` for type `90`. For types `30` and `80`, the value is 16-bit and wraps at `FFFF`; type `30` pokes its low byte. |
| `number_of_addresses` = `PP` | Needs to be > `02` to be worthwhile. |
| `address_step` = `QQ` | Commonly `01` for type `30`, `02` for type `80`, `04` for type `90`. |
| `value_step` = `TTTT` | Most commonly `0000`. |

#### `53`: Improved Serial Repeater/Slide

```
53WVPPPP QQQQTTTT
X0YYYYYY ZZZZZZZZ
```

Pokes multiple serially changing addresses with a possibly changing value.

| Field | Meaning |
| --- | --- |
| `address_change` = `W` | `0` = increasing, `1` = decreasing. |
| `value_change` = `V` | `0` = increasing, `1` = decreasing. |
| `poke_size` = `X0` | `30` for byte, `80` for word or `90` for longword. |
| `start_address` = `YYYYYY` | |
| `start_value` = `ZZZZZZZZ` | |
| `number_of_addresses` = `PPPP` | Needs to be > `02` to be worthwhile. |
| `address_step` = `QQQQ` | Commonly `01` for type `30`, `02` for type `80`, `04` for type `90`. |
| `value_step` = `TTTT` | Most commonly `0000`. |

### Block Write Code Types

These write a block of `NNNNNNNN` 32-bit words starting at `$80XXXXXX` in a single code. Each word is written exactly as
a `90` code would write it. They are much faster than long lists of `90`/`80`/`30` codes, so use them for big ASM
patches. These are unique to DuckStation. (An [Assembly](#assembly) code may be easier to write and read.)

The whole block must be within RAM: it can't run past the end of the RAM size (2MB by default, or the size set by
`OverrideRAMSize`), or past the mapped RAM window. With a retail BIOS, reaching the upper 8MB of a 16MB setup
requires `OverrideRAMSize = 16MBForced`. The header and data lines can't use `?` options. If a
`D0`/`D1`/`D2`/`D3`/`E0`/`E1`/`E2`/`E3`/`A0`/`A1`/`A2`/`A3`/`D4` conditional before one of these codes isn't met, the
whole block is skipped.

#### `A9`: 32-Bit Block Write

```
A9XXXXXX NNNNNNNN
aaaaaaaa bbbbbbbb
cccccccc dddddddd
........ ........
```

Poke `NNNNNNNN` words starting at `$80XXXXXX` with `aaaaaaaa`,`bbbbbbbb`,`cccccccc`,`dddddddd`... in that order. There
are `NNNNNNNN/2` data lines (rounded up), and if `NNNNNNNN` is odd the last value on the last line is ignored; use
`00000000` for it.

For example:

```
A9010000 00000003
3C028001 8C420010
24420001 00000000  <- 00000000 is ignored
```

This is the same as:

```
90010000 3C028001
90010004 8C420010
90010008 24420001
```

#### `AA`: 32-Bit Block If Equal To Write with Restore

```
AAXXXXXX NNNNNNNN
aaaaaaaa AAAAAAAA
bbbbbbbb BBBBBBBB
cccccccc CCCCCCCC
........ ........
```

There are `NNNNNNNN` data lines. If **ALL** of the `NNNNNNNN` words starting at `$80XXXXXX` equal
`aaaaaaaa`,`bbbbbbbb`,`cccccccc`... then Poke them with `AAAAAAAA`,`BBBBBBBB`,`CCCCCCCC`... If any word doesn't match,
nothing is poked, so a different overlay never gets half patched. On disabling the cheat, if **ALL** of the words equal
`AAAAAAAA`,`BBBBBBBB`,`CCCCCCCC`... they are poked back with `aaaaaaaa`,`bbbbbbbb`,`cccccccc`... This is a block sister
to `A7`, and like `A7` it is good for ASM cheats in overlays, or 16:9 cheats that go back to 4:3 when disabled.

#### `AB`: 32-Bit Block If Equal To Write

```
ABXXXXXX NNNNNNNN
aaaaaaaa AAAAAAAA
bbbbbbbb BBBBBBBB
........ ........
```

The same as `AA`, but without the restore when the cheat is disabled.

For example:

```
AB0A1230 00000003
0C02A4B6 00000000  <- jal 0x800A92D8  -> nop
24020001 24020000  <- addiu v0,zero,1 -> addiu v0,zero,0
AE020010 AE000010  <- sw v0,16(s0)    -> sw zero,16(s0)
```

This only patches `$800A1230`-`$800A123B` if all 3 original instructions are there.

> Code types `FB`, `FC`, `FD` and `FE` are reserved for DuckStation's internal use, and cheats that use them won't load.

### Block Conditionals

If the condition is met, these will execute all the following codes until either a `00000000 FFFF` line is reached or
the end of that cheat is reached. You should always use a `00000000 FFFF` line though (don't be lazy!).

```
C0XXXXXX YYYY
........ ....
00000000 FFFF
```

| Code | Name | Description |
| --- | --- | --- |
| `A4XXXXXX YYYYYYYY` | 32-Bit Master Code | If `($XXXXXX)` contains `0xYYYYYYYY`, poke all following codes for the rest of the cheat or until it reaches the `00000000 FFFF` line. |
| `C0XXXXXX YYYY` | 16-Bit Master Code | If `($XXXXXX)` contains `0xYYYY`, poke all following codes for the rest of the cheat or until it reaches the `00000000 FFFF` line. |
| `C3XXXXXX 00YY` | 8-Bit Master Code | If `($XXXXXX)` is less than `0xYY`, poke all following codes for the rest of the cheat or until it reaches the `00000000 FFFF` line. |
| `C4XXXXXX 00YY` | 8-Bit Master Code | If `($XXXXXX)` is greater than `0xYY`, poke all following codes for the rest of the cheat or until it reaches the `00000000 FFFF` line. |
| `C5XXXXXX YYYY` | 16-Bit Master Code | If `($XXXXXX)` is less than `0xYYYY`, poke all following codes for the rest of the cheat or until it reaches the `00000000 FFFF` line. |
| `C6XXXXXX YYYY` | 16-Bit Master Code | If `($XXXXXX)` is greater than `0xYYYY`, poke all following codes for the rest of the cheat or until it reaches the `00000000 FFFF` line. |
| `D5000000 YYYY` | 16-Bit All Codes On | |
| `D6000000 YYYY` | 16-Bit All Codes Off | |
| `D7PQRRRR TTYYYYYY` | 24-Bit Universal BIT Joker | See [below](#d7-24-bit-universal-bit-joker). |
| `F60000PP 1F0000NN` | Multi-Conditional | Tests several conditions at once, with optional Else If and Else blocks. See [below](#f6-multi-conditional). |
| `52...... ........` | Register Master Code | Tests the cheat registers, poking all following codes for the rest of the cheat or until it reaches the `00000000 FFFF` line. See [Register Block Conditionals](#register-block-conditionals). |

#### `D7`: 24-Bit Universal BIT Joker

```
D7PQRRRR TTYYYYYY
........ ........
00000000 FFFF
```

OR the hex values to combine into a multi-button joker. Because it is BIT based, it is better than `D4`, `D5`, `D6` or
using a `D0` joker, as you do not need to worry about any other buttons being pressed at the same time, and you get both
analog sticks for extra functionality. Note: if you just want to use it as an enhanced joker, use
`D7000000 00YYYYYY` when the buttons/directions are pressed, or `D7100000 00YYYYYY` when you want to ensure they are not
all pressed.

`YYYYYY` specifies the buttons to check; see the [button table](#button-values).

| `P` | Meaning |
| --- | --- |
| `0` | Check **ALL** `YYYYYY` bits are set |
| `1` | Check **NOT ALL** `YYYYYY` bits are set, i.e. at least one is clear. For a single button, this means it is not pressed. |

Only the lowest bit of `P` is used, so `2` is the same as `0`.

`QRRRR TT` provides the capability of only activating the following codes after the keys have been held for a set
number of frames. `003C` = 60 Frames = 1 Second at 100% Speed. "Held" means the `P` check passes.

| `Q` | Frame Comparison |
| --- | --- |
| `0` | Don't do any comparison. The register isn't used. |
| `1` | Check that the button combination has been held down for exactly `RRRR` frames. |
| `2` | Check that the button combination has been held down for less than `RRRR` frames. |
| `3` | Check that the button combination has been held down for more than `RRRR` frames. |
| `4` | Check that the button combination has been held down for anything but `RRRR` frames. |

Any other `Q` value never activates the following codes.

| Field | Meaning |
| --- | --- |
| `TT` | Cheat register `00`-`FF` that counts the frames, when `Q` isn't `0`. `00` is a register like any other. Registers are shared by all cheats for a game (see [Register Code Types](#register-code-types)), so give each button combination its own register. |
| `RRRR` | `0000` to `FFFF`, Frame Comparison Value. |

When `Q` isn't `0`, each frame the check passes adds 1 to the register before comparing it, so it is `1` on the first
frame. Any frame the check fails sets the register to `0` and skips the following codes, including any `D7` lines
before the `00000000 FFFF` line.

> **Note:** each `D7` line that runs with a frame comparison updates the register, in the order of the codes. Lines
> sharing a register should check the same buttons:
>
> - With the same buttons, the register goes up by the number of lines each frame, e.g. if you have 2 `D7` lines
>   accessing register `05`, then after 60 frames register `05` will contain 120 (`0x78`). The first line sees `1`,
>   `3`, `5`... and the second `2`, `4`, `6`..., so a `Q` = `1` comparison only matches the values its own line sees.
> - With different buttons, a line whose buttons aren't held sets the register back to `0`, so the other line sees
>   `1` on every frame: an exact `0001` comparison activates every frame, and longer counts are never reached.

It will then poke all following codes for the rest of the cheat or until it reaches the `00000000 FFFF` line.

#### Button Values

Used by [`D4`](#16-bit-code-types) (`YYYY`, add up the values) and [`D7`](#d7-24-bit-universal-bit-joker) (`YYYYYY`,
OR the values).

| `D4` (`YYYY`) | `D7` (`YYYYYY`) | Button |
| --- | --- | --- |
| `0000` | - | Nothing |
| `0001` | `000001` | L2 Button |
| `0002` | `000002` | R2 Button |
| `0004` | `000004` | L1 Button |
| `0008` | `000008` | R1 Button |
| `0010` | `000010` | Triangle Button |
| `0020` | `000020` | Circle Button |
| `0040` | `000040` | X Button |
| `0080` | `000080` | Square Button |
| `0100` | `000100` | Select Button |
| `0200` | `000200` | L3 Button |
| `0400` | `000400` | R3 Button |
| `0800` | `000800` | Start Button |
| `1000` | `001000` | Up Direction (Digital) |
| `2000` | `002000` | Right Direction (Digital) |
| `4000` | `004000` | Down Direction (Digital) |
| `8000` | `008000` | Left Direction (Digital) |
| - | `010000` | Up (Right Thumb) |
| - | `020000` | Right (Right Thumb) |
| - | `040000` | Down (Right Thumb) |
| - | `080000` | Left (Right Thumb) |
| - | `100000` | Up (Left Thumb) |
| - | `200000` | Right (Left Thumb) |
| - | `400000` | Down (Left Thumb) |
| - | `800000` | Left (Left Thumb) |

#### `F6`: Multi-Conditional

```
F60000PP 1F0000NN
........ ........  <- NN condition lines
........ ........  <- codes to poke
00000000 FFFF
```

Tests several conditions at once, and can be followed by Else If and Else blocks:

| Code | Name | Description |
| --- | --- | --- |
| `F60000PP 1F0000NN` | If | If the conditions on the next `NN` lines are met, poke all codes after them until the end of the block. |
| `F60000PP E15E1FNN` | Else If | The same, but only tested if the conditions of all previous blocks weren't met. Optional, and can be repeated. |
| `F6000000 E15E0000` | Else | Poke all following codes until the end of the block if the conditions of all previous blocks weren't met. Has no condition lines. Optional, and must come last. |

| `PP` | Meaning |
| --- | --- |
| `00` | **ALL** conditions must be met (AND) |
| `01` | **AT LEAST ONE** condition must be met (OR) |

`NN` is the number of condition lines, from `01` to `FF`. Each line can be any of these types:

| Condition | Met If |
| --- | --- |
| `A0`, `A1`, `A2`, `A3` | Same comparison as the [32-bit code](#32-bit-code-types). |
| `D0`, `D1`, `D2`, `D3` | Same comparison as the [16-bit code](#16-bit-code-types). |
| `E0`, `E1`, `E2`, `E3` | Same comparison as the [8-bit code](#8-bit-code-types). |
| `E4XXXXXX 00YY` | `(80XXXXXX) & 0xYY == 0xYY`, i.e. **ALL** `YY` bits are set. Only available inside `F6`. |
| `E5XXXXXX 00YY` | `(80XXXXXX) & 0xYY == 0`, i.e. **ALL** `YY` bits are clear. Only available inside `F6`. |
| `D7PQRRRR TTYYYYYY` | Same check as [`D7`](#d7-24-bit-universal-bit-joker), including the frame comparison. It doesn't need its own `00000000 FFFF` line here. |

Any other condition type (even `D4`; use `D7` instead), an `NN` of `00` or a `PP` other than `00` or `01` stops the rest
of the cheat from being poked.

An Else If or Else line must come directly after the previous block, otherwise it is skipped along with its codes. The
`00000000 FFFF` line between them can be left out, but the last block needs one if more codes follow it.

For example:

```
F6000000 1F000002  <- If ALL of the next 2 conditions are met
E0012340 0003      <- Condition 1: (80012340) is 0x03
D7000000 00000040  <- Condition 2: the X button is pressed
80012350 0063      <- Poke $80012350 with 0x0063
00000000 FFFF
F6000001 E15E1F02  <- Else if AT LEAST ONE of the next 2 conditions is met
E0012340 0004      <- Condition 1: (80012340) is 0x04
E4012341 0080      <- Condition 2: the top bit of (80012341) is set
80012350 0032      <- Poke $80012350 with 0x0032
00000000 FFFF
F6000000 E15E0000  <- Else
80012350 0000      <- Poke $80012350 with 0x0000
00000000 FFFF
```

> **Note:** some combinations with other conditionals don't work as you might expect:
>
> - Blocks can't be nested. When the conditions aren't met, the block ends at the first `00000000 FFFF`, Else If or Else
>   line, even if that line was meant for another block conditional inside it.
> - A "Next code" conditional before an `F6` line only skips that line, not the whole block. Add it to the condition
>   lines instead.
> - All `NN` conditions are always tested, so each `D7` line with a frame comparison updates its register even if
>   another condition has already decided the result. In an Else If, this only happens on frames where the conditions of
>   all previous blocks weren't met. On other frames, the register keeps its value.

### Other Code Types

These are only needed on hardware, when you can't enable & disable codes after the game has started without the use of
delays or global jokers. They are supported by DuckStation, but ideally don't use them if you can help it.

| Code | Name |
| --- | --- |
| `C1XXXXXX YYYY` | Activate Codes On Delay |

### Register Code Types

These codes utilise the 256 internal global 32-bit cheat registers. As they are global, they will work across all cheats
for a game, so be careful not to re-use registers unintentionally. Type `51` codes can be used to copy and manipulate
register contents between registers and memory. Type `52` codes are [block conditionals](#register-block-conditionals)
that you can test the registers with and branch accordingly.

These code types will only need to be used with very advanced cheats. Only use them if you need them, as they may blow
your mind...

#### General Notes

| Notation | Meaning |
| --- | --- |
| `RegXX` or `RegYY` | The immediate value of the register. |
| `(RegXX)` or `(RegYY)` | The indirect value of the register = contents of the address held in `RegXX` or `RegYY`. |
| `TTTTTTTT` | Write to Address `TTTTTTTT`. |
| `(TTTTTTTT)` | Read from Address `TTTTTTTT`. |
| `ZZ`, `ZZZZ`, `ZZZZZZZZ` | Value. |

Note: `RegXX`, `RegYY` and `RegWW` can be the same register.

#### 8-Bit Operations

| Code | Name | Description | Operation |
| --- | --- | --- | --- |
| `510000XX TTTTTTTT` | 8-Bit Address Write from Register | Poke address `TTTTTTTT` with the 8-bit contents of Register `XX`. | `u8Poke TTTTTTTT, RegXX` |
| `510100XX TTTTTTTT` | 8-Bit Address Read to Register | Peek the 8-bit contents of address `TTTTTTTT` and store it in Register `XX`. | `u8Poke RegXX, (TTTTTTTT)` |
| `510200XX 000000ZZ` | 8-Bit Indirect Register Write | Poke `ZZ` to the 32-bit address stored in Register `XX`. | `u8Poke (RegXX), ZZ` |
| `5103YYXX 000000ZZ` | 8-Bit Register Addition | Add `ZZ` and the 8-bit contents of Register `YY` together and write the result to Register `XX`. | `u8Poke RegXX, RegYY + ZZ` |
| `5104YYXX 000000ZZ` | 8-Bit Indirect Register Write with Addition | Add `ZZ` and the 8-bit contents of Register `YY` together and write the result to the 32-bit address stored in Register `XX`. | `u8Poke (RegXX), RegYY + ZZ` |
| `510500XX 000000ZZ` | 8-Bit Direct Register Write | Poke `ZZ` to Register `XX`. | `u8Poke RegXX, ZZ` |
| `5106YYXX ZZZZZZZZ` | 8-Bit Indirect Register Read | Peek the 8-bit contents of (32-bit address in Register `YY` + `ZZZZZZZZ`) and write it to Register `XX`. | `u8Poke RegXX, (RegYY + ZZZZZZZZ)` |
| `510700XX YYYY00ZZ` | 8-Bit Indirect Register Write of an Array of Arrays element | See [below](#5107-array-of-arrays-element-write). | |

#### `5107`: Array of Arrays Element Write

```
510700XX YYYY00ZZ
```

8-Bit Indirect Register Write of an Array of Arrays element. It will require four consecutive cht registers to be set up
in a separate cheat for it to do anything.

| Field | Meaning |
| --- | --- |
| `XX` | Will be the 1st of 4 consecutive cht registers that will be used. |
| `YYYY` | Will be the index of the array to be changed. |
| `ZZ` | Will be the value to poke. |

Example:

```ini
[Technique Slot Modifier\*MASTER* Select Slot No. (1 - 1349) for following cheats]
OptionRange = 1:1349
518500F1 001CF3C3
514500F2 0000000F
514500F3 0000????
514500F4 0000D0D0

[Technique Slot Modifier\Select Technique 6]
OptionRange = 0x00:0xFF
510700F1 000D00??
```

| Line | Meaning |
| --- | --- |
| `518500F1 001CF3C3` | `F1` is the base cheat register; `1CF3C3` is the first address in Slot 1. |
| `514500F2 0000000F` | `F2` = `F1` + 1; `0F` is the difference between the 1st addresses of Slot 1 & Slot 2. |
| `514500F3 0000????` | `F3` = `F1` + 2; `????` is the selected value. |
| `514500F4 0000D0D0` | `F4` = `F1` + 3; this must always be `D0D0` as it ensures the next cheat only works if this cheat has been enabled at least once. |
| `510700F1 000D00??` | `F1` is the base cheat register as above, and `000D` is the address offset, so `1CF3C3 + 000D` for Slot 1, or indeed `1CF3C3 + (0xF * 1349) + 000D` for Slot 1349 (this is automatically calculated, so you only have to worry about `000D`). |

> **Note:** make sure you use cht registers not used by other cheats for the game. Here I've used `F1`-`F4`; I could
> equally have used `01`-`04`, `10`-`13`, `8D`-`90` or `FC`-`FF`, or pretty much any 4 cht registers.

#### 16-Bit Operations

| Code | Name | Description | Operation |
| --- | --- | --- | --- |
| `514000XX TTTTTTTT` | 16-Bit Address Write from Register | Poke address `TTTTTTTT` with the 16-bit contents of Register `XX`. | `u16Poke TTTTTTTT, RegXX` |
| `514100XX TTTTTTTT` | 16-Bit Address Read to Register | Peek the 16-bit contents of address `TTTTTTTT` and store it in Register `XX`. | `u16Poke RegXX, (TTTTTTTT)` |
| `514200XX 0000ZZZZ` | 16-Bit Indirect Register Write | Poke `ZZZZ` to the 32-bit address stored in Register `XX`. | `u16Poke (RegXX), ZZZZ` |
| `5143YYXX 0000ZZZZ` | 16-Bit Register Addition | Add `ZZZZ` and the 16-bit contents of Register `YY` together and write the result to Register `XX`. | `u16Poke RegXX, RegYY + ZZZZ` |
| `5144YYXX 0000ZZZZ` | 16-Bit Indirect Register Write with Addition | Add `ZZZZ` and the 16-bit contents of Register `YY` together and write the result to the 32-bit address stored in Register `XX`. | `u16Poke (RegXX), RegYY + ZZZZ` |
| `514500XX 0000ZZZZ` | 16-Bit Direct Register Write | Poke `ZZZZ` to Register `XX`. | `u16Poke RegXX, ZZZZ` |
| `5146YYXX ZZZZZZZZ` | 16-Bit Indirect Register Read | Peek the 16-bit contents of (32-bit address in Register `YY` + `ZZZZZZZZ`) and write it to Register `XX`. | `u16Poke RegXX, (RegYY + ZZZZZZZZ)` |
| `514700XX YYYYZZZZ` | 16-Bit Indirect Register Write of an Array of Arrays element | It will require four consecutive cht registers to be set up in a separate cheat for it to do anything. `XX` will be the 1st of 4 consecutive cht registers that will be used; `YYYY` will be the index of the array to be changed; `ZZZZ` will be the value to poke. See type [`5107`](#5107-array-of-arrays-element-write) for an example; just replace `510700F1 000000??` with `514700F1 0000????`. | |

#### 32-Bit Operations

| Code | Name | Description | Operation |
| --- | --- | --- | --- |
| `518000XX TTTTTTTT` | 32-Bit Address Write from Register | Poke address `TTTTTTTT` with the 32-bit contents of Register `XX`. | `u32Poke TTTTTTTT, RegXX` |
| `518100XX TTTTTTTT` | 32-Bit Address Read to Register | Peek the 32-bit contents of address `TTTTTTTT` and store it in Register `XX`. | `u32Poke RegXX, (TTTTTTTT)` |
| `518200XX ZZZZZZZZ` | 32-Bit Indirect Register Write | Poke `ZZZZZZZZ` to the 32-bit address stored in Register `XX`. | `u32Poke (RegXX), ZZZZZZZZ` |
| `5183YYXX ZZZZZZZZ` | 32-Bit Register Addition | Add `ZZZZZZZZ` and the 32-bit contents of Register `YY` together and write the result to Register `XX`. | `u32Poke RegXX, RegYY + ZZZZZZZZ` |
| `5184YYXX ZZZZZZZZ` | 32-Bit Indirect Register Write with Addition | Add `ZZZZZZZZ` and the 32-bit contents of Register `YY` together and write the result to the 32-bit address stored in Register `XX`. | `u32Poke (RegXX), RegYY + ZZZZZZZZ` |
| `518500XX ZZZZZZZZ` | 32-Bit Direct Register Write | Poke `ZZZZZZZZ` to Register `XX`. Note: This is useful to write the actual address to a register. | `u32Poke RegXX, ZZZZZZZZ` |
| `5186YYXX ZZZZZZZZ` | 32-Bit Indirect Register Read | Peek the 32-bit contents of (32-bit address in Register `YY` + `ZZZZZZZZ`) and write it to Register `XX`. | `u32Poke RegXX, (RegYY + ZZZZZZZZ)` |
| `5187.... ........` | Not in use | Utilise 2 * `5147` cheats. | |

#### Generic Register Operations

All of these generic register-only codes are 32-bit, but you can read any register as a u8, u16 or a u32.

| Code | Description | Operation |
| --- | --- | --- |
| `51C0YYXX 000000RR` | Add Register `YY` to Register `XX` and store the result in Register `RR`. | `u32Poke RegRR, RegYY + RegXX` |
| `51C1YYXX 000000RR` | Subtract Register `XX` from Register `YY` and store the result in Register `RR`. | `u32Poke RegRR, RegYY - RegXX` |
| `51C2YYXX 000000RR` | Multiply Register `YY` by Register `XX` and store the result in Register `RR`. | `u32Poke RegRR, RegYY * RegXX` |
| `51C3YYXX 000000RR` | Divide Register `YY` by Register `XX` and store the result in Register `RR`. Note: If Register `XX` contains 0, `RR` will be set to 0. | `u32Poke RegRR, RegYY / RegXX` |
| `51C4YYXX 000000RR` | Divide Register `YY` by Register `XX` and store the remainder in Register `RR`. Note: If Register `XX` contains 0, `RR` will be set to `RegYY`. | `u32Poke RegRR, RegYY % RegXX` |
| `51C5YYXX 000000RR` | Bitwise AND Register `YY` and Register `XX` and store the result in Register `RR`. | `u32Poke RegRR, RegYY & RegXX` |
| `51C6YYXX 000000RR` | Bitwise OR Register `YY` and Register `XX` and store the result in Register `RR`. | `u32Poke RegRR, RegYY \| RegXX` |
| `51C7YYXX 000000RR` | Bitwise XOR Register `YY` and Register `XX` and store the result in Register `RR`. | `u32Poke RegRR, RegYY ^ RegXX` |
| `51C800XX 000000RR` | Bitwise NOT Register `XX` and store the result in Register `RR`, aka One's Complement. | `u32Poke RegRR, ~RegXX` |
| `51C9TTXX 000000RR` | Bitwise LSHIFT Register `XX` by `TT` and store the result in Register `RR`. | `u32Poke RegRR, RegXX << TT` |
| `51CATTXX 000000RR` | Bitwise RSHIFT Register `XX` by `TT` and store the result in Register `RR`. | `u32Poke RegRR, RegXX >> TT` |
| `51D0YYXX ZZZZZZZZ` | Bitwise AND Register `YY` with `ZZZZZZZZ` and store the result in Register `XX`. | `u32Poke RegXX, RegYY & ZZZZZZZZ` |
| `51D1YYXX ZZZZZZZZ` | Bitwise OR Register `YY` with `ZZZZZZZZ` and store the result in Register `XX`. | `u32Poke RegXX, RegYY \| ZZZZZZZZ` |
| `51D2YYXX ZZZZZZZZ` | Bitwise XOR Register `YY` with `ZZZZZZZZ` and store the result in Register `XX`. | `u32Poke RegXX, RegYY ^ ZZZZZZZZ` |

### Register Block Conditionals

Each of these codes pokes all following codes for the rest of the cheat, or until it reaches the `00000000 FFFF` line, if
its condition is met:

```
5200YYXX 00000000
........ ........
00000000 FFFF
```

`u8`, `u16` and `u32` give the width each register or memory value is compared at.

#### Encoding

The tables below list every supported code, but they all follow one pattern. In `52SSYYXX`, the sub-type `SS` is made
up of three fields: the top two bits give the width, the next two bits give the operands, and the low four bits give
the comparison.

| `SS` | Width |
| --- | --- |
| `00`-`3F` | `u8` |
| `40`-`7F` | `u16` |
| `80`-`BF` | `u32` |
| `C0`-`FF` | Not in use |

| Second Digit of `SS` (Within Width) | Compares `a` | Against `b` |
| --- | --- | --- |
| `0` (`00`, `40`, `80`) | `RegYY` | `RegXX` |
| `1` (`10`, `50`, `90`) | `RegXX` | `ZZ`, `ZZZZ` or `ZZZZZZZZ` |
| `2` (`20`, `60`, `A0`), comparisons `0`-`5` | `(RegYY)` | `(RegXX)` |
| `2` (`20`, `60`, `A0`), comparisons `6`-`B` | `(RegXX)` | `ZZ`, `ZZZZ` or `ZZZZZZZZ` |
| `3` (`30`, `70`, `B0`) | `RegXX` | `(TTTTTTTT)` |

| Last Digit of `SS` | Condition |
| --- | --- |
| `0` | `a == b` |
| `1` | `a != b` |
| `2` | `a > b` |
| `3` | `a >= b` |
| `4` | `a < b` |
| `5` | `a <= b` |
| `6` | `a & b == b` |
| `7` | `a & b != b` |
| `8` | `a > b && a < TT` |
| `9` | `a >= b && a <= TT` |
| `A` | `a & b == a` |
| `B` | `a & b != a` |

The range comparisons `8` and `9` take their upper bound `TT` or `TTTT` from the upper half of the second word
(`00TT00ZZ` or `TTTTZZZZ`), so they are only available when comparing against a value (second digit `1`, or `2` with
comparisons `6`-`B`), and not at 32 bits. Comparisons `C`-`F`, and any other sub-type not listed below, are never met.

#### 8-Bit Register Conditionals

| Code | Condition |
| --- | --- |
| `5200YYXX 00000000` | `u8RegYY == u8RegXX` |
| `5201YYXX 00000000` | `u8RegYY != u8RegXX` |
| `5202YYXX 00000000` | `u8RegYY > u8RegXX` |
| `5203YYXX 00000000` | `u8RegYY >= u8RegXX` |
| `5204YYXX 00000000` | `u8RegYY < u8RegXX` |
| `5205YYXX 00000000` | `u8RegYY <= u8RegXX` |
| `5206YYXX 00000000` | `u8RegYY & u8RegXX == u8RegXX` |
| `5207YYXX 00000000` | `u8RegYY & u8RegXX != u8RegXX` |
| `520AYYXX 00000000` | `u8RegYY & u8RegXX == u8RegYY` |
| `520BYYXX 00000000` | `u8RegYY & u8RegXX != u8RegYY` |
| `521000XX 000000ZZ` | `u8RegXX == ZZ` |
| `521100XX 000000ZZ` | `u8RegXX != ZZ` |
| `521200XX 000000ZZ` | `u8RegXX > ZZ` |
| `521300XX 000000ZZ` | `u8RegXX >= ZZ` |
| `521400XX 000000ZZ` | `u8RegXX < ZZ` |
| `521500XX 000000ZZ` | `u8RegXX <= ZZ` |
| `521600XX 000000ZZ` | `u8RegXX & ZZ == ZZ` |
| `521700XX 000000ZZ` | `u8RegXX & ZZ != ZZ` |
| `521800XX 00TT00ZZ` | `u8RegXX > ZZ && u8RegXX < TT` |
| `521900XX 00TT00ZZ` | `u8RegXX >= ZZ && u8RegXX <= TT` |
| `521A00XX 000000ZZ` | `u8RegXX & ZZ == u8RegXX` |
| `521B00XX 000000ZZ` | `u8RegXX & ZZ != u8RegXX` |
| `5220YYXX 00000000` | `u8(RegYY) == u8(RegXX)` |
| `5221YYXX 00000000` | `u8(RegYY) != u8(RegXX)` |
| `5222YYXX 00000000` | `u8(RegYY) > u8(RegXX)` |
| `5223YYXX 00000000` | `u8(RegYY) >= u8(RegXX)` |
| `5224YYXX 00000000` | `u8(RegYY) < u8(RegXX)` |
| `5225YYXX 00000000` | `u8(RegYY) <= u8(RegXX)` |
| `522600XX 000000ZZ` | `u8(RegXX) & ZZ == ZZ` |
| `522700XX 000000ZZ` | `u8(RegXX) & ZZ != ZZ` |
| `522800XX 00TT00ZZ` | `u8(RegXX) > ZZ && u8(RegXX) < TT` |
| `522900XX 00TT00ZZ` | `u8(RegXX) >= ZZ && u8(RegXX) <= TT` |
| `522A00XX 000000ZZ` | `u8(RegXX) & ZZ == u8(RegXX)` |
| `522B00XX 000000ZZ` | `u8(RegXX) & ZZ != u8(RegXX)` |
| `523000XX TTTTTTTT` | `u8RegXX == (TTTTTTTT)` |
| `523100XX TTTTTTTT` | `u8RegXX != (TTTTTTTT)` |
| `523200XX TTTTTTTT` | `u8RegXX > (TTTTTTTT)` |
| `523300XX TTTTTTTT` | `u8RegXX >= (TTTTTTTT)` |
| `523400XX TTTTTTTT` | `u8RegXX < (TTTTTTTT)` |
| `523500XX TTTTTTTT` | `u8RegXX <= (TTTTTTTT)` |
| `523600XX TTTTTTTT` | `u8RegXX & (TTTTTTTT) == (TTTTTTTT)` |
| `523700XX TTTTTTTT` | `u8RegXX & (TTTTTTTT) != (TTTTTTTT)` |
| `523A00XX TTTTTTTT` | `u8RegXX & (TTTTTTTT) == u8RegXX` |
| `523B00XX TTTTTTTT` | `u8RegXX & (TTTTTTTT) != u8RegXX` |

#### 16-Bit Register Conditionals

| Code | Condition |
| --- | --- |
| `5240YYXX 00000000` | `u16RegYY == u16RegXX` |
| `5241YYXX 00000000` | `u16RegYY != u16RegXX` |
| `5242YYXX 00000000` | `u16RegYY > u16RegXX` |
| `5243YYXX 00000000` | `u16RegYY >= u16RegXX` |
| `5244YYXX 00000000` | `u16RegYY < u16RegXX` |
| `5245YYXX 00000000` | `u16RegYY <= u16RegXX` |
| `5246YYXX 00000000` | `u16RegYY & u16RegXX == u16RegXX` |
| `5247YYXX 00000000` | `u16RegYY & u16RegXX != u16RegXX` |
| `524AYYXX 00000000` | `u16RegYY & u16RegXX == u16RegYY` |
| `524BYYXX 00000000` | `u16RegYY & u16RegXX != u16RegYY` |
| `525000XX 0000ZZZZ` | `u16RegXX == ZZZZ` |
| `525100XX 0000ZZZZ` | `u16RegXX != ZZZZ` |
| `525200XX 0000ZZZZ` | `u16RegXX > ZZZZ` |
| `525300XX 0000ZZZZ` | `u16RegXX >= ZZZZ` |
| `525400XX 0000ZZZZ` | `u16RegXX < ZZZZ` |
| `525500XX 0000ZZZZ` | `u16RegXX <= ZZZZ` |
| `525600XX 0000ZZZZ` | `u16RegXX & ZZZZ == ZZZZ` |
| `525700XX 0000ZZZZ` | `u16RegXX & ZZZZ != ZZZZ` |
| `525800XX TTTTZZZZ` | `u16RegXX > ZZZZ && u16RegXX < TTTT` |
| `525900XX TTTTZZZZ` | `u16RegXX >= ZZZZ && u16RegXX <= TTTT` |
| `525A00XX 0000ZZZZ` | `u16RegXX & ZZZZ == u16RegXX` |
| `525B00XX 0000ZZZZ` | `u16RegXX & ZZZZ != u16RegXX` |
| `5260YYXX 00000000` | `u16(RegYY) == u16(RegXX)` |
| `5261YYXX 00000000` | `u16(RegYY) != u16(RegXX)` |
| `5262YYXX 00000000` | `u16(RegYY) > u16(RegXX)` |
| `5263YYXX 00000000` | `u16(RegYY) >= u16(RegXX)` |
| `5264YYXX 00000000` | `u16(RegYY) < u16(RegXX)` |
| `5265YYXX 00000000` | `u16(RegYY) <= u16(RegXX)` |
| `526600XX 0000ZZZZ` | `u16(RegXX) & ZZZZ == ZZZZ` |
| `526700XX 0000ZZZZ` | `u16(RegXX) & ZZZZ != ZZZZ` |
| `526800XX TTTTZZZZ` | `u16(RegXX) > ZZZZ && u16(RegXX) < TTTT` |
| `526900XX TTTTZZZZ` | `u16(RegXX) >= ZZZZ && u16(RegXX) <= TTTT` |
| `526A00XX 0000ZZZZ` | `u16(RegXX) & ZZZZ == u16(RegXX)` |
| `526B00XX 0000ZZZZ` | `u16(RegXX) & ZZZZ != u16(RegXX)` |
| `527000XX TTTTTTTT` | `u16RegXX == (TTTTTTTT)` |
| `527100XX TTTTTTTT` | `u16RegXX != (TTTTTTTT)` |
| `527200XX TTTTTTTT` | `u16RegXX > (TTTTTTTT)` |
| `527300XX TTTTTTTT` | `u16RegXX >= (TTTTTTTT)` |
| `527400XX TTTTTTTT` | `u16RegXX < (TTTTTTTT)` |
| `527500XX TTTTTTTT` | `u16RegXX <= (TTTTTTTT)` |
| `527600XX TTTTTTTT` | `u16RegXX & (TTTTTTTT) == (TTTTTTTT)` |
| `527700XX TTTTTTTT` | `u16RegXX & (TTTTTTTT) != (TTTTTTTT)` |
| `527A00XX TTTTTTTT` | `u16RegXX & (TTTTTTTT) == u16RegXX` |
| `527B00XX TTTTTTTT` | `u16RegXX & (TTTTTTTT) != u16RegXX` |

#### 32-Bit Register Conditionals

| Code | Condition |
| --- | --- |
| `5280YYXX 00000000` | `u32RegYY == u32RegXX` |
| `5281YYXX 00000000` | `u32RegYY != u32RegXX` |
| `5282YYXX 00000000` | `u32RegYY > u32RegXX` |
| `5283YYXX 00000000` | `u32RegYY >= u32RegXX` |
| `5284YYXX 00000000` | `u32RegYY < u32RegXX` |
| `5285YYXX 00000000` | `u32RegYY <= u32RegXX` |
| `5286YYXX 00000000` | `u32RegYY & u32RegXX == u32RegXX` |
| `5287YYXX 00000000` | `u32RegYY & u32RegXX != u32RegXX` |
| `528AYYXX 00000000` | `u32RegYY & u32RegXX == u32RegYY` |
| `528BYYXX 00000000` | `u32RegYY & u32RegXX != u32RegYY` |
| `529000XX ZZZZZZZZ` | `u32RegXX == ZZZZZZZZ` |
| `529100XX ZZZZZZZZ` | `u32RegXX != ZZZZZZZZ` |
| `529200XX ZZZZZZZZ` | `u32RegXX > ZZZZZZZZ` |
| `529300XX ZZZZZZZZ` | `u32RegXX >= ZZZZZZZZ` |
| `529400XX ZZZZZZZZ` | `u32RegXX < ZZZZZZZZ` |
| `529500XX ZZZZZZZZ` | `u32RegXX <= ZZZZZZZZ` |
| `529600XX ZZZZZZZZ` | `u32RegXX & ZZZZZZZZ == ZZZZZZZZ` |
| `529700XX ZZZZZZZZ` | `u32RegXX & ZZZZZZZZ != ZZZZZZZZ` |
| `529A00XX ZZZZZZZZ` | `u32RegXX & ZZZZZZZZ == u32RegXX` |
| `529B00XX ZZZZZZZZ` | `u32RegXX & ZZZZZZZZ != u32RegXX` |
| `52A0YYXX 00000000` | `u32(RegYY) == u32(RegXX)` |
| `52A1YYXX 00000000` | `u32(RegYY) != u32(RegXX)` |
| `52A2YYXX 00000000` | `u32(RegYY) > u32(RegXX)` |
| `52A3YYXX 00000000` | `u32(RegYY) >= u32(RegXX)` |
| `52A4YYXX 00000000` | `u32(RegYY) < u32(RegXX)` |
| `52A5YYXX 00000000` | `u32(RegYY) <= u32(RegXX)` |
| `52A600XX ZZZZZZZZ` | `u32(RegXX) & ZZZZZZZZ == ZZZZZZZZ` |
| `52A700XX ZZZZZZZZ` | `u32(RegXX) & ZZZZZZZZ != ZZZZZZZZ` |
| `52AA00XX ZZZZZZZZ` | `u32(RegXX) & ZZZZZZZZ == u32(RegXX)` |
| `52AB00XX ZZZZZZZZ` | `u32(RegXX) & ZZZZZZZZ != u32(RegXX)` |
| `52B000XX TTTTTTTT` | `u32RegXX == (TTTTTTTT)` |
| `52B100XX TTTTTTTT` | `u32RegXX != (TTTTTTTT)` |
| `52B200XX TTTTTTTT` | `u32RegXX > (TTTTTTTT)` |
| `52B300XX TTTTTTTT` | `u32RegXX >= (TTTTTTTT)` |
| `52B400XX TTTTTTTT` | `u32RegXX < (TTTTTTTT)` |
| `52B500XX TTTTTTTT` | `u32RegXX <= (TTTTTTTT)` |
| `52B600XX TTTTTTTT` | `u32RegXX & (TTTTTTTT) == (TTTTTTTT)` |
| `52B700XX TTTTTTTT` | `u32RegXX & (TTTTTTTT) != (TTTTTTTT)` |
| `52BA00XX TTTTTTTT` | `u32RegXX & (TTTTTTTT) == u32RegXX` |
| `52BB00XX TTTTTTTT` | `u32RegXX & (TTTTTTTT) != u32RegXX` |
