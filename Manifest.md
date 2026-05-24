# Manifest - Journal Editor


*Keeping your quests on course.*

Edits Neverwinter Nights `.jrl` journal files.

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

Manifest edits `module.jrl` files, which hold the quest categories and entries shown in the player's in-game journal.

**Key features:**
- Edit JRL files from disk or module folders
- Create, edit, and delete categories and entries
- Find and replace across journal text (`Ctrl+F` / `Ctrl+H`)
- Insert player-name and color tokens (`Ctrl+T`)
- Resolve TLK strings across languages
- Apply themes (dark, light, accessibility)
- Persist window state

---

## Getting Started

### Download

Manifest is included in the Radoub package. Download from the [Releases](https://github.com/LordOfMyatar/Radoub/releases) page.

### First launch

1. Run Manifest from the Radoub folder or launch through Trebuchet.
2. Open a JRL file via **File > Open** or **File > Open from Module**.

---

## Command-line arguments

Manifest accepts command-line arguments for automation and cross-tool integration.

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

### Cross-tool integration

Parley uses these arguments for **Open in Manifest** — jump from a dialog's journal reference straight to the matching quest entry.

---

## User interface

### Main window

The window has two panels:

| Panel | Purpose |
|-------|---------|
| **Tree View** (left) | Quest categories and their entries |
| **Properties Panel** (right) | Details for the selected category or entry |

### Status bar

The status bar shows category and entry counts, the current file path, and TLK status (loaded language files).

---

## Working with journals

### Opening files

**Open JRL File** (`Ctrl+O`) opens a file picker for `.jrl` files. Use it when the JRL lives outside the module folder.

**Open from Module** (`Ctrl+M`) loads `module.jrl` from a chosen module folder. Recommended for typical workflow.

### Categories

Categories group quests in the player's journal.

![Category properties](images/Manifest_CategoryProperties.png)

**Category properties** (panel order):

| Field | Description |
|-------|-------------|
| Name | Display name in the journal |
| Tag | Unique script identifier |
| Priority / XP | Sort order and experience points |
| StrRef | TLK string reference (read-only) |
| Language | View the name in other languages |
| Comment | Designer notes (not visible in-game) |

**Add Category** (`Ctrl+Shift+N`) creates a category with an auto-generated unique tag and moves focus to the name field.

### Entries

Entries are individual updates within a category.

![Entry properties](images/Manifest_EntryProperties.png)

**Entry properties** (panel order):

| Field | Description |
|-------|-------------|
| Text | Journal text shown to the player (200px height) |
| ID / End | Numeric identifier and completion flag |
| StrRef | TLK string reference (read-only) |
| Language | View text in other languages |

**Add Entry** (`Ctrl+E`) appends an entry to the selected category. IDs increment by 100, leaving room to insert entries between.

### Deleting items

Select a category or entry, then press `Delete` or pick **Edit > Delete**. Deleting a category also removes its entries.

### Saving

**Save** (`Ctrl+S`) writes to the current file path. The title bar shows `*` while unsaved changes exist; Manifest prompts to save when you close with unsaved work.

---

## TLK integration

Manifest resolves string references (StrRefs) from TLK files.

### Configuration

Set the game installation path:

1. Open **Edit > Preferences**.
2. Enter the NWN installation path.
3. Click **Save**.

Manifest reads the shared `~/Radoub/RadoubSettings.json`.

### Viewing translations

When a category name or entry text has a StrRef, Manifest shows the source (Embedded, TLK, or both). Use the language dropdown to switch translations, or click **View All...** for every available language.

![Entry text in French](images/Manifest_Entry_French.png)

---

## Tokens

NWN journal text supports tokens — placeholders the game replaces with dynamic values. Click **Token...** next to any text field to open the Select Token dialog.

### Standard tokens

![Standard token tab](images/Manifest_Token_Standard.png)

Standard tokens insert player-specific text:

| Token | In-game result |
|-------|----------------|
| `<FirstName>` | Player's first name |
| `<LastName>` | Player's last name |
| `<FullName>` | First + last name |
| `<PlayerName>` | Account name |
| `<Boy/Girl>` | Gender-specific noun |
| `<Brother/Sister>` | Gender-specific noun |
| `<He/She>` | Gender-specific pronoun |

### Highlight tokens

![Highlight token tab](images/Manifest_Token_Highlight.png)

Highlight tokens add visual formatting:

| Type | Purpose | Example |
|------|---------|---------|
| **Action** | Character actions (green italic) | `<StartAction>[Chef waves]</Start>` |
| **Highlight** | Emphasizes key text | Draws the eye to important info |
| **Skill Check** | Skill-gated text | Shows text based on the skill result |

### Custom color tokens

![Custom color token tab](images/Manifest_Token_CustomColors.png)

Custom color tokens wrap text in color tags. Define colors in `~/Radoub/token-colors.json` and pair them with `SetCustomToken()` calls in module scripts.

Example: `<CUSTOM1003>Your text here<CUSTOM1000>` renders colored text.

### Token preview

The **Token Preview** expander below the text field renders tokens with visual styling so you can verify formatting before testing in-game.

![Token Preview showing custom color](images/Manifest_TokenPreview_CustomColor.png)

![Token Preview showing FirstName token](images/Manifest_TokenPreview_FirstName.png)

---

## Spell check

![Spell check context menu](images/Manifest_SpellCheck.png)

Manifest spell-checks journal text fields:

- Category Name
- Category Comment
- Entry Text

Toggle through **Edit > Preferences**. See [Spell Check](Spell-Check) for the full feature.

---

## Themes

Manifest shares the Radoub theme system.

**Available themes:**
- Light, Dark
- Fluent Light
- VS Code Dark
- Accessibility: Deuteranopia, Protanopia, Tritanopia

Trebuchet manages theme and font settings centrally (Settings > Display > Apply to All Tools). Changes take effect on the next tool launch.

---

## Find and replace

[TOC](#table-of-contents)

**Find** (`Ctrl+F`) searches category names, tags, entry text, and comments. Hits are highlighted and the tree expands. Navigate with `F3` (next) and `Shift+F3` (previous).

**Find and Replace** (`Ctrl+H`) replaces text across journal entries. Press `Escape` to close.

---

## Keyboard shortcuts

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

## File locations

| File | Location |
|------|----------|
| Settings | `~/Radoub/Manifest/ManifestSettings.json` |
| Themes | `~/Radoub/Manifest/Themes/` |
| Logs | `~/Radoub/Manifest/Logs/` |
| Shared settings | `~/Radoub/RadoubSettings.json` |

---

## Technical notes

### JRL format

JRL files use GFF (Generic File Format) with type `JRL `.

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

### Aurora Engine constraints

- Filenames cap at 16 characters (excluding extension).
- Module journals must be named `module.jrl`.
- Each module holds exactly one journal file.

---

## Troubleshooting

### Journal does not appear in-game

1. Name the file `module.jrl`.
2. Place it in the module folder (not a subfolder).
3. Match category tags to script references.

### TLK does not load

1. Check the game path in Preferences.
2. Confirm `dialog.tlk` exists in the game's `data/` folder.
3. Inspect `~/Radoub/Manifest/Logs/`.

### Missing translations

- StrRef must be valid (not `0xFFFFFFFF`).
- Language-specific TLK files must exist.
- Some strings ship only in English.

### UI display issues

Launch with `--safemode` to reset to the light theme and system fonts.

### Export logs for support

**Help > Export Logs for Support** zips the session logs.

---

*Page freshness: 2026-05-24*

[Home](Home) | [Index](Index)
