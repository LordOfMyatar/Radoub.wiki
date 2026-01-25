# Trebuchet - Radoub Launcher

*Your siege weapon for module development.*

The central hub for the Radoub toolset - launch tools, manage modules, and configure shared settings.

---

## Overview

Trebuchet is the launcher and module management hub for all Radoub tools.

**Key Features:**
- Launch Parley, Manifest, Quartermaster, and Fence from one place
- Quick access to recently opened files for each tool
- Module browser and editor for IFO files
- Unpack and build module files
- Launch NWN:EE directly for testing
- Configure shared game paths and TLK settings

---

## Getting Started

### Download

Trebuchet is included in the Radoub package. Download from the [Releases](https://github.com/LordOfMyatar/Radoub/releases) page.

### First Launch

1. Run `Trebuchet.exe` (Windows) or `Trebuchet` (Linux/macOS) from the Radoub folder
2. Configure your NWN installation path in Settings

---

## Command-Line Arguments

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

## Tool Launcher

The main window displays cards for each Radoub tool:

| Tool | Purpose |
|------|---------|
| **Parley** | Dialog editor (.dlg files) |
| **Manifest** | Journal editor (.jrl files) |
| **Quartermaster** | Creature/inventory editor (.utc/.bic files) |
| **Fence** | Merchant/store editor (.utm files) |

### Launching Tools

Click a tool card to launch that application.

### Recent Files

Each tool card has a dropdown menu showing recently opened files:
- Click a file to launch the tool with that file open
- "Launch App Only" opens the tool without a file
- Files are validated before display (missing files are hidden)

---

## Module Management

### Opening Modules

Click **Open Module** to browse for a module:
- Shows `.mod` files from your NWN modules folder
- Search/filter modules by name
- Browse to alternate folders if needed

### Module Editor

Click **Edit...** in the header to open the Module Editor for the selected module.

The editor has tabs for different aspects:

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
| **Default BIC** | Default character file for testing in progress modules |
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

---

## Unpacking and Building Modules

### Unpacking

When viewing a packed `.mod` file, click **Unpack** to extract all resources:
- Creates a `<modulename>/` folder alongside the `.mod` file
- Extracts all files (scripts, areas, dialogs, etc.)
- Module Editor switches to editable mode

### Building

When an unpacked working directory exists, click **Build** to repack:
- Creates/updates the `.mod` file
- Automatically creates timestamped backup of existing `.mod`
- Shows progress in status bar

---

## Game Launch

Launch NWN:EE directly from Trebuchet:

| Button | Description |
|--------|-------------|
| **Launch NWN:EE** | Launches the game normally |
| **Test Module** | Launches with `+TestNewModule` (auto-selects first character) |
| **Load Module** | Launches with `+LoadNewModule` (shows character selection) |

This accelerates the edit-test-fix cycle during module development.

**Note:** If you set the Default BIC field in the Version tab, both Test Module and Load Module will use that character file instead of prompting for character selection.

---

## Settings

Access via the gear icon or **Edit > Settings**.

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

---

## File Locations

| File | Location |
|------|----------|
| Settings | `~/Radoub/Trebuchet/TrebuchetSettings.json` |
| Themes | `~/Radoub/Themes/` |
| Logs | `~/Radoub/Trebuchet/Logs/` |
| Shared settings | `~/Radoub/RadoubSettings.json` |

---

## Troubleshooting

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

*Page freshness: 2026-01-24*
