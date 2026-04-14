# Manifest - Journal Editor


*Keeping your quests on course.*

A journal editor for Neverwinter Nights `.jrl` files.

<img src="images/manifest.png" alt="Manifest Screenshot" width="50%">

---

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Command-Line Arguments](#command-line-arguments)
- [User Interface](#user-interface)
- [Working with Journals](#working-with-journals)
- [TLK Integration](#tlk-integration)
- [Tokens](#tokens)
- [Spell Check](#spell-check)
- [Themes](#themes)
- [Find and Replace](#find-and-replace)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [File Locations](#file-locations)
- [Technical Notes](#technical-notes)
- [Troubleshooting](#troubleshooting)

---

## Overview

Manifest edits module journal files (`module.jrl`), which contain quest categories and entries that appear in the player's journal in-game.

**Key Features:**
- Open and edit JRL files directly or from module folders
- Create, edit, and delete quest categories and entries
- Find and replace across journal text (`Ctrl+F` / `Ctrl+H`)
- Token insertion for player names and color formatting (`Ctrl+T`)
- TLK string resolution with multi-language support
- Theme support (dark/light modes, accessibility themes)
- Window state persistence

---

## Getting Started

### Download

Manifest is included in the Radoub package. Download from the [Releases](https://github.com/LordOfMyatar/Radoub/releases) page.

### First Launch

1. Run Manifest from the Radoub folder, or launch via Trebuchet
2. Open a JRL file via **File > Open** or **File > Open from Module**

---

## Command-Line Arguments

Manifest supports command-line arguments for automation and cross-tool integration.

### Usage

```
Manifest [options] [file.jrl]
```

### Options

| Argument | Description |
|----------|-------------|
| `-f, --file <path>` | Path to JRL file to open |
| `-q, --quest <tag>` | Quest category tag to navigate to after opening |
| `-e, --entry <id>` | Entry ID to select (requires `--quest`) |
| `--safemode` | Start in safe mode (light theme, system fonts) |
| `-h, --help` | Show help and exit |

### Examples

```bash
# Open a journal file
Manifest module.jrl
Manifest --file module.jrl

# Open and navigate to a specific quest
Manifest module.jrl --quest my_quest

# Open, navigate to quest, and select entry 100
Manifest module.jrl -q my_quest -e 100

# Start in safe mode (for troubleshooting display issues)
Manifest --safemode
```

### Cross-Tool Integration

Parley uses these arguments for its "Open in Manifest" feature, allowing you to jump directly from a dialog's journal reference to the exact quest entry in Manifest.

---

## User Interface

### Main Window

The interface has two panels:

| Panel | Purpose |
|-------|---------|
| **Tree View** (left) | Displays quest categories and their entries |
| **Properties Panel** (right) | Shows details of selected category or entry |

### Status Bar

Shows:
- Category and entry counts
- Current file path
- TLK status (loaded language files)

---

## Working with Journals

### Opening Files

**Open JRL File** (`Ctrl+O`):
- Opens a file picker for `.jrl` files
- Use when the JRL is in a non-standard location

**Open from Module** (`Ctrl+M`):
- Select a module folder
- Automatically opens `module.jrl` from that folder
- Recommended for typical workflow

### Categories

Categories are quest groupings shown in the player's journal.

![Category properties](images/Manifest_CategoryProperties.png)

**Category Properties** (in panel order):

| Field | Description |
|-------|-------------|
| Name | Display name in journal (most important, shown first) |
| Tag | Unique identifier (used in scripts) |
| Priority / XP | Sort order and experience points (side-by-side) |
| StrRef | TLK string reference (read-only, de-emphasized) |
| Language | View name in different languages |
| Comment | Designer notes (not shown in-game) |

**Add Category** (`Ctrl+Shift+N`):
- Creates a new category with auto-generated unique tag
- Focus moves to the name field for immediate editing

### Entries

Entries are individual journal updates within a category.

![Entry properties](images/Manifest_EntryProperties.png)

**Entry Properties** (in panel order):

| Field | Description |
|-------|-------------|
| Text | Journal entry text shown to player (largest field, 200px height) |
| ID / End | Numeric identifier and completion flag (side-by-side) |
| StrRef | TLK string reference (read-only, de-emphasized) |
| Language | View text in different languages |

**Add Entry** (`Ctrl+E`):
- Adds entry to selected category
- IDs increment by 100 (allows inserting entries between)

### Deleting Items

Select a category or entry and press `Delete` or use **Edit > Delete**.

**Note:** Deleting a category removes all its entries.

### Saving

**Save** (`Ctrl+S`):
- Saves to the current file path
- Title bar shows `*` when unsaved changes exist
- Prompted to save when closing with unsaved changes

---

## TLK Integration

Manifest can resolve string references (StrRefs) from TLK files.

### Configuration

Set your game installation path:
1. **Edit > Preferences**
2. Enter your NWN installation path
3. Click **Save**

Manifest uses the shared `~/Radoub/RadoubSettings.json` settings file.

### Viewing Translations

When a category name or entry text has a StrRef:
- The source is shown (Embedded, TLK, or both)
- Use the language dropdown to view different translations
- Click **View All...** to see all available languages

![Entry text in French](images/Manifest_Entry_French.png)

---

## Tokens

NWN journal text supports token placeholders that are replaced with dynamic values in-game. Click the **Token...** button next to any text field to open the Select Token dialog.

### Standard Tokens

![Standard token tab](images/Manifest_Token_Standard.png)

Standard tokens insert player-specific text:

| Token | In-Game Result |
|-------|----------------|
| `<FirstName>` | Player's first name |
| `<LastName>` | Player's last name |
| `<FullName>` | First + last name |
| `<PlayerName>` | Account name |
| `<Boy/Girl>` | Gender-specific text |
| `<Brother/Sister>` | Gender-specific text |
| `<He/She>` | Gender-specific pronoun |

### Highlight Tokens

![Highlight token tab](images/Manifest_Token_Highlight.png)

Highlight tokens add visual formatting in the journal:

| Type | Purpose | Example |
|------|---------|---------|
| **Action** | Character actions (green italic) | `<StartAction>[Chef waves]</Start>` |
| **Highlight** | Important text emphasis | Draws attention to key information |
| **Skill Check** | Skill-gated text | Shows text based on skill result |

### Custom Color Tokens

![Custom color token tab](images/Manifest_Token_CustomColors.png)

Custom color tokens wrap text in color tags. Colors are defined in `~/Radoub/token-colors.json` and require matching `SetCustomToken()` calls in module scripts.

Example: `<CUSTOM1003>Your text here<CUSTOM1000>` renders as colored text.

### Token Preview

Entry text with tokens can be previewed using the **Token Preview** expander below the text field:

![Token Preview showing custom color](images/Manifest_TokenPreview_CustomColor.png)

![Token Preview showing FirstName token](images/Manifest_TokenPreview_FirstName.png)

The preview renders token placeholders with visual styling so you can verify formatting before testing in-game.

---

## Spell Check

![Spell check context menu](images/Manifest_SpellCheck.png)

Manifest includes spell checking for journal text fields.

**Checked fields:**
- Category Name
- Category Comment
- Entry Text

Enable or disable in **Edit > Preferences**.

For full spell check documentation, see [Spell Check](Spell-Check).

---

## Themes

Manifest supports the same theme system as all Radoub tools.

**Available Themes:**
- Light, Dark
- Fluent Light
- VS Code Dark
- Accessibility: Deuteranopia, Protanopia, Tritanopia

Theme and font settings are managed centrally in Trebuchet (Settings > Display > Apply to All Tools). Changes take effect on the next tool launch.

---

## Find and Replace

[TOC](#table-of-contents)

**Find** (`Ctrl+F`): Search across journal fields (category names, tags, entry text, comments). Matching entries are highlighted and the tree auto-expands to show results. Navigate matches with `F3` (next) and `Shift+F3` (previous).

**Find and Replace** (`Ctrl+H`): Replace text in journal entries. Press `Escape` to dismiss.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Open file |
| `Ctrl+M` | Open from module |
| `Ctrl+S` | Save |
| `Ctrl+Shift+N` | Add category |
| `Ctrl+E` | Add entry |
| `Ctrl+F` | Find |
| `Ctrl+H` | Find and Replace |
| `Ctrl+T` | Insert token (in text fields) |
| `F3` | Find next |
| `Shift+F3` | Find previous |
| `Delete` | Delete selected |
| `F1` | About dialog |

---

## File Locations

| File | Location |
|------|----------|
| Settings | `~/Radoub/Manifest/ManifestSettings.json` |
| Themes | `~/Radoub/Manifest/Themes/` |
| Logs | `~/Radoub/Manifest/Logs/` |
| Shared settings | `~/Radoub/RadoubSettings.json` |

---

## Technical Notes

### JRL Format

JRL files are GFF-based (Generic File Format) with type "JRL ".

Structure:
```
JRL File
└── Categories (List)
    └── Category (Struct)
        ├── Tag (CExoString)
        ├── Name (CExoLocString)
        ├── Priority (DWORD)
        ├── XP (DWORD)
        ├── Comment (CExoString, optional)
        └── EntryList (List)
            └── Entry (Struct)
                ├── ID (DWORD)
                ├── Text (CExoLocString)
                └── End (WORD)
```

### Aurora Engine Constraints

- Maximum filename length: 16 characters (excluding extension)
- Module journals must be named `module.jrl`
- Each module has exactly one journal file

---

## Troubleshooting

### Journal Not Appearing In-Game

1. Verify file is named `module.jrl`
2. Check file is in module folder (not a subfolder)
3. Ensure category tags match script references

### TLK Not Loading

1. Check game path in Preferences
2. Verify `dialog.tlk` exists in game's `data/` folder
3. Check logs in `~/Radoub/Manifest/Logs/`

### Missing Translations

- StrRef must be valid (not 0xFFFFFFFF)
- Language-specific TLK files must be present
- Some strings may only have English text

### UI Display Issues

Start with `--safemode` to reset to light theme and system fonts.

### Export Logs for Support

**Help > Export Logs for Support** creates a ZIP file of session logs for troubleshooting.

---

*Page freshness: 2026-04-12*

[Home](Home) | [Index](Index)
