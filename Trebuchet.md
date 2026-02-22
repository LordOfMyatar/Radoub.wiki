# Trebuchet - Radoub Launcher

*Your siege weapon for module development.*

The central hub for the Radoub toolset - launch tools, manage modules, edit factions, and test your work, all from one workspace.

---

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Command-Line Arguments](#command-line-arguments)
- [Window Layout](#window-layout)
- [Tool Launcher (Sidebar)](#tool-launcher-sidebar)
- [Workspace Tabs](#workspace-tabs)
  - [Module Tab](#module-tab)
  - [Factions Tab](#factions-tab)
  - [Build and Test Tab](#build-and-test-tab)
- [Module Management](#module-management)
  - [Script Compilation](#script-compilation)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Settings](#settings)
- [File Locations](#file-locations)
- [Troubleshooting](#troubleshooting)

---

## Overview

[TOC](#table-of-contents)

Trebuchet is the launcher and module management hub for all Radoub tools.

Key capabilities:
- Launch Parley, Manifest, Quartermaster, and Fence from the sidebar
- Quick access to recently opened files for each tool
- Integrated module editor (IFO), faction editor, and build/test workflow
- Unpack and build module files with automatic backups
- Launch NWN:EE directly for testing
- Configure shared game paths, TLK, theme, and logging settings

---

## Getting Started

[TOC](#table-of-contents)

### Download

Trebuchet is included in the Radoub package. Download from the [Releases](https://github.com/LordOfMyatar/Radoub/releases) page.

### First Launch

1. Run `Trebuchet.exe` (Windows) or `Trebuchet` (Linux/macOS) from the Radoub folder
2. Configure your NWN installation path in Settings

---

## Command-Line Arguments

[TOC](#table-of-contents)

### Usage

```
Trebuchet [options]
```

### Options

| Argument | Description |
|----------|-------------|
| `--module <path>` | Open with specific module |
| `--safemode` | Start in safe mode (light theme, system fonts) |
| `-h, --help` | Show help and exit |

---

## Window Layout

[TOC](#table-of-contents)

Trebuchet uses a sidebar + workspace layout:

```
┌──────────────────────────────────────────────────────────┐
│ Title Bar: "Trebuchet - ModuleName [Tab]"                │
├──────────────────────────────────────────────────────────┤
│ Toolbar: Module name | Open | Save Module | Test Module  │
│          [Build Warning ⚠] | Settings | About            │
├──────────┬───────────────────────────────────────────────┤
│ SIDEBAR  │ Workspace Tabs                                │
│          │ ┌────────┬──────────┬──────────────┐          │
│ Tools    │ │ Module │ Factions │ Build & Test │          │
│ ──────── │ ├────────┴──────────┴──────────────┤          │
│ Parley   │ │                                  │          │
│ Manifest │ │  Active tab content              │          │
│ QMaster  │ │                                  │          │
│ Fence    │ │                                  │          │
│          │ │                                  │          │
│ Recent   │ │                                  │          │
│ Modules  │ │                                  │          │
│ ──────── │ │                                  │          │
│ mod1     │ │                                  │          │
│ mod2     │ │                                  │          │
├──────────┴─┴──────────────────────────────────┴──────────┤
│ Status Bar: Game | TLK | Build Progress | Version        │
└──────────────────────────────────────────────────────────┘
```

When no module is loaded, the workspace shows a welcome screen with an "Open Module..." button.

The window title updates dynamically to show the loaded module name and current tab.

---

## Tool Launcher (Sidebar)

[TOC](#table-of-contents)

The left sidebar displays compact cards for each Radoub tool:

| Tool | Purpose | Status |
|------|---------|--------|
| **Parley** | Dialog editor (.dlg files) | Beta |
| **Manifest** | Journal editor (.jrl files) | Beta |
| **Quartermaster** | Creature/inventory editor (.utc/.bic files) | Alpha |
| **Fence** | Merchant/store editor (.utm files) | Alpha |

Each tool card displays a maturity badge (color-coded: green=Stable, blue=Beta, yellow=Alpha, gray=In Development).

### Launching Tools

Click a tool card to launch that application.

### Recent Files

Each tool card has a dropdown menu showing recently opened files:
- Click a file to launch the tool with that file open
- "Launch App Only" opens the tool without a file
- Files are validated before display (missing files are hidden)

### Recent Modules

Below the tool cards, the sidebar lists recently opened modules for quick access.

---

## Workspace Tabs

[TOC](#table-of-contents)

When a module is loaded, the workspace area displays three tabs. Switch tabs by clicking or with keyboard shortcuts (Ctrl+1, Ctrl+2, Ctrl+3).

### Module Tab

The default tab. Edits the module's IFO file with sub-tabs for each section:

#### Metadata Tab
| Field | Description |
|-------|-------------|
| **Module Name** | Display name shown in game |
| **Description** | Module description text |
| **Tag** | Module tag for scripting |
| **Custom TLK** | Custom talk table file name |

#### Version Tab
| Field | Description |
|-------|-------------|
| **Min Game Version** | Minimum NWN version required |
| **Expansion Pack** | Required expansion (OC, SoU, HotU, etc.) |
| **XP Scale** | Experience point multiplier |
| **Start Movie** | Movie to play on module start |

#### HAK Files Tab
- Ordered list of HAK files used by the module
- Add, remove, and reorder HAK entries
- HAK files load in listed order (later files override earlier)

#### Time Tab
| Field | Description |
|-------|-------------|
| **Dawn Hour** | Hour when dawn begins |
| **Dusk Hour** | Hour when dusk begins |
| **Minutes per Hour** | Game time speed |
| **Start Date/Time** | Initial calendar date and time |

#### Entry Point Tab
| Field | Description |
|-------|-------------|
| **Starting Area** | Area where players spawn (set valid areas in Aurora Toolset) |
| **X/Y/Z Coordinates** | Exact spawn position |

#### Scripts Tab
All 16 module event scripts:
- OnAcquireItem, OnActivateItem, OnClientEnter, OnClientLeave
- OnCutsceneAbort, OnHeartbeat, OnModuleLoad, OnModuleStart
- OnPlayerChat, OnPlayerDeath, OnPlayerDying, OnPlayerEquip
- OnPlayerLevelUp, OnPlayerRespawn, OnPlayerRest, OnUnaquireItem, OnUserDefined

#### NWN:EE Scripts Tab (1.80+)
Extended event scripts for Enhanced Edition:
- OnPlayerTarget, OnPlayerGuiEvent, OnPlayerTileAction, OnNuiEvent

#### Variables Tab
- View and edit module-level local variables
- Add new variables (int, float, string, location)
- Edit or delete existing variables

### Factions Tab

Visual matrix editor for managing faction relationships in the module's `repute.fac` file. Loads automatically when a module is opened.

#### Layout

| Panel | Purpose |
|-------|---------|
| **Faction List** (left) | All factions with Add/Remove buttons |
| **Properties** (bottom-left) | Name, parent faction, global effect flag |
| **Reputation Matrix** (right) | Color-coded grid showing faction-to-faction reputation values |

#### Default Factions

NWN modules include 5 default factions (indices 0-4) that cannot be removed:

| Index | Faction |
|-------|---------|
| 0 | PC |
| 1 | Hostile |
| 2 | Commoner |
| 3 | Merchant |
| 4 | Defender |

Default faction names are read-only.

#### Reputation Matrix

The matrix displays reputation values (0-100) for each faction pair:
- Click any cell to edit the reputation value
- Cells are color-coded as a heatmap (red=hostile, green=friendly)
- Diagonal cells represent self-perception (always 0)

#### Managing Factions

- **Add**: Click the Add button to create a new faction with a name and optional parent
- **Remove**: Select a faction and click Remove (default factions cannot be removed)
- **Parent Faction**: Set a parent faction via the dropdown in the properties panel
- **Global Effect**: When enabled, reputation changes with this faction affect all factions in the group

### Build and Test Tab

Controls for building modules and launching NWN:EE for testing.

#### Game Launch

| Button | Description |
|--------|-------------|
| **Launch NWN:EE** | Launches the game normally |
| **Test Module** | Launches with `+TestNewModule` (auto-selects first character) |
| **Load Module** | Launches with `+LoadNewModule` (shows character selection) |

#### Default BIC

Set a default character file (`.bic`) for testing. When configured, Test Module and Load Module use this character instead of prompting for character selection or useing the alphabetically first bic file found.

#### Build Status

The tab shows inline build warnings and status:
- Build progress during module packing
- Failed scripts list with links to open the script in an editor

---

## Module Management

[TOC](#table-of-contents)

### Opening Modules

Click **Open** in the toolbar to browse for a module:
- Shows `.mod` files from your NWN modules folder
- Search/filter modules by name
- Browse to alternate folders if needed

### Unpacking

When viewing a packed `.mod` file, click **Unpack** to extract all resources:
- Creates a `<modulename>/` folder alongside the `.mod` file
- Extracts all files (scripts, areas, dialogs, etc.)
- Module Editor switches to editable mode

### Building (Save Module)

When an unpacked working directory exists, click **Save Module** in the toolbar to repack:
- Saves IFO and faction changes before packing
- Compiles stale NWScript files (see [Script Compilation](#script-compilation))
- Creates/updates the `.mod` file
- Automatically creates timestamped backup of existing `.mod`
- Shows progress in status bar

### Module Dirty Flag

Trebuchet detects when your working directory has changes newer than the packed `.mod` file:

- Compares file timestamps in working directory against `.mod` modification time
- Detects stale scripts (`.nss` source newer than compiled `.ncs`)
- Warning indicator (⚠) appears in the toolbar when the module is stale

When launching the game with a stale module, inline buttons prompt you to build first or test anyway.

### Script Compilation

Trebuchet bundles `nwn_script_comp` from [neverwinter.nim](https://github.com/niv/neverwinter.nim) for compiling NWScript (`.nss`) files.

During a build, Trebuchet detects stale scripts where the `.nss` source is newer than the compiled `.ncs` and recompiles them automatically. Scripts without an entry point (`void main` or `int StartingConditional`) are treated as include libraries and skipped.

Compilation logs are written to `%TEMP%/Radoub/BuildLogs/` with timestamped filenames (e.g., `build_20260214_153000.log`). These logs list each failed script with its compiler error output.

If the compiler is not found in the `tools/` subfolder next to `Trebuchet.exe`, compilation is silently disabled and scripts are packed as-is.

---

## Keyboard Shortcuts

[TOC](#table-of-contents)

| Shortcut | Action |
|----------|--------|
| **Ctrl+1** | Switch to Module tab |
| **Ctrl+2** | Switch to Factions tab |
| **Ctrl+3** | Switch to Build & Test tab |
| **Ctrl+S** | Save |

---

## Settings

[TOC](#table-of-contents)

Access via the Settings button in the toolbar.

### Game Paths

| Setting | Description |
|---------|-------------|
| **NWN Install Path** | Path to NWN:EE installation |
| **Modules Path** | Default modules folder |

### TLK Configuration

| Setting | Description |
|---------|-------------|
| **Language** | TLK language (English, German, French, etc.) |
| **Gender** | TLK gender variant (for languages with masculine/feminine forms) |
| **Override Sub-Tools** | When checked, Trebuchet settings apply to Parley, Manifest, etc. When unchecked, each tool uses its own TLK settings. |

### Display

| Setting | Description |
|---------|-------------|
| **Theme** | Visual theme selection |
| **Font Family** | UI font |
| **Font Size** | UI font size |
| **Apply to All Tools** | When checked, theme/font settings apply to all Radoub tools |

### Logging

Trebuchet manages logging settings for all Radoub tools:

| Setting | Description |
|---------|-------------|
| **Log Level** | Minimum severity to log (ERROR, WARN, INFO, DEBUG, TRACE) |
| **Retain Sessions** | Number of log session folders to keep before auto-pruning |

All tools read these settings at startup. Changes take effect on next tool launch.

---

## File Locations

[TOC](#table-of-contents)

| File | Location |
|------|----------|
| Settings | `~/Radoub/Trebuchet/TrebuchetSettings.json` |
| Themes | `~/Radoub/Themes/` |
| Logs | `~/Radoub/Trebuchet/Logs/` |
| Compiler logs | `%TEMP%/Radoub/BuildLogs/` |
| Shared settings | `~/Radoub/RadoubSettings.json` |

---

## Troubleshooting

[TOC](#table-of-contents)

### Module Editor Read-Only

The editor is read-only for packed modules. Click **Unpack** to extract and enable editing.

### Game Won't Launch

1. Verify NWN installation path in Settings
2. Check that `nwmain.exe` (Windows) exists
3. Ensure module file is valid

### Build Fails

1. Check that working directory contains `module.ifo`
2. Verify no files are locked by other applications
3. Check logs in `~/Radoub/Trebuchet/Logs/`

---

[Home](Home) | [Index](Index)

*Page freshness: 2026-02-14*
