# Quartermaster - Creature & Inventory Editor

*Outfitting your crew for adventure.*

Edits Neverwinter Nights `.utc` creature blueprints and `.bic` player characters.

---

## Overview

Quartermaster edits creatures and player characters — stats, abilities, skills, feats, spells, appearance, and inventory.

**Key features:**
- Edit UTC blueprints and BIC player characters
- Set ability scores, skill ranks, and feats
- Manage spells with class-aware lists
- Preview models in 3D with pan, rotate, zoom, and animation playback
- Apply PLT colors and run model diagnostics
- Fill equipment slots and the backpack
- Run the Level-Up Wizard with D&D 3.5e rule enforcement
- Convert between UTC and BIC formats
- Copy creatures from HAK/BIF into the module with optional rename
- Find and replace across creature fields (`Ctrl+F` / `Ctrl+H`)
- Insert color tokens in descriptions (`Ctrl+T`)
- Apply themes (dark, light, accessibility)

---

## Getting Started

### Download

Quartermaster is included in the Radoub package. Download from the [Releases](https://github.com/LordOfMyatar/Radoub/releases) page.

### First launch

1. Run Quartermaster from the Radoub folder or launch through Trebuchet.
2. Open a UTC or BIC file via **File > Open** or pick one from the creature browser.

The first launch takes a moment while Quartermaster builds the item cache from your NWN installation. Later launches reuse the cache.

---

## Command-line arguments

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

## User interface

### Main window layout

The window uses a multi-panel layout:

| Panel | Purpose |
|-------|---------|
| **Creature Browser** (left, collapsible) | Lists `.utc` and `.bic` files |
| **Navigation Sidebar** (left) | Panel tabs |
| **Content Area** (center) | Selected panel |
| **Portrait** (top-right) | Creature portrait |

### Creature Browser panel

Toggle via **View > Creature Browser** (`F4`).

- Search box filters by name
- Source checkboxes: Module, LocalVault, ServerVault, HAK, BIF (Base Game)
- Single-click loads a file (saves current first if unsaved)
- HAK and BIF creatures open read-only
- The current file is highlighted
- Panel width persists across sessions
- Right-click a HAK or BIF entry to **Copy to Module** (opens a rename dialog for ResRef, Tag, and FirstName before writing)

### Navigation panels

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

## Working with creatures

### Opening files

**File > Open** (`Ctrl+O`) opens the creature browser. It lists UTC and BIC files from the current module directory and filters by type (All, Creature Blueprints, Player Characters). Use **Browse** for another folder.

### Creating new creatures

**File > New** (`Ctrl+N`) creates a creature with sensible defaults — Human Commoner, level 1. Quartermaster prompts to save unsaved changes first.

### Converting UTC ↔ BIC

**File > Save As** converts between formats:

- UTC → BIC: initializes QuickBar and sets a reasonable age
- BIC → UTC: sets PaletteID so the creature shows up in the toolset

---

## Editing panels

### Character panel

![Character panel](images/Quartermaster_Character.png)

Identity fields:

| Field | Description |
|-------|-------------|
| **First Name** | Given name |
| **Last Name** | Family name |
| **Tag** | Unique script identifier |
| **Race** | Racial type |
| **Gender** | Male/Female |
| **Subrace** | Custom subrace text |
| **Deity** | Worshipped deity |
| **Description** | In-game description |

### Classes panel

![Classes panel](images/Quartermaster_Classes.png)

Class levels and alignment:

| Field | Description |
|-------|-------------|
| **Class 1/2/3** | Class selections |
| **Level** | Class level (1–40) |
| **Alignment** | Law/Chaos and Good/Evil axes |
| **Levelup Package** | AI levelup behavior |

### Stats panel

![Stats panel](images/Quartermaster_Stats.png)

Combat statistics derived from class and ability scores:

| Field | Description |
|-------|-------------|
| **Ability Scores** | STR, DEX, CON, INT, WIS, CHA (base values) |
| **Hit Points** | Current and maximum HP |
| **Armor Class** | Base AC and natural AC |
| **Base Attack** | BAB from class levels |
| **Attacks/Round** | Attacks based on BAB |
| **Saving Throws** | Fort, Reflex, Will |
| **Challenge Rating** | Encounter difficulty |

### Skills panel

![Skills panel](images/Quartermaster_Skills.png)

Skill ranks with class awareness:

- All skills listed with current ranks
- Class skills highlighted (1 point per rank)
- Cross-class skills cost 2 points per rank
- Remaining skill points tracked

### Feats panel

![Feats panel](images/Quartermaster_Feats.png)

Feat selection with prerequisite checks:

- `[Y]` / `[N]` shows whether prerequisites are met
- Granted feats (racial, class) marked separately
- Category filter (Combat, Magic, etc.)
- Search by name

### Spells panel

![Spells panel](images/Quartermaster_Spells.png)

Spell management per class:

- Class selector for multi-class casters
- Tracks Known and Memorized spells
- `+`/`–` buttons for multiple memorizations
- Spontaneous casters (Sorcerer, Bard) skip memorization
- **Ignore class restrictions** for special creatures
- **Clear All** per class

### Appearance panel

![Appearance panel with 3D preview](images/Quartermaster_Appearance.png)

Visual customization with a 3D preview:

- Left-drag rotates freely; right-drag pans; scroll zooms
- Animation playback for available animations; skinned bodies such as robes and snakes deform with the animation
- Body-part selection (head, torso, limbs)
- Wings and tail selection — the dropdowns list valid wing/tail attachments and render them on the creature in the preview
- PLT color customization (skin, hair, tattoo1/2)
- Armor-provided body parts shown when equipped
- Portrait selection
- Appearance list entries as `[ID] Name (resref)` — right-click to copy info, name, resref, or ID
- Model-completeness indicator below the preview warns when meshes are missing or hidden

### Inventory panel

![Inventory panel](images/Quartermaster_Inventory.png)

Equipment and backpack management:

| Section | Purpose |
|---------|---------|
| **Equipment Slots** | 14 standard slots (head, chest, boots, etc.) |
| **Natural Slots** | 4 creature-only slots (claws, bite, etc.) |
| **Backpack** | Item list with filtering and context menus |
| **Item Palette** | Items available to add, including module UTI files |

**Backpack context menu** (right-click):
- Equip to the matching slot
- Delete from the backpack
- Copy ResRef / Tag / Name

**Item Palette context menu** (right-click):
- Add to Backpack
- Equip directly (swaps the existing item to the backpack if the slot is occupied)
- Copy ResRef / Name

**Equipment Slot context menu** (right-click):
- Unequip to Backpack
- Remove from slot
- Copy ResRef

### Advanced panel

![Advanced panel](images/Quartermaster_Advanced.png)

Blueprint properties and behavior:

| Section | Fields |
|---------|--------|
| **Identity** | Blueprint ResRef, Tag, Comment (spell-checked with token support), Palette Category |
| **Flags** | Plot, Immortal, No Perm Death, Is PC, Disarmable, Lootable, Interruptable |
| **Behavior** | Faction, Perception Range, Movement Speed, Decay Time, Body Bag |
| **Local Variables** | Name/Type/Value table with Add and Remove |

### Scripts panel

![Scripts panel](images/Quartermaster_Scripts.png)

All 13 creature event scripts:

- OnSpawnIn, OnHeartbeat, OnPerception, OnConversation
- OnPhysicalAttacked, OnDamaged, OnDeath, OnDisturbed
- OnEndCombatRound, OnBlocked, OnRested, OnSpellCastAt, OnUserDefined

Aurora caps script names at 16 characters.

---

## Level-up system

Access through the **Character** menu.

### Level Up (`Ctrl+L`)

Five-step wizard:

1. **Class Selection** — pick a class (prestige requirements enforced)
2. **Feat Selection** — choose available feats
3. **Skill Allocation** — spend skill points
4. **Spell Selection** — add spells for caster classes
5. **Summary** — review all choices

### Re-Level

Strips the creature to level 1 for a full rebuild. Removes choosable feats and skills; keeps the starting class.

### Down-Level (Save Copy)

Writes a level 1 copy as a new file. The original is unchanged.

---

## Settings

Access via **Edit > Settings** or the gear icon.

### Display

Trebuchet manages theme and font settings centrally (Settings > Display > Apply to All Tools). Changes take effect on the next tool launch.

### Game paths

| Setting | Description |
|---------|-------------|
| **NWN Install Path** | NWN:EE installation path |

### Cache

| Setting | Description |
|---------|-------------|
| **Cache Status** | Item palette cache state |
| **Clear and Reload** | Rebuilds the cache when items render incorrectly |

---

## Find and replace

**Find** (`Ctrl+F`) searches creature fields — names, descriptions, tags, scripts, variables, equipment ResRefs. The editor jumps to the matching panel and highlights the hit. Navigate with `F3` (next) and `Shift+F3` (previous).

**Find and Replace** (`Ctrl+H`) replaces text in creature fields. Press `Escape` to close.

---

## Keyboard shortcuts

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

## File locations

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

### Creature does not appear in-game

1. Confirm the UTC file lives in the module folder.
2. Match the creature tag to script references.
3. Save without errors.
4. For new creatures, set PaletteID in the Advanced panel.

### Items show StrRef numbers

When names render as `StrRef: 12345`:

1. Set the game path in Settings.
2. Confirm `dialog.tlk` exists in the game's `data/` folder.
3. Run **Settings > Cache > Clear and Reload**.

### 3D preview does not render

1. Point Settings at the correct game path.
2. Confirm model files exist in the NWN installation.
3. Some simple appearance types do not render.

### UI display issues

Launch with `--safemode` to reset to the light theme and system fonts.

### Export logs for support

**Help > Export Logs for Support** zips the session logs.

---

[Home](Home) | [Index](Index)

*Page freshness: 2026-06-21*
