# RobRunExternal

External overlay for ROB RUN. It renders ESP, radar, and aim assist over the game and uses a WebView2 menu. Game state is read through a small kernel driver.

## Features

- Player ESP: boxes, skeletons, head markers, chams, names, weapons, distance, armor, crouch state, and local health.
- Loot ESP: loose items, loot nodes, containers, doors, dropped loot, and vehicle loot with rarity filters.
- Vehicle ESP: markers, chams, and occupant labels when seat data is readable.
- Aim assist: selectable joint groups, FOV limit, smoothing, visibility check, range limit, and a configurable hold key.
- Radar: local radar with optional loot, container, door, and vehicle markers.
- Customizable Liquid-style menu: acrylic glass, live search, emoji navigation, and configurable accent colour, background colour, and opacity.
- Settings persist to `%APPDATA%\RobRun\RobRun.ini`. A `RobRun.ini` beside the executable takes precedence.

## Requirements

- Windows 10 or 11, x64.
- Visual Studio with the Desktop development with C++ workload.
- Windows Driver Kit, for the driver target.
- WebView2 Runtime.

## Build

```powershell
build.cmd -Target All
```

Outputs:

- `build/overlay/RobRun.exe`
- `build/driver/RobRun.sys`
- `build/mapper/RobRunMapper.exe`

Assemble a release directory with:

```powershell
build.cmd -Target All -Deploy
```

The runtime files are written to `dist/`.

## Usage

1. Run `map-driver.cmd` as administrator to map `RobRun.sys`.
2. Start ROB RUN.
3. Run `run.cmd`.
4. Press `F1` to open or close the menu, `Insert` to toggle the overlay, and `End` to exit.

## Menu appearance

The menu theme is stored with the other settings in `RobRun.ini`. Use the Appearance page or edit the file directly:

| Key | Meaning | Default |
| --- | --- | --- |
| `ui_accent` | Accent colour (`0xRRGGBB`) | `0x4C8DFF` |
| `ui_bg` | Menu background colour (`0xRRGGBB`) | `0x0A0E16` |
| `ui_opacity` | Menu opacity, 20-100 | `82` |

Colour values accept decimal or `0xRRGGBB` notation:

```ini
ui_accent=0x4C8DFF
ui_bg=0x0A0E16
ui_opacity=82
```

The native acrylic tint follows `ui_bg` and `ui_opacity`. Press Save in the menu to write changes immediately; settings also save when the overlay exits.

## Layout

- `src/overlay`: user-mode overlay, ESP, radar, aim assist, and menu.
- `src/driver`: kernel driver that serves memory requests.
- `src/mapper`: kdmapper-based driver mapper.
- `resources`: WebView2 menu and Windows resources.
- `offsets`: generated offset reports.
- `third_party/webview2`: vendored WebView2 SDK.

## Offsets

The generated headers `src/overlay/robrun_offsets.h` and `src/overlay/robrun_sdk_offsets.h` contain the managed field offsets and static globals for the current game build. The matching reports are in `offsets/`. Regenerate them after every game patch.
