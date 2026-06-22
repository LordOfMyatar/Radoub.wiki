# Relique - Item Editor

*Every treasure has a story.*

Edits Neverwinter Nights `.uti` item blueprint files.

---

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Command-Line Arguments](#command-line-arguments)
- [User Interface](#user-interface)
- [New Item Wizard](#new-item-wizard)
- [Working with Items](#working-with-items)
  - [Basic Properties](#basic-properties)
  - [Descriptions](#descriptions)
  - [Flags and Quantities](#flags-and-quantities)
  - [Appearance](#appearance)
  - [Item Statistics](#item-statistics)
  - [Item Properties](#item-properties)
  - [Local Variables](#local-variables)
  - [Developer Comments](#developer-comments)
- [Find and Replace](#find-and-replace)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Settings](#settings)
- [File Locations](#file-locations)
- [Troubleshooting](#troubleshooting)

---

## Overview

[TOC](#table-of-contents)

Relique edits `.uti` item blueprints — weapons, armor, potions, scrolls, and other items.

**Key features:**
- Build items from scratch with a guided wizard
- Edit enchantments, appearance, and descriptions
- Browse and assign properties from a searchable, categorized tree
- Pick icons with inventory-slot-sized previews
- Customize colors through a color picker
- Preview the item model in 3D (Appearance section)
- Browse items from the module, HAK files, and base-game BIF archives
- Copy HAK or BIF items into the module with optional rename
- Sort and search the item browser by Name or Tag
- Spell-check names and descriptions
- Insert color tokens in descriptions
- Find and replace across item fields
- Integrate with Fence, Quartermaster, and Trebuchet
- Apply themes (dark, light, accessibility)

---

## Getting Started

[TOC](#table-of-contents)

### Download

Relique is included in the Radoub package. Download from the [Releases](https://github.com/LordOfMyatar/Radoub/releases) page.

### First launch

1. Run Relique from the Radoub folder or launch through Trebuchet.
2. Open a UTI file via **File > Open**, or build a new item via **File > New**.

---

## Command-line arguments

[TOC](#table-of-contents)

### Usage

```
Relique [options] [file.uti]
```

### Options

| Argument | Description |
|----------|-------------|
| `-f, --file <path>` | Path to UTI file to open |
| `--new` | Launch the New Item Wizard on startup |
| `--mod <module>` | Set the active module context |
| `--safemode` | Start in safe mode (light theme, system fonts) |
| `-h, --help` | Show help and exit |

### Examples

```bash
# Open an item file
Relique sword.uti
Relique --file armor.uti

# Create a new item on launch
Relique --new

# Open with module context
Relique --mod MyModule --file shield.uti

# Troubleshoot display issues
Relique --safemode
```

---

## User interface

[TOC](#table-of-contents)

### Main window

The window uses a two-panel layout:

| Panel | Purpose |
|-------|---------|
| **Item Browser** (left, collapsible) | UTI files from the module, HAKs, and base-game BIF archives |
| **Editor** (right, scrollable) | Item fields grouped into sections |

### Title bar

Shows the current filename. An asterisk (`*`) marks unsaved changes.

### Item Browser panel

Toggle via **View > Item Browser** (`F4`).

- Source checkboxes: **Module**, **HAK**, **Base Game** (BIF) — full parity with Fence and Quartermaster browsers
- Search filters by name or tag; column headers sort by Name or Tag
- Click an item to load it
- HAK and BIF items open as a read-only preview (yellow `🔒 Read-Only` banner; mutator buttons disabled)
- Right-click a HAK or BIF row to **Copy to Module** — prefilled with the source ResRef, Tag, and Name
- Panel width persists across sessions

### Status bar

Shows operation status and the active module name.

---

## New Item wizard

[TOC](#table-of-contents)

**File > New** (`Ctrl+N`) opens a three-step wizard.

### Step 1: Item type

- Category filter (Weapons, Armor, Shields, Headwear, Jewelry, Potions, Containers, Miscellaneous)
- Search box with live filtering
- Icon preview grid for the selected type

### Step 2: Name and identity

| Field | Description |
|-------|-------------|
| **Item Name** | Display name (required) |
| **Tag** | Unique identifier, max 32 characters (auto-generates from name when toggled) |
| **ResRef** | Resource reference, max 16 characters (auto-generates from name when toggled) |

### Step 3: Palette category

Pick the palette category.

The new item opens in the editor when the wizard finishes (toggle in Settings).

---

## Working with items

[TOC](#table-of-contents)

The editor groups item data into sections.

Relique supports document-level undo/redo. **Edit > Undo** / **Redo** (`Ctrl+Z` / `Ctrl+Y`) step through field edits, property add/remove/edit, icon and model-part changes, and variable edits. The menu items name the action being undone (for example, "Undo edit name").

### Basic properties

| Field | Description |
|-------|-------------|
| **Name** | In-game display name (spell-checked) |
| **Tag** | Unique script identifier (max 32 characters) |
| **ResRef** | Resource reference, synced from the filename (max 16 characters, read-only) |
| **Base Item Type** | Searchable dropdown for the base type (sword, armor, potion, etc.) |
| **Cost** | Base cost in gold |
| **Additional Cost** | Extra cost added on top of the base |
| **Palette Category** | Palette classification |

The Base Item Type dropdown filters as you type. It loads from `baseitems.2da` and includes CEP-extended types when HAKs are configured.

### Descriptions

Two side-by-side fields:

| Field | Description |
|-------|-------------|
| **Unidentified Description** | Shown before identification |
| **Identified Description** | Shown after identification |

Both fields support spell check and color tokens (`Ctrl+T` or right-click).

When **Identified** is checked, the Unidentified Description dims — pre-identified items skip the unidentified state.

### Flags and quantities

| Flag | Effect |
|------|--------|
| **Plot** | Cannot be dropped or sold |
| **Cursed** | Cannot be unequipped |
| **Stolen** | Flags the item as stolen (store pricing applies) |
| **Identified** | Pre-identified; skips the lore check |
| **Droppable** | Can leave the inventory |

Some fields appear only for specific base types:

- **Stack Size** — stackable items (arrows, potions, etc.)
- **Charges** — charged items (wands, etc.); `0` = unlimited

These fields grey out with a tooltip when they do not apply. Values persist if you switch base types.

### Appearance

Collapsible section for visual customization:

| Field | Description |
|-------|-------------|
| **Item Icon** | **Browse** opens the icon picker, which renders icons at proportional inventory-slot sizes |
| **Model Parts** | Three numeric indices (Part 1, 2, 3) for the 3D model |
| **Colors** | Cloth 1/2, Leather 1/2, Metal 1/2 — numeric input, swatch preview, and **Browse** for the color picker |
| **3D Preview** | Interactive 3D render of the current model (shows "No 3D model" when no mesh is available) |

The 3D preview supports simple weapons, layered items (single MDL plus Cloth1/2 PLT colors), composite weapons (three ResRefs joined), and armor (full `ArmorParts` set on a mannequin with all six PLT colors). Armor base types reveal extra armor-part fields.

Preview controls:

- **Drag** with the left mouse button to rotate; **Shift+left-drag** (or middle-drag) to pan; **mouse wheel** to zoom toward the cursor.
- Arrow keys or **W / A / S / D** rotate; **Home** resets the view.
- Control-bar buttons: **↺ / ↻** rotate, **+ / −** zoom, **⟲** reset, and **F / B / L / R** front/back/left/right view presets.
- **Body:** for armor only — a **Male / Female** toggle previews the armor on a male or female body. The choice persists across sessions.

### Item statistics

Auto-generated summary of applied properties (for example, "Ability Bonus: Strength +2"). The section sits above Item Properties and updates as properties change.

### Item properties

The enchantment editor uses two panels.

**Available Properties** (left):

- Hierarchical tree by category
- Search box with live filtering
- Category filter dropdown
- Checkboxes for bulk add. A property that has subtypes is an expander only — tick the individual subtypes beneath it. A property with no subtypes has its own checkbox.
- Right-click to add

**Assigned Properties** (right):

- Currently applied properties
- Multi-select with `Ctrl+click`
- Shows property name, subtype, and cost value

**Controls:**

- **Add >** — adds every checked property at once, using default values.
- **Configure…** — opens the property editor to add a single property with a chosen subtype, value, and parameter.
- **Edit** — opens the property editor for the selected assigned property (double-clicking a row does the same).
- **< Remove** — deletes the selected assigned properties.
- **Clear All** — removes all properties.

**Property editor:**

**Configure…** and **Edit** open the **Configure Property** / **Edit Property** dialog. It shows the property name and searchable **Subtype**, **Value**, and **Parameter** dropdowns, each populated from the game's 2DA files based on the selection above it. A live **Preview** line shows the result as you choose. Click **OK** to apply or **Cancel** to discard — nothing changes until you click OK.

The Available Properties tree filters by the selected base item type — only valid properties show.

### Local variables

Collapsible table for item-level scripting variables:

| Column | Description |
|--------|-------------|
| **Name** | Variable name |
| **Type** | Int, Float, or String |
| **Value** | Variable value |

Use **Add** and **Remove** to manage entries.

### Developer comments

Collapsible multi-line text field for internal notes. The text persists in the `.uti` file but does not show in-game.

---

## Find and replace

[TOC](#table-of-contents)

**Find** (`Ctrl+F`) searches item fields — name, descriptions, comments, tags, metadata. Matching sections expand and the result is highlighted. Navigate with `F3` (next) and `Shift+F3` (previous).

**Find and Replace** (`Ctrl+H`) replaces text in description fields and supports regex patterns.

---

## Keyboard shortcuts

[TOC](#table-of-contents)

| Shortcut | Action |
|----------|--------|
| `Ctrl+N` | New Item (wizard) |
| `Ctrl+O` | Open file |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Ctrl+F` | Find |
| `Ctrl+H` | Find and Replace |
| `Ctrl+T` | Insert token (in text fields) |
| `F3` | Find next |
| `Shift+F3` | Find previous |
| `F4` | Toggle Item Browser panel |
| `Alt+F4` | Exit |

---

## Settings

[TOC](#table-of-contents)

Open through **View > Settings**.

### Resource paths

| Setting | Description |
|---------|-------------|
| **Base Game Path** | NWN:EE installation path (TLK resolution and base-game data). Manual entry, Browse, or Auto-Detect. |
| **User Data Directory** | `Documents/Neverwinter Nights` path (custom 2DA files from module HAKs). Manual entry, Browse, or Auto-Detect. |

Trebuchet manages the active module.

### UI settings

| Setting | Description |
|---------|-------------|
| **Theme** | Current theme (read-only; managed in Trebuchet) |
| **Font** | Current font family and size (read-only; managed in Trebuchet) |
| **Open after wizard** | When checked, newly created items open in the editor |

Click **Manage in Trebuchet** to change theme and font settings.

---

## File locations

[TOC](#table-of-contents)

| File | Location |
|------|----------|
| Settings | `~/Radoub/Relique/ReliqueSettings.json` |
| Shared settings | `~/Radoub/RadoubSettings.json` |
| Logs | `~/Radoub/Relique/Logs/` |

---

## Troubleshooting

[TOC](#table-of-contents)

### Items show StrRef numbers instead of names

When names render as `StrRef: 12345`:

1. Open Settings and point **Base Game Path** at the NWN:EE installation.
2. Confirm `dialog.tlk` exists in the game's `data/` folder.
3. For a custom TLK, configure the module in Trebuchet.

### Properties missing for an item type

The Available Properties tree filters by base item type. When expected properties are missing:

1. Confirm the correct base item type is selected.
2. Configure HAK files for CEP-extended properties.
3. Some properties only apply to specific item categories.

### UI display issues

Launch with `--safemode` to reset to the light theme and system fonts.

### Export logs for support

**Help > Export Logs for Support** zips the session logs.

---

[Home](Home) | [Index](Index)

*Page freshness: 2026-06-21*
