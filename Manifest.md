# Manifest - Journal Editor

A journal editor for Neverwinter Nights `.jrl` files.

<img src="images/manifest.png" alt="Manifest Screenshot" width="50%">

---

## Overview

Manifest edits module journal files (`module.jrl`), which contain quest categories and entries that appear in the player's journal in-game.

**Key Features:**
- Open and edit JRL files directly or from module folders
- Create, edit, and delete quest categories and entries
- TLK string resolution with multi-language support
- Theme support (dark/light modes, accessibility themes)
- Window state persistence

---

## Getting Started

### Download

Download Manifest from the [Releases](https://github.com/LordOfMyatar/Radoub/releases) page.

Choose your platform:
- **Windows**: `Manifest-win-x64.zip` (recommended)
- **macOS**: `Manifest-osx-arm64.zip` (Apple Silicon)
- **Linux**: `Manifest-linux-x64.tar.gz`

Smaller framework-dependent versions are available if you have .NET 9 installed.

### First Launch

1. Extract the archive to any folder
2. Run `Manifest.exe` (Windows) or `Manifest` (Linux/macOS)
3. Open a JRL file via **File > Open** or **File > Open from Module**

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

**Category Properties:**
| Field | Description |
|-------|-------------|
| Tag | Unique identifier (used in scripts) |
| Name | Display name in journal |
| Priority | Sort order (Highest to Lowest) |
| XP | Experience points awarded |
| Comment | Designer notes (not shown in-game) |

**Add Category** (`Ctrl+Shift+N`):
- Creates a new category with auto-generated unique tag
- Focus moves to the name field for immediate editing

### Entries

Entries are individual journal updates within a category.

**Entry Properties:**
| Field | Description |
|-------|-------------|
| ID | Numeric identifier (scripts use this) |
| Text | Journal entry text shown to player |
| End | Marks entry as quest completion |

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

---

## Themes

Manifest supports the same theme system as Parley.

**Available Themes:**
- Light, Dark
- Fluent Light
- VS Code Dark
- Accessibility: Deuteranopia, Protanopia, Tritanopia

Change theme via **Edit > Preferences**.

Theme files are stored in `~/Radoub/Manifest/Themes/`.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Open file |
| `Ctrl+M` | Open from module |
| `Ctrl+S` | Save |
| `Ctrl+Shift+N` | Add category |
| `Ctrl+E` | Add entry |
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

---

[Home](Home) | [Index](Index)
