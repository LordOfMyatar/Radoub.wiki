# Relique - Item Editor

*Every treasure has a story.*

An item blueprint editor for Neverwinter Nights `.uti` files.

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

Relique edits item blueprints (`.uti`), allowing you to create and modify weapons, armor, potions, scrolls, and other items for your NWN modules.

Key capabilities:
- Create items from scratch with a guided wizard
- Edit all item properties including enchantments, appearance, and descriptions
- Browse and assign item properties from a searchable, categorized tree
- Visual icon picker with inventory-slot-sized previews
- Color picker for appearance customization
- Spell check for item names and descriptions
- Token support for colored text in descriptions
- Find and replace across item fields
- Cross-tool integration with Fence, Quartermaster, and Trebuchet
- Theme support (dark/light modes, accessibility themes)

---

## Getting Started

[TOC](#table-of-contents)

### Download

Relique is included in the Radoub package. Download from the [Releases](https://github.com/LordOfMyatar/Radoub/releases) page.

### First Launch

1. Run Relique from the Radoub folder, or launch via Trebuchet
2. Open a UTI file via **File > Open**, or create a new item with **File > New**

---

## Command-Line Arguments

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

## User Interface

[TOC](#table-of-contents)

### Main Window

The interface has a two-panel layout:

| Panel | Purpose |
|-------|---------|
| **Item Browser** (left, collapsible) | Browse UTI files from the module and HAK files |
| **Editor** (right, scrollable) | All item fields organized in sections |

### Title Bar

Shows the current filename. An asterisk (*) indicates unsaved changes.

### Item Browser Panel

Toggle via **View > Item Browser** (`F4`).

Features:
- Browse items from the active module and HAK files
- Click an item to open it
- Panel width persists across sessions

### Status Bar

Shows current operation status and the active module name.

---

## New Item Wizard

[TOC](#table-of-contents)

Create items from scratch with **File > New** (`Ctrl+N`). The wizard walks through three steps:

### Step 1: Item Type

- Filter by category (Weapons, Armor, Shields, Headwear, Jewelry, Potions, Containers, Miscellaneous)
- Search box with live filtering
- Icon preview grid for the selected type

### Step 2: Name and Identity

| Field | Description |
|-------|-------------|
| **Item Name** | Display name (required) |
| **Tag** | Unique identifier, max 32 characters. Auto-generates from name if toggled. |
| **ResRef** | Resource reference, max 16 characters. Auto-generates from name if toggled. |

### Step 3: Palette Category

Select the palette category for item classification.

After completing the wizard, the new item opens in the editor (configurable in Settings).

---

## Working with Items

[TOC](#table-of-contents)

The editor organizes item data into sections. Each section is described below.

### Basic Properties

| Field | Description |
|-------|-------------|
| **Name** | Display name shown in-game (spell-checked) |
| **Tag** | Unique identifier for scripting (max 32 characters) |
| **ResRef** | Resource reference, synced from filename (max 16 characters, read-only) |
| **Base Item Type** | Searchable dropdown selecting the item's base type (sword, armor, potion, etc.) |
| **Cost** | Base item cost in gold |
| **Additional Cost** | Extra cost added on top of base cost |
| **Palette Category** | Item palette classification |

The Base Item Type dropdown is searchable — type to filter the list. It loads base types from the game's `baseitems.2da`, including CEP-extended types when HAK files are configured.

### Descriptions

Two description fields displayed side-by-side:

| Field | Description |
|-------|-------------|
| **Unidentified Description** | Shown before the item is identified |
| **Identified Description** | Shown after the item is identified |

Both fields support spell check and color token insertion (`Ctrl+T` or right-click context menu).

When the **Identified** flag is checked, the Unidentified Description dims with a hint, since pre-identified items skip the unidentified state.

### Flags and Quantities

| Flag | Effect |
|------|--------|
| **Plot** | Cannot be dropped or sold |
| **Cursed** | Cannot be unequipped |
| **Stolen** | Marked as stolen (affects store pricing) |
| **Identified** | Pre-identified, bypasses lore check |
| **Droppable** | Can be dropped from inventory |

Conditional fields appear based on the base item type:
- **Stack Size** — for stackable items (arrows, potions, etc.)
- **Charges** — for charged items (wands, etc.). 0 = unlimited.

These fields grey out with a tooltip when not applicable to the selected base item type. Values are preserved if you switch types.

### Appearance

Collapsible section for visual customization:

| Field | Description |
|-------|-------------|
| **Item Icon** | Click **Browse** to open the icon picker dialog, which shows icons at proportional inventory slot sizes |
| **Model Parts** | Three numeric indices (Part 1, 2, 3) controlling the 3D model |
| **Colors** | Cloth 1/2, Leather 1/2, Metal 1/2 — each with a numeric input, color swatch preview, and Browse button for the color picker |

Armor base types show additional armor part fields.

### Item Statistics

Auto-generated summary of applied item properties, displayed as a readable description (e.g., "Ability Bonus: Strength +2"). This section updates automatically when properties change. Located above the Item Properties section for quick reference.

### Item Properties

The main enchantment editor, split into two panels:

**Available Properties (left):**
- Hierarchical tree organized by category
- Search box with live filtering
- Category filter dropdown
- Right-click context menu to add properties
- Checkboxes for multi-select bulk add

**Assigned Properties (right):**
- List of currently applied properties
- Multi-select with Ctrl+click
- Shows property name, subtype, and cost value

**Controls:**
- **Add** — add the selected available property
- **Add Checked** — add all checked properties at once
- **Edit** — modify an existing property's configuration
- **Remove** — delete selected assigned properties
- **Clear All** — remove all properties

**Property Configuration:**

When adding or editing a property, cascading dropdowns appear:

```
Property → Subtype → Cost Value → Parameter
```

Each dropdown auto-populates based on the selection above, driven by the game's 2DA data files. Click **Apply Changes** to confirm edits.

Available properties are filtered by the selected base item type — only valid properties for the item type are shown.

### Local Variables

Collapsible section for editing item-level scripting variables:

| Column | Description |
|--------|-------------|
| **Name** | Variable name |
| **Type** | Int, Float, or String |
| **Value** | Variable value |

Use the **Add** and **Remove** buttons to manage variables.

### Developer Comments

Collapsible multi-line text field for internal notes. Not visible in-game. Persisted in the `.uti` file.

---

## Find and Replace

[TOC](#table-of-contents)

**Find** (`Ctrl+F`): Search across item fields (name, descriptions, comments, tags, metadata). Matching sections auto-expand with highlighted results. Navigate matches with `F3` (next) and `Shift+F3` (previous).

**Find and Replace** (`Ctrl+H`): Full text replacement in description fields. Supports regex patterns.

---

## Keyboard Shortcuts

[TOC](#table-of-contents)

| Shortcut | Action |
|----------|--------|
| `Ctrl+N` | New Item (wizard) |
| `Ctrl+O` | Open file |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save As |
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

Access via **View > Settings**.

### Resource Paths

| Setting | Description |
|---------|-------------|
| **Base Game Path** | Path to NWN:EE installation (for TLK resolution and base game data). Supports manual entry, Browse, or Auto-Detect. |
| **User Data Directory** | Path to Documents/Neverwinter Nights (for custom 2DA files from module HAKs). Supports manual entry, Browse, or Auto-Detect. |

The active module is shown but managed via Trebuchet.

### UI Settings

| Setting | Description |
|---------|-------------|
| **Theme** | Read-only display of current theme (managed in Trebuchet) |
| **Font** | Read-only display of current font family and size (managed in Trebuchet) |
| **Open after wizard** | When checked, newly created items open in the editor automatically |

Click **Manage in Trebuchet** to change theme and font settings.

---

## File Locations

[TOC](#table-of-contents)

| File | Location |
|------|----------|
| Settings | `~/Radoub/Relique/ReliqueSettings.json` |
| Shared settings | `~/Radoub/RadoubSettings.json` |
| Logs | `~/Radoub/Relique/Logs/` |

---

## Troubleshooting

[TOC](#table-of-contents)

### Items Show StrRef Numbers Instead of Names

If item names display as "StrRef: 12345" instead of readable text:

1. Open Settings and verify Base Game Path points to your NWN:EE installation
2. Check that `dialog.tlk` exists in the game's `data/` folder
3. If using a custom TLK, ensure the module is configured in Trebuchet

### Properties Not Showing for Item Type

Available properties are filtered by base item type. If expected properties are missing:

1. Verify the correct base item type is selected
2. Check if HAK files are configured (for CEP-extended properties)
3. Some properties are only valid for specific item categories

### UI Display Issues

Start with `--safemode` to reset to light theme and system fonts.

### Export Logs for Support

**Help > Export Logs for Support** creates a ZIP file of session logs for troubleshooting.

---

[Home](Home) | [Index](Index)

*Page freshness: 2026-04-12*
