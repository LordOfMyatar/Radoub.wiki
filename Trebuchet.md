# Trebuchet - Radoub Launcher

*Your siege weapon for module development.*

Central hub for the Radoub toolset — launch tools, manage modules, edit factions, and test, all from one workspace.

---

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Command-Line Arguments](#command-line-arguments)
- [Tool Launcher (Sidebar)](#tool-launcher-sidebar)
- [Workspace Tabs](#workspace-tabs)
  - [Module Tab](#module-tab)
  - [Factions Tab](#factions-tab)
  - [Build and Test Tab](#build-and-test-tab)
  - [Marlinspike Tab](#marlinspike-tab)
- [ERF Import](#erf-import)
- [Module Management](#module-management)
  - [Script Compilation](#script-compilation)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Settings](#settings)
- [File Locations](#file-locations)
- [Troubleshooting](#troubleshooting)

---

## Overview

[TOC](#table-of-contents)

Trebuchet launches the Radoub tools and manages modules.

**Key features:**
- Launch Parley, Manifest, Quartermaster, Relique, and Fence from the sidebar
- Reopen recent files per tool
- Edit the module IFO, factions, and build/test workflow
- Run module-wide search and replace through the Marlinspike tab
- Rename ResRefs across the module — Marlinspike rewrites references and renames matching files
- Import resources from ERF, HAK, MOD, and SAV archives
- Unpack and build modules with automatic backups
- Launch NWN:EE for testing
- Configure shared game paths, TLK, theme, and logging settings

---

## Getting Started

[TOC](#table-of-contents)

### Download

Trebuchet is included in the Radoub package. Download from the [Releases](https://github.com/LordOfMyatar/Radoub/releases) page.

### First launch

The first time you run Trebuchet, the Settings window opens automatically in setup mode with a welcome banner:

> Welcome to the Radoub toolset — confirm your setup below. You can change any of these later in Settings.

![First-run setup: Game / Home tab](images/Trebuchet_Setup_GameHome.png)

Step through the tabs with **Next ▶** (or click a tab directly), confirm the values, then finish:

1. **Run Trebuchet** — `Trebuchet.exe` (Windows) or `Trebuchet` (Linux/macOS) from the Radoub folder.
2. **Game / Home** — set the Base Game Installation path and NWN Documents path. **Auto-Detect** fills each in if NWN is installed in a standard location; a green check confirms a valid path.
3. **Logging**, **Backups**, **Appearance** — adjust if you like, or accept the defaults.
4. **Review** — confirm the detected tools, optionally pick a module to open now, and optionally create a desktop shortcut.
5. Click **Save** to finish. (**Cancel** also completes setup using the current values, so you are not prompted again.)

Everything here can be changed later from the Settings button in the toolbar — nothing is locked in.

### Setup re-prompt after an update

When a newer build adds settings, Trebuchet re-opens Settings in setup mode on the next launch with a different banner:

> New settings were added — please review the values below. You can change any of these later in Settings.

This is informational. Review the values and click **Save** (or **Cancel**) to continue. Your existing theme and other choices are preserved — the re-prompt does not reset them.

---

## Command-line arguments

[TOC](#table-of-contents)

### Usage

```
Trebuchet [options]
```

### Options

| Argument | Description |
|----------|-------------|
| `--module <path>` | Open with specific module |
| `-h, --help` | Show help and exit |

---

## Tool launcher (sidebar)

[TOC](#table-of-contents)

The left sidebar lists each Radoub tool with its name, description, and maturity badge (blue = Beta, orange = Alpha). A green dot means the tool is available on your system.

| Tool | Purpose | Status |
|------|---------|--------|
| **Parley** | Dialog editor | Beta |
| **Manifest** | Journal editor | Beta |
| **Quartermaster** | Creature editor | Alpha |
| **Relique** | Item editor | Alpha |
| **Fence** | Merchant editor | Beta |

Click a tool name to launch.

### Recent modules

The **Recent Modules** section below the tool list shows previously opened modules. Click a module name to reopen it, or click **Clear** to reset the list.

---

## Workspace tabs

[TOC](#table-of-contents)

Four tabs appear in the workspace when a module is loaded. Switch tabs with the mouse or `Ctrl+1` through `Ctrl+4`.

### Module tab

The default tab. Edits the module's IFO with sub-tabs for each section.

#### Metadata sub-tab

![Module Metadata tab](images/Trebuchet_Module_Metadata.png)

| Field | Description |
|-------|-------------|
| **Module Name** | In-game display name |
| **Description** | Module description |
| **Tag** | Module tag for scripting |
| **Custom TLK** | Custom talk-table filename |

Modules using custom content packs show a Custom TLK filename (e.g., `cep3.1.2`):

![Metadata with Custom TLK](images/Trebuchet_Module_Metadata_CustomTLK.png)

#### Version sub-tab

![Module Version tab](images/Trebuchet_Module_Version.png)

| Field | Description |
|-------|-------------|
| **Min Game Version** | Minimum NWN version |
| **Expansion Pack** | Required expansion (OC, SoU, HotU, etc.) |
| **XP Scale** | Experience-point multiplier |
| **Start Movie** | Movie played on module start |

#### HAK Files sub-tab

![HAK Files tab with CEP3 haks](images/Trebuchet_Module_HAKFiles_Populated.png)

- Ordered list of HAK files
- Add, remove, and reorder entries
- HAKs load in listed order; later files override earlier ones

#### Time sub-tab

![Module Time tab](images/Trebuchet_Module_Time.png)

| Field | Description |
|-------|-------------|
| **Dawn Hour** | When dawn begins |
| **Dusk Hour** | When dusk begins |
| **Minutes per Hour** | Game-time speed |
| **Start Date/Time** | Initial calendar date and time |

#### Entry Point sub-tab

![Module Entry Point tab](images/Trebuchet_Module_EntryPoint.png)

| Field | Description |
|-------|-------------|
| **Starting Area** | Player spawn area (set valid areas in the Aurora Toolset) |
| **X/Y/Z Coordinates** | Exact spawn position |

#### Scripts sub-tab

![Module Scripts tab](images/Trebuchet_Module_Scripts.png)

All 17 classic module event scripts:

- OnAcquireItem, OnActivateItem, OnClientEnter, OnClientLeave
- OnCutsceneAbort, OnHeartbeat, OnModuleLoad, OnModuleStart
- OnPlayerChat, OnPlayerDeath, OnPlayerDying, OnPlayerEquip
- OnPlayerLevelUp, OnPlayerRespawn, OnPlayerRest, OnUnaquireItem, OnUserDefined

#### NWN:EE Scripts sub-tab (1.80+)

![NWN:EE Scripts tab](images/Trebuchet_Module_NWNEEScripts.png)

Extended Enhanced Edition event scripts:

- OnPlayerTarget, OnPlayerGuiEvent, OnPlayerTileAction, OnNuiEvent

#### Variables sub-tab

![Variables tab with data](images/Trebuchet_Module_Variables_WithData.png)

- Edit module-level local variables
- Add variables (int, float, string, location)
- Edit or delete existing variables

### Factions tab

![Factions tab with reputation matrix](images/Trebuchet_Factions_Matrix.png)

Matrix editor for the module's `repute.fac` faction relationships. Loads when a module opens.

#### Layout

| Panel | Purpose |
|-------|---------|
| **Faction List** (left) | All factions with Add/Remove |
| **Properties** (bottom-left) | Name, parent faction, global effect flag |
| **Reputation Matrix** (right) | Color-coded grid of faction-to-faction reputation values |

#### Default factions

NWN modules ship five default factions (indices 0–4). They cannot be removed:

| Index | Faction |
|-------|---------|
| 0 | PC |
| 1 | Hostile |
| 2 | Commoner |
| 3 | Merchant |
| 4 | Defender |

Default faction names are read-only.

#### Reputation matrix

The matrix shows reputation values (0–100) for each faction pair:

- Click any cell to edit the value
- Cells are color-coded as a heatmap (red = hostile, green = friendly)
- Diagonal cells represent self-perception (always 0)

#### Managing factions

- **Add** — create a faction with a name and optional parent
- **Remove** — delete the selected faction (default factions stay)
- **Parent Faction** — set a parent through the Properties dropdown
- **Global Effect** — reputation changes with this faction propagate across the group

### Build and Test tab

![Build and Test tab](images/Trebuchet_BuildAndTest.png)

Controls for building modules and launching NWN:EE for testing.

#### Game launch

| Button | Description |
|--------|-------------|
| **Launch NWN:EE** | Launches the game normally |
| **Test Module** | Launches with `+TestNewModule` (auto-selects the first character) |
| **Load Module** | Launches with `+LoadNewModule` (shows character selection) |

#### Default BIC

Set a default character (`.bic`) for testing. When configured, **Test Module** and **Load Module** use this character instead of prompting or picking the alphabetically first `.bic` file.

#### Build options

| Option | Description |
|--------|-------------|
| **Compile scripts before saving** | Toggle script compilation during build |
| **Compile all scripts** | Recompile every script in the module |
| **Only compile changed scripts** | Recompile only when `.nss` is newer than `.ncs` |
| **Script Compiler** | Path to `nwn_script_comp` (blank = bundled) |
| **Code Editor** | Path to an external editor (VS Code, Notepad++, etc.) for opening script files |

#### Build status

The tab shows build progress and warnings inline:

- Progress during module packing
- Failed-script list with links to open each script in an editor

### Marlinspike tab

Module-wide search and replace across every file type. See [Marlinspike](Marlinspike) for the full feature.

Summary:

- Enter search text with options (case sensitivity, regex, whole word)
- Select which file types to search (17 types, with Select All / Deselect All)
- Results group by file type, then file, then match
- Double-click a result to open the file in the matching Radoub tool
- Replace All or Replace Selected with automatic backup and rollback
- Field-category filter (Content, Identity, Script, Metadata, Variable)
- Optional StrRef-resolved text search (TLK must be loaded)
- ResRef replace can rename matching files alongside the reference rewrite

---

## ERF import

[TOC](#table-of-contents)

**Import ERF...** in the toolbar selectively extracts resources from ERF, HAK, MOD, or SAV archives into the module's working directory.

### Import wizard

1. Browse to the archive file.
2. Resources list with ResRef, type, and size.
3. Use the search box and type filter to find specific resources.
4. Check the resources to import (Select All / Deselect All).
5. Resources already in the module show a `⚠ Exists` warning.
6. Toggle **Overwrite Existing** to allow replacement.
7. Click **Import** to extract.

The status bar reports how many resources were imported and overwritten.

---

## Module management

[TOC](#table-of-contents)

### Opening modules

**Open** in the toolbar browses for a module:

- Lists `.mod` files from the NWN modules folder
- Filters by name
- Browses alternate folders

### Unpacking

When viewing a packed `.mod`, **Unpack** extracts every resource:

- Creates a `<modulename>/` folder beside the `.mod`
- Extracts scripts, areas, dialogs, and the rest
- Switches the editor to editable mode

### Building (Save Module)

When an unpacked working directory exists, **Save Module** repacks:

- Saves IFO and faction changes before packing
- Compiles stale NWScript files (see [Script compilation](#script-compilation))
- Creates or updates the `.mod`
- Writes a timestamped backup of the existing `.mod`
- Shows progress in the status bar

### Unsaved changes

Trebuchet detects when the working directory is newer than the packed `.mod`:

- Compares working-directory timestamps against the `.mod` modification time
- Flags stale scripts (`.nss` newer than `.ncs`)
- Shows `⚠` in the toolbar when the module is stale

Launching the game on a stale module shows inline buttons to build first or test anyway.

### Script compilation

Trebuchet bundles `nwn_script_comp` from [neverwinter.nim](https://github.com/niv/neverwinter.nim) for `.nss` compilation.

During a build, Trebuchet recompiles stale scripts (`.nss` newer than `.ncs`). Scripts without an entry point (`void main` or `int StartingConditional`) are treated as include libraries and skipped.

Compilation logs land in `%TEMP%/Radoub/BuildLogs/` with timestamped filenames (e.g., `build_20260214_153000.log`). Each log lists failed scripts with compiler error output.

When the compiler is missing from the `tools/` subfolder next to `Trebuchet.exe`, compilation is silently disabled and scripts are packed as-is.

---

## Keyboard shortcuts

[TOC](#table-of-contents)

| Shortcut | Action |
|----------|--------|
| **Ctrl+1** | Switch to Module tab |
| **Ctrl+2** | Switch to Factions tab |
| **Ctrl+3** | Switch to Build & Test tab |
| **Ctrl+4** | Switch to Marlinspike tab |
| **Ctrl+S** | Save |

---

## Settings

[TOC](#table-of-contents)

Open through the Settings button in the toolbar. This window manages Radoub settings — toolset-wide values shared across all Radoub tools. Per-module values (the IFO, factions, custom TLK, etc.) are module settings and are edited in the workspace tabs, not here. Radoub settings are organized into five tabs. During first-run setup the same window opens automatically with a Next / Save / Cancel footer; outside of setup, Save / Cancel.

### Game / Home tab

![Settings: Game / Home tab](images/Trebuchet_Setup_GameHome.png)

| Setting | Description |
|---------|-------------|
| **Base Game Installation (Steam/GOG)** | Path to the NWN:EE installation (the folder containing `data\`). **Browse...** to pick it, or **Auto-Detect** to find a standard install. A green check confirms a valid path. |
| **NWN Documents (User Data)** | Path to your `Documents\Neverwinter Nights` folder. **Browse...** or **Auto-Detect**, with the same validation indicator. |

### Logging tab

![Settings: Logging tab](images/Trebuchet_Setup_Logging.png)

Logging is managed centrally for every Radoub tool (the level is marked **Shared**).

| Setting | Description |
|---------|-------------|
| **Log Level** | Minimum severity (ERROR, WARN, INFO, DEBUG, TRACE). Shared across all tools. |
| **Session Retention** | Number of log session folders to keep before auto-pruning. |

Buttons: **Open Radoub Folder**, **Cleanup Logs**, and **Export Logs for Support...** (bundles logs for a support request).

All tools read these settings at startup. Changes take effect on the next tool launch.

### Backups tab

![Settings: Backups tab](images/Trebuchet_Setup_Backups.png)

Manages backup files created by search-and-replace operations (Marlinspike).

| Setting | Description |
|---------|-------------|
| **Retention (Days)** | How many days of backups to keep. |

Button: **Delete All Backups**.

### Appearance tab

![Settings: Appearance tab](images/Trebuchet_Setup_Appearance.png)

| Setting | Description |
|---------|-------------|
| **Theme** | Visual theme. **Create Theme...** opens the theme editor. |
| **Font Size** | UI font size in points. |

### Review tab

Summary of your settings with an **Edit** button beside each to jump back to the relevant tab.

During first-run setup the Review tab also offers:

- **Open a Module** — **Choose a module...** to start working with one immediately, or skip and open one later.
- **Create a desktop shortcut for Trebuchet** — checkbox.

It also lists **Detected Tools** (read-only). Tools are detected automatically; run each tool once to register its location.

---

## File locations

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

### Module editor read-only

The editor is read-only for packed modules. Click **Unpack** to extract and enable editing.

### Game does not launch

1. Confirm the NWN installation path in Settings.
2. Check that `nwmain.exe` (Windows) exists.
3. Verify the module file is valid.

### Build fails

1. Confirm the working directory contains `module.ifo`.
2. Close any application that might hold a file open.
3. Inspect `~/Radoub/Trebuchet/Logs/`.

---

[Home](Home) | [Index](Index)

*Page freshness: 2026-06-14*
