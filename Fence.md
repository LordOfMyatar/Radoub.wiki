# Fence - Merchant Editor

*Stocking your shops for adventure.*

Edits Neverwinter Nights store blueprint files (`.utm`), which define merchants and their inventory.

---

## Overview

Fence edits `.utm` store files for NWN modules.

**Key features:**
- Edit UTM files from disk or module folders
- Browse stores from module, HAK, and base-game BIF archives
- Copy stores from HAK/BIF into module with optional ResRef/Tag/Name rename
- Set pricing, restrictions, and gold limits
- Manage inventory through a searchable item palette
- View resolved item properties and pricing in the detail panel
- Toggle buy restrictions via checkboxes
- Open items in Relique from the store inventory
- Find and replace across store fields (`Ctrl+F` / `Ctrl+H`)
- Edit local variables
- Apply themes (dark, light, accessibility)

---

## Getting Started

### Download

Fence is included in the Radoub package. Download from the [Releases](https://github.com/LordOfMyatar/Radoub/releases) page.

### First launch

1. Run Fence from the Radoub folder or launch through Trebuchet.
2. Open a UTM file via **File > Open** or pick one from the store browser.

The first launch takes 10–30 seconds while Fence builds the item resource cache from your NWN installation. Later launches reuse the cache.

---

## Command-line arguments

Fence accepts command-line arguments for automation and cross-tool integration.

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

## User interface

### Main window

The window uses a three-panel layout:

| Panel | Purpose |
|-------|---------|
| **Store Browser** (left, collapsible) | Lists `.utm` files from the module and HAKs |
| **Store Properties** (center) | Store settings, inventory grid, buy restrictions |
| **Item Palette** (right) | Items available to add to the store |
| **Item Details** (right, toggleable) | Properties and pricing for the selected item |

### Store Browser panel

Toggle via **View > Store Browser** (`F4`).

- Search box filters by store name
- **Show HAK** includes stores from module HAK files
- **Base Game** loads UTM resources from BIF archives on demand
- Single-click loads a file (saves current first if unsaved)
- HAK and BIF stores open read-only
- The current file is highlighted
- Panel width persists across sessions
- Right-click a HAK or BIF entry to **Copy to Module** (opens a rename dialog for ResRef, Tag, and Name before writing the new `.utm`)

### Status bar

The status bar at the top of the window shows loading progress, the current file path, and item counts.

---

## Working with stores

### Opening files

**File > Open** (`Ctrl+O`) opens the store browser, which lists UTM files from the current module directory. Use **Browse** to pick another folder.

### Creating new stores

**File > New** (`Ctrl+N`) opens the **New Store** dialog. Fence prompts to save unsaved changes first.

| Field | Description |
|-------|-------------|
| **Name** | Display name (required) |
| **Tag** | Unique script identifier, 1–32 characters (A–Z, 0–9, underscore) |
| **ResRef** | Resource reference, 1–16 lowercase alphanumeric/underscore characters |

Leave **Set Tag and ResRef from the Name** checked (the default) to derive the Tag and ResRef automatically as you type the name. Uncheck it to edit Tag and ResRef yourself. Each field selects its contents when focused, so the first keystroke replaces the placeholder.

Click **Create** to build the store; Fence then opens the Save dialog so you can save it to disk. **Cancel** leaves the current store untouched.

### Undo and redo

Fence supports document-level undo/redo. **Edit > Undo** / **Redo** (`Ctrl+Z` / `Ctrl+Y`) step through your edits one at a time, and the menu items name the action being undone (for example, "Undo edit Name" or "Undo toggle Buy Stolen Goods").

Undoable edits include:

- Text fields — Name, Tag, Mark Up / Mark Down, Identify Price, Max Buy Price, Store Gold, Black-Market markdown, the OnOpenStore / OnStoreClosed scripts, and the comment
- Checkboxes — Buy Stolen Goods, Max Buy Price, Limited Gold
- Inventory — adding and removing items, and the Infinite-stock toggle
- Inline ResRef edits in the inventory grid
- Buy restrictions — the mode and selected item types (undone as one step)
- Local variables — add and remove

History is per document and clears when you open or create a different store.

### Store properties

| Field | Description |
|-------|-------------|
| **Name** | In-game display name |
| **Tag** | Unique script identifier (max 32 characters) |
| **Mark Up** | Percent added to base price when selling (100 = base price) |
| **Mark Down** | Percent the store pays when buying (100 = full price) |
| **Identify Price** | Cost to identify items (`-1` disables the service) |
| **Max Buy Price** | Highest price the store will pay (`-1` = unlimited) |
| **Store Gold** | Gold reserves (`-1` = infinite) |

### Scripts and comment

A collapsible section holds event scripts:

| Field | Description |
|-------|-------------|
| **OnOpenStore** | Runs when the player opens the store |
| **OnStoreClosed** | Runs when the player closes the store |
| **Comment** | Developer notes (not visible in-game) |

Click **Browse** to pick a script through the Script Browser.

---

## Store inventory

The inventory grid lists items in the store:

| Column | Description |
|--------|-------------|
| **ResRef** | Resource reference (double-click to edit) |
| **Tag** | Item tag |
| **Name** | Resolved display name |
| **Panel** | Store category (Armor, Misc, Potions, Rings, Weapons) |
| **Sell $** | Price the store charges (markup applied) |
| **Buy $** | Price the store pays (markdown applied) |
| **Infinite** | Toggle unlimited stock |

### Price calculation

```
Sell Price = Base Value × (1 + MarkUp / 100)
Buy Price = Base Value × (1 - MarkDown / 100)
```

### Editing ResRefs

Double-click the ResRef column to edit. Aurora limits ResRefs to 16 characters; use `a–z`, `0–9`, and underscore. Fence warns on duplicates.

---

## Item palette

The item palette lists items you can add to the store.

### Filtering

| Control | Purpose |
|---------|---------|
| **Search box** | Filter by name, ResRef, or type |
| **Type dropdown** | Filter by base item type |
| **Standard** | Show base-game items |
| **Custom** | Show module and HAK items |

### Adding items

- Double-click a palette item to add it.
- Double-click an inventory item to remove it.

Loose `.uti` files in the module directory always appear in the palette regardless of the Standard/Custom filter.

### Refreshing the palette

**View > Refresh Item Palette** reloads from disk. Use it after adding or modifying `.uti` files while Fence is open.

### Context menus

**Store inventory** (right-click):
- Toggle infinite stock
- Edit in Relique
- Copy ResRef / Copy Name
- Remove from store
- Select All / Select None

**Item palette** (right-click):
- Add to Store
- Edit in Relique
- Copy ResRef / Copy Name

### Item Details panel

Toggle via **View > Item Details** (`F5`). The panel shows properties of the selected item:

| Field | Description |
|-------|-------------|
| **Name** | Display name |
| **Type** | Base item type |
| **ResRef** | Resource reference (with copy button) |
| **Tag** | Item tag (with copy button) |
| **Value** | Base gold value |
| **Sell Price** | Markup applied |
| **Buy Price** | Markdown applied |
| **Infinite** | Toggle unlimited stock |
| **Store Panel** | Category (Armor, Misc, Potions, Rings, Weapons) |
| **Properties** | Enchantments and abilities resolved from the UTI |

Palette items show cached properties. Inventory items resolve through the item resolution service, with a fallback when source files are missing. Panel width persists across sessions.

---

## Buy restrictions

Control which items the store buys from players.

### Buy stolen goods

When enabled, the store accepts stolen items and applies the Black Market markdown.

### Will Only Buy / Will Not Buy

Expand the Buy Restrictions panel for checkboxes covering every base item type:

- **Will Only Buy** restricts purchases to the checked types.
- **Will Not Buy** refuses the checked types.

Use one list or the other — not both.

---

## Local variables

Stores can hold local variables for scripts.

Expand the **Local Variables** panel to view, add (int, float, or string), edit, or delete variables.

---

## Settings

Access via **Edit > Settings** or the gear icon.

### Display

Trebuchet manages theme and font settings centrally (Settings > Display > Apply to All Tools). Changes take effect on the next tool launch.

### Game paths

| Setting | Description |
|---------|-------------|
| **NWN Install Path** | NWN:EE installation path (used for TLK resolution) |

### Cache

| Setting | Description |
|---------|-------------|
| **Cache Status** | KEY index cache state |
| **Clear and Reload** | Rebuilds the item cache (use when items render incorrectly) |

---

## Find and replace

**Find** (`Ctrl+F`) searches store fields — name, tag, scripts, comments, variables, and inventory ResRefs. Matching sections expand and the editor scrolls to the hit. Navigate with `F3` (next) and `Shift+F3` (previous).

**Find and Replace** (`Ctrl+H`) replaces text in store fields. Press `Escape` to close.

---

## Keyboard shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+N` | New store |
| `Ctrl+O` | Open file |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Ctrl+F` | Find |
| `Ctrl+H` | Find and Replace |
| `F3` | Find next |
| `Shift+F3` | Find previous |
| `Delete` | Delete selected |
| `F4` | Toggle Store Browser panel |
| `F5` | Toggle Item Details panel |
| `F1` | About dialog |

---

## File locations

| File | Location |
|------|----------|
| Settings | `~/Radoub/Fence/FenceSettings.json` |
| Themes | `~/Radoub/Fence/Themes/` |
| Logs | `~/Radoub/Fence/Logs/` |
| Item Cache | `~/Radoub/Cache/key_index_cache.bin` |
| Shared settings | `~/Radoub/RadoubSettings.json` |

---

## Troubleshooting

### Store does not appear in-game

1. Confirm the UTM file lives in the module folder.
2. Match the store tag to script references.
3. Save without errors.

### Items show StrRef numbers instead of names

When names render as `StrRef: 12345`:

1. Point the game path in Settings at your NWN:EE installation.
2. Confirm `dialog.tlk` exists in the game's `data/` folder.
3. Run **Settings > Cache > Clear and Reload**.

### UI display issues

Launch with `--safemode` to reset to the light theme and system fonts.

### Export logs for support

**Help > Export Logs for Support** zips the session logs.

---

[Home](Home) | [Index](Index)

*Page freshness: 2026-06-21*
