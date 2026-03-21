# Fence - Merchant Editor

*Stocking your shops for adventure.*

A merchant/store editor for Neverwinter Nights `.utm` files.

---

## Overview

Fence edits store blueprint files (`.utm`), which define merchants and their inventory in the game.

**Key Features:**
- Open and edit UTM files directly or from module folders
- Configure store properties (pricing, restrictions, gold limits)
- Manage store inventory with searchable item palette
- Buy restriction configuration via checkboxes
- Edit items in Relique directly from store inventory
- Local variables editing
- Theme support (dark/light modes, accessibility themes)

---

## Getting Started

### Download

Fence is included in the Radoub package. Download from the [Releases](https://github.com/LordOfMyatar/Radoub/releases) page.

### First Launch

1. Run Fence from the Radoub folder, or launch via Trebuchet
2. Open a UTM file via **File > Open** or use the custom store browser

**Note:** First launch may be slow (10-30 seconds) while Fence builds the item resource cache from your NWN installation. Subsequent launches use the cached data.

---

## Command-Line Arguments

Fence supports command-line arguments for automation and cross-tool integration.

### Usage

```
Fence [options] [file.utm]
```

### Options

| Argument | Description |
|----------|-------------|
| `-f, --file <path>` | Path to UTM file to open |
| `--safemode` | Start in safe mode (light theme, system fonts) |
| `-h, --help` | Show help and exit |

### Examples

```bash
# Open a store file
Fence mymerchant.utm
Fence --file mymerchant.utm

# Start in safe mode (for troubleshooting display issues)
Fence --safemode
```

---

## User Interface

### Main Window

The interface has a three-panel layout:

| Panel | Purpose |
|-------|---------|
| **Store Browser** (left, collapsible) | List all .utm files from module/HAKs for quick navigation |
| **Store Properties** (center) | Store settings, inventory grid, buy restrictions |
| **Item Palette** (right) | Browse available items to add to store |
| **Item Details** (right, toggleable) | Selected item properties and pricing |

### Store Browser Panel

Toggle via **View > Store Browser** (`F4`).

Features:
- Search box to filter stores by name
- "Show HAK" checkbox to include stores from HAK files
- Single-click loads file (auto-saves current if unsaved)
- Current file highlighted in list
- Panel width persists across sessions

### Status Bar

Located at the top of the window, shows:
- Loading status and progress
- Current file path
- Item counts

---

## Working with Stores

### Opening Files

**File > Open** (`Ctrl+O`):
- Opens the custom store browser
- Shows UTM files from current module directory
- Use Browse button to navigate to other folders

### Creating New Stores

**File > New** (`Ctrl+N`):
- Creates a new empty store with default settings
- Prompts to save unsaved changes first

### Store Properties

| Field | Description |
|-------|-------------|
| **Name** | Display name shown in-game |
| **Tag** | Unique identifier (max 32 characters, used in scripts) |
| **Mark Up** | Percentage added to base price when selling (100 = base price) |
| **Mark Down** | Percentage store pays when buying (100 = full price) |
| **Identify Price** | Cost to identify items (-1 = service unavailable) |
| **Max Buy Price** | Maximum price store pays for items (-1 = unlimited) |
| **Store Gold** | Gold reserves (-1 = infinite) |

### Scripts & Comment

Collapsible section for event scripts:

| Field | Description |
|-------|-------------|
| **OnOpenStore** | Script runs when player opens store |
| **OnStoreClosed** | Script runs when player closes store |
| **Comment** | Developer notes (not shown in-game) |

Use the **Browse** button to select scripts via the Script Browser.

---

## Store Inventory

The inventory grid shows items currently in the store:

| Column | Description |
|--------|-------------|
| **ResRef** | Resource reference (double-click to edit) |
| **Tag** | Item tag |
| **Name** | Resolved display name |
| **Panel** | Store category (Armor, Misc, Potions, Rings, Weapons) |
| **Sell $** | Price store charges (based on markup) |
| **Buy $** | Price store pays (based on markdown) |
| **Infinite** | Click to toggle - shows unlimited stock |

### Price Calculation

```
Sell Price = Base Value × (1 + MarkUp / 100)
Buy Price = Base Value × (1 - MarkDown / 100)
```

### Editing ResRefs

Double-click the ResRef column to edit:
- Maximum 16 characters (Aurora Engine limit)
- Recommended characters: a-z, 0-9, underscore
- Warning shown for duplicate ResRefs

---

## Item Palette

Browse available items to add to your store.

### Filtering

| Control | Purpose |
|---------|---------|
| **Search box** | Filter by name, ResRef, or type |
| **Type dropdown** | Filter by base item type |
| **Standard** | Show base game items |
| **Custom** | Show module/HAK items |

### Adding Items

- **Double-click** an item in the palette to add it to the store
- **Double-click** an item in store inventory to remove it

Module items (loose `.uti` files in the module directory) are always visible in the palette regardless of the Standard/Custom filter.

### Refreshing the Item Palette

**View > Refresh Item Palette** reloads the palette from disk. Use this after adding or modifying `.uti` files in the module directory while Fence is open.

### Context Menus

**Store Inventory** (right-click):
- Toggle infinite stock
- Edit in Relique (opens item in the Relique item editor)
- Copy ResRef / Copy Name
- Remove from store
- Select All / Select None

**Item Palette** (right-click):
- Add to Store
- Edit in Relique (opens item in the Relique item editor)
- Copy ResRef / Copy Name

### Item Details Panel

Toggle via **View > Item Details** (`F5`).

Shows properties of the selected item:

| Field | Description |
|-------|-------------|
| **Name** | Item display name |
| **Type** | Base item type |
| **ResRef** | Resource reference (with copy button) |
| **Tag** | Item tag (with copy button) |
| **Value** | Base gold value |
| **Sell Price** | Calculated from markup |
| **Buy Price** | Calculated from markdown |
| **Infinite** | Toggle unlimited stock |
| **Store Panel** | Category assignment (Armor, Misc, Potions, Rings, Weapons) |

Panel width persists across sessions.

---

## Buy Restrictions

Control what items the store will purchase from players.

### Buy Stolen Goods

When enabled, the store accepts stolen items (flagged in-game). Uses the Black Market markdown percentage.

### Will Only Buy / Will Not Buy

Expand the Buy Restrictions panel to see checkboxes for all base item types:

- Check items in **Will Only Buy** to restrict purchases to those types only
- Check items in **Will Not Buy** to refuse those item types

Note: You can use one list or the other, not both.

---

## Local Variables

Stores can have local variables for scripting purposes.

Expand the **Local Variables** panel to:
- View existing variables (name, type, value)
- Add new variables (int, float, or string)
- Edit or delete variables

---

## Settings

Access via **Edit > Settings** or the gear icon.

### Display

| Setting | Description |
|---------|-------------|
| **Theme** | Visual theme (Dark, Light, Fluent Light, accessibility options) |
| **Font Family** | UI font |
| **Font Size** | UI font size (8-24) |

### Game Paths

| Setting | Description |
|---------|-------------|
| **NWN Install Path** | Path to NWN:EE installation (for TLK resolution) |

### Cache

| Setting | Description |
|---------|-------------|
| **Cache Status** | Shows KEY index cache status |
| **Clear and Reload** | Rebuilds item cache (use if items appear incorrectly) |

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+N` | New store |
| `Ctrl+O` | Open file |
| `Ctrl+S` | Save |
| `F4` | Toggle Store Browser panel |
| `F5` | Toggle Item Details panel |
| `F1` | About dialog |

---

## File Locations

| File | Location |
|------|----------|
| Settings | `~/Radoub/Fence/FenceSettings.json` |
| Themes | `~/Radoub/Fence/Themes/` |
| Logs | `~/Radoub/Fence/Logs/` |
| Item Cache | `~/Radoub/Cache/key_index_cache.bin` |
| Shared settings | `~/Radoub/RadoubSettings.json` |

---

## Troubleshooting

### Store Not Appearing In-Game

1. Verify UTM file is in module folder
2. Check store tag matches script references
3. Ensure file saves without errors

### Items Show StrRef Numbers Instead of Names

If item names display as "StrRef: 12345" instead of readable text:

1. Check game path in Settings points to your NWN:EE installation
2. Verify `dialog.tlk` exists in the game's `data/` folder
3. Clear and reload cache in Settings > Cache

### UI Display Issues

Start with `--safemode` to reset to light theme and system fonts.

---

[Home](Home) | [Index](Index)

*Page freshness: 2026-03-19*
