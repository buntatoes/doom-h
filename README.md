# doom-h

[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/License-PolyForm_Noncommercial_1.0.0-orange.svg)](LICENSE)

`doom-h` is a clean-room 2.5D WAD/BSP first-person engine written in [H](https://h-lang.dev). It loads standard IWAD and PWAD archives (such as Freedoom) and includes a built-in `--demo` map and `--procedural` floor mode so it can run without external assets.

## Supported Platforms

- **Linux:** Wayland (Hyprland, KDE Plasma, GNOME) and X11
- **FreeBSD:** X11 and Wayland
- **macOS:** Native Cocoa windowing
- **Windows:** Native Win32 windowing

## Install

Linux, FreeBSD, and macOS (installs to `/opt/doom-h` with desktop or `.app` launcher and Freedoom WADs):

```sh
curl -fsSL https://raw.githubusercontent.com/hlangdev/doom-h/main/scripts/install.sh | sh
```

Homebrew (macOS and Linux):

```sh
brew install --HEAD hlangdev/hlang/doom-h
```

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/hlangdev/doom-h/main/scripts/install.ps1 | iex
```

## Build & Run

Building from source requires the [H compiler](https://github.com/hlangdev/h-lang) (`hlc`) and a sibling checkout of [hllibs](https://github.com/hlangdev/hllibs) (`hlwin`, `hl_audio`, `hl_gamepad`, `hl_cli`).

```sh
make build
make test
doom-h                  # auto-detects Freedoom WADs and window resolution
doom-h --demo           # built-in clean-room demo map
doom-h --procedural     # endless procedural floors with bosses
```

## Controls

- **Move / Turn:** `WASD` or Arrow keys, mouse look (automatic pointer lock during gameplay)
- **Fire / Use / Run:** Left click or `Ctrl` to fire, `Space` or `E` to use, `Shift` to run
- **Weapons / HUD / Map:** `1`-`7` weapons, `-`/`=` HUD style, `Tab` automap (scroll to zoom)
- **Menus & Saves:** `Esc` menu, `F7` quicksave, `F9` quickload, gamepad support via `hl_gamepad`

## Release History

See [CHANGELOG.md](CHANGELOG.md) for notable changes.

## Licensing & Trademark Notice

Licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). `doom-h` is maintained as a standalone repository independent of the OSI-licensed H compiler and `hllibs` packages.

DOOM is a registered trademark of id Software LLC and ZeniMax Media Inc. `doom-h` is an independent clean-room engine written from scratch in H with no affiliation with or endorsement by id Software LLC or ZeniMax Media Inc. No commercial WAD files or third-party game assets are included in this repository.
