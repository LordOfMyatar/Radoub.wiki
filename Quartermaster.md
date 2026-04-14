# Quartermaster - Creature & Inventory Editor

*Outfitting your crew for adventure.*

A creature and inventory editor for Neverwinter Nights `.utc` and `.bic` files.

---

## Overview

Quartermaster edits creature blueprints (`.utc`) and player characters (`.bic`), allowing you to modify stats, abilities, skills, feats, spells, appearance, and inventory.

**Key Features:**
- Edit creature blueprints (UTC) and player characters (BIC)
- Full ability score, skill rank, and feat editing
- Spell management with class-aware spell lists
- Visual 3D appearance preview with PLT color support and model diagnostics
- Equipment slots and inventory management
- Level-Up Wizard with D&D 3.5e rule enforcement
- Convert between UTC and BIC formats
- Find and replace across creature fields (`Ctrl+F` / `Ctrl+H`)
- Token insertion for colored text in descriptions (`Ctrl+T`)
- Theme support (dark/light modes, accessibility themes)

---

## Getting Started

### Download

Quartermaster is included in the Radoub package. Download from the [Releases](https://github.com/LordOfMyatar/Radoub/releases) page.

### First Launch

1. Run Quartermaster from the Radoub folder, or launch via Trebuchet
2. Open a UTC or BIC file via **File > Open** or use the custom creature browser

**Note:** First launch may be slow while Quartermaster builds the item cache from your NWN installation. Subsequent launches use the cached data.

---

## Command-Line Arguments

### Usage

```
Quartermaster [options] [file.utc|file.bic]
```

### Options

| Argument | Description |
|----------|-------------|
| `-f, --file <path>` | Path to UTC/BIC file to open |
| `--safemode` | Start in safe mode (light theme, system fonts) |
| `-h, --help` | Show help and exit |

### Examples

```bash
# Open a creature file
Quartermaster goblin001.utc
Quartermaster --file mycharacter.bic

# Start in safe mode
Quartermaster --safemode
```

---

## User Interface

### Main Window Layout

The interface has a multi-panel layout:

| Panel | Purpose |
|-------|---------|
| **Creature Browser** (left, collapsible) | List all .utc/.bic files for quick navigation |
| **Navigation Sidebar** (left) | Panel selection tabs |
| **Content Area** (center) | Selected panel content |
| **Portrait** (top-right) | Creature portrait display |

### Creature Browser Panel

Toggle via **View > Creature Browser** (`F4`).

Features:
- Search box to filter creatures by name
- Source checkboxes: Module, LocalVault, ServerVault, HAK
- Single-click loads file (auto-saves current if unsaved)
- Current file highlighted in list
- Panel width persists across sessions

### Navigation Panels

| Panel | Purpose |
|-------|---------|
| **Character** | Name, race, gender, deity, description |
| **Classes** | Class levels, alignment, levelup package |
| **Stats** | Ability scores, HP, AC, saves, combat stats |
| **Skills** | Skill ranks with class/cross-class costs |
| **Feats** | Feat selection with prerequisites |
| **Spells** | Spell lists per class |
| **Appearance** | 3D preview, body parts, colors |
| **Inventory** | Equipment slots and backpack |
| **Scripts** | Event scripts (OnSpawn, OnDeath, etc.) |
| **Advanced** | Blueprint settings, faction, variables |
| **QuickBar** | BIC-only: Action bar slots (read-only) |

---

## Working with Creatures

### Opening Files

**File > Open** (`Ctrl+O`):
- Opens the custom creature browser
- Shows UTC and BIC files from current module directory
- Filter by file type (All, Creature Blueprints, Player Characters)
- Use Browse button to navigate to other folders

### Creating New Creatures

**File > New** (`Ctrl+N`):
- Creates a new creature with sensible defaults (Human Commoner level 1)
- Prompts to save unsaved changes first

### Converting UTC ↔ BIC

**File > Save As** allows format conversion:
- UTC → BIC: Initializes QuickBar, sets reasonable age
- BIC → UTC: Sets PaletteID for toolset visibility

---

## Editing Panels

### Character Panel

![Character panel](images/Quartermaster_Character.png)

Basic identity information:

| Field | Description |
|-------|-------------|
| **First Name** | Creature's given name |
| **Last Name** | Family name |
| **Tag** | Unique identifier for scripts |
| **Race** | Racial type |
| **Gender** | Male/Female |
| **Subrace** | Custom subrace text |
| **Deity** | Worshipped deity |
| **Description** | In-game description |

### Classes Panel

![Classes panel](images/Quartermaster_Classes.png)

Class levels and alignment:

| Field | Description |
|-------|-------------|
| **Class 1/2/3** | Class selections |
| **Level** | Class level (1-40) |
| **Alignment** | Law/Chaos, Good/Evil axes |
| **Levelup Package** | AI levelup behavior |

### Stats Panel

![Stats panel](images/Quartermaster_Stats.png)

Combat statistics (calculated from class/ability):

| Field | Description |
|-------|-------------|
| **Ability Scores** | STR, DEX, CON, INT, WIS, CHA (base values) |
| **Hit Points** | Current and maximum HP |
| **Armor Class** | Base AC and natural AC |
| **Base Attack** | BAB from class levels |
| **Attacks/Round** | Number of attacks based on BAB |
| **Saving Throws** | Fort, Reflex, Will saves |
| **Challenge Rating** | Encounter difficulty rating |

### Skills Panel

![Skills panel](images/Quartermaster_Skills.png)

Skill ranks with class awareness:

- Shows all skills with current ranks
- Class skills highlighted (cost 1 point per rank)
- Cross-class skills cost 2 points per rank
- Remaining skill points tracked

### Feats Panel

![Feats panel](images/Quartermaster_Feats.png)

Feat selection with prerequisites:

- Available feats shown with [Y]/[N] prerequisite status
- Granted feats (racial/class) marked separately
- Category filtering (Combat, Magic, etc.)
- Search by name

### Spells Panel

![Spells panel](images/Quartermaster_Spells.png)

Spell management per class:

- Class selector for multi-class casters
- Known and Memorized spell tracking
- Multiple memorizations supported (+/- buttons)
- Spontaneous casters (Sorcerer/Bard) don't memorize
- "Ignore class restrictions" for special creatures
- Clear All option per class

### Appearance Panel

![Appearance panel with 3D preview](images/Quartermaster_Appearance.png)

Visual customization with 3D preview:

- 3D model preview with rotation/zoom
- Body part selection (head, torso, limbs)
- PLT color customization (skin, hair, tattoo1/2)
- Armor-provided body parts shown when equipped
- Portrait selection
- Appearance list shows entries as **[ID] Name (resref)** — right-click to copy info, name, resref, or ID
- Model completeness indicator below 3D preview warns when meshes are missing or hidden

### Inventory Panel

![Inventory panel](images/Quartermaster_Inventory.png)

Equipment and backpack management:

| Section | Purpose |
|---------|---------|
| **Equipment Slots** | 14 standard slots (head, chest, boots, etc.) |
| **Natural Slots** | 4 creature-only slots (claws, bite, etc.) |
| **Backpack** | Item list with filtering and context menus |
| **Item Palette** | Available items to add (includes module UTI files) |

**Backpack Context Menu** (right-click):
- Equip item to appropriate slot
- Delete item from backpack
- Copy ResRef / Copy Tag / Copy Name

**Item Palette Context Menu** (right-click):
- Add to Backpack
- Equip directly (swaps existing item to backpack if slot occupied)
- Copy ResRef / Copy Name

**Equipment Slot Context Menu** (right-click):
- Unequip to Backpack
- Remove from slot
- Copy ResRef

### Advanced Panel

![Advanced panel](images/Quartermaster_Advanced.png)

Blueprint-level properties and behavior settings:

| Section | Fields |
|---------|--------|
| **Identity** | Blueprint ResRef, Tag, Comment (spell-checked with token support), Palette Category |
| **Flags** | Plot, Immortal, No Perm Death, Is PC, Disarmable, Lootable, Interruptable |
| **Behavior** | Faction, Perception Range, Movement Speed, Decay Time, Body Bag |
| **Local Variables** | Name/Type/Value table with Add/Remove |

### Scripts Panel

![Scripts panel](images/Quartermaster_Scripts.png)

All 13 creature event scripts:
- OnSpawnIn, OnHeartbeat, OnPerception, OnConversation
- OnPhysicalAttacked, OnDamaged, OnDeath, OnDisturbed
- OnEndCombatRound, OnBlocked, OnRested, OnSpellCastAt, OnUserDefined

Script names are limited to 16 characters (Aurora Engine constraint).

---

## Level-Up System

Access via **Character** menu.

### Level Up (Ctrl+L)

5-step wizard for adding a level:

1. **Class Selection** - Choose class (prestige requirements enforced)
2. **Feat Selection** - Pick available feats
3. **Skill Allocation** - Spend skill points
4. **Spell Selection** - Add spells (for caster classes)
5. **Summary** - Review all choices

### Re-Level

Strips creature to level 1 for complete rebuild. Removes all choosable feats and skills, keeping only starting class.

### Down-Level (Save Copy)

Creates a level 1 copy as a new file without modifying the original.

---

## Settings

Access via **Edit > Settings** or the gear icon.

### Display

Theme and font settings are managed centrally in Trebuchet (Settings > Display > Apply to All Tools). Changes take effect on the next tool launch.

### Game Paths

| Setting | Description |
|---------|-------------|
| **NWN Install Path** | Path to NWN:EE installation |

### Cache

| Setting | Description |
|---------|-------------|
| **Cache Status** | Shows item palette cache status |
| **Clear and Reload** | Rebuilds cache if items appear incorrectly |

---

## Find and Replace

**Find** (`Ctrl+F`): Search across creature fields (names, descriptions, tags, scripts, variables, equipment ResRefs). The editor navigates to the matching panel and highlights the result. Navigate matches with `F3` (next) and `Shift+F3` (previous).

**Find and Replace** (`Ctrl+H`): Replace text in creature fields. Press `Escape` to dismiss.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+N` | New creature |
| `Ctrl+O` | Open file |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+L` | Level Up wizard |
| `Ctrl+F` | Find |
| `Ctrl+H` | Find and Replace |
| `Ctrl+T` | Insert token (in text fields) |
| `F3` | Find next |
| `Shift+F3` | Find previous |
| `F4` | Toggle Creature Browser panel |
| `F1` | About dialog |

---

## File Locations

| File | Location |
|------|----------|
| Settings | `~/Radoub/Quartermaster/QuartermasterSettings.json` |
| Themes | `~/Radoub/Quartermaster/Themes/` |
| Logs | `~/Radoub/Quartermaster/Logs/` |
| Item Cache | `~/Radoub/Quartermaster/palette_cache.json` |
| Feat Cache | `~/Radoub/Quartermaster/feats_cache.json` |
| Shared settings | `~/Radoub/RadoubSettings.json` |

---

## Troubleshooting

### Creature Not Appearing In-Game

1. Verify UTC file is in module folder
2. Check creature tag matches script references
3. Ensure file saves without errors
4. For new creatures: verify PaletteID is set (Advanced panel)

### Items Show StrRef Numbers

If item names display as "StrRef: 12345":

1. Check game path in Settings
2. Verify `dialog.tlk` exists in game's `data/` folder
3. Clear and reload cache in Settings > Cache

### 3D Preview Not Rendering

1. Ensure game path is configured correctly
2. Check that model files exist in NWN installation
3. Some appearance types may not render (simple appearances)

### UI Display Issues

Start with `--safemode` to reset to light theme and system fonts.

### Export Logs for Support

**Help > Export Logs for Support** creates a ZIP file of session logs for troubleshooting.

---

[Home](Home) | [Index](Index)

*Page freshness: 2026-04-12*
