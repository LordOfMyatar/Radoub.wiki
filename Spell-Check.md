# Spell Check

*Not that kind of spell – we're checking your spelling, not your Fireballs!*

Radoub tools include built-in spell checking for text fields.

---

## Overview

Spell check helps catch typos and spelling errors as you write. Misspelled words are underlined with a squiggly line, and right-clicking provides spelling suggestions.

### Supported Tools

| Tool | Checked Fields |
|------|----------------|
| **Parley** | Dialog Text, Comments |
| **Manifest** | Category Name, Category Comment, Entry Text |

**Not checked:** Script names, tags, speakers, and other code identifiers.

---

## Using Spell Check

### Identifying Errors

Misspelled words appear with a red squiggly underline:

| Visual | Meaning |
|--------|---------|
| Red underline | Word not in dictionary |
| No underline | Word recognized |

### Correcting Errors

Right-click a misspelled word for options:

| Action | Description |
|--------|-------------|
| Suggestion 1-5 | Click to replace with suggested word |
| Ignore | Skip this word for this session only |
| Add to Dictionary | Add word permanently |

---

## Dictionary Support

Spell check uses multiple dictionary layers:

| Dictionary | Contents |
|------------|----------|
| Hunspell (en_US) | Standard English dictionary |
| NWN/D&D Terms | ~450 fantasy terms (spells, creatures, deities, etc.) |
| Custom Dictionary | Your personal word list |

### NWN Dictionary

The bundled NWN dictionary includes:
- Spell names (Fireball, Stoneskin, etc.)
- Creature types (Balor, Beholder, etc.)
- Class and race names
- Deity names (Lathander, Mystra, etc.)
- Location names (Neverwinter, Waterdeep, etc.)
- Common D&D terminology

### Custom Dictionary

Words you add are saved to:
```
~/Radoub/Dictionaries/custom.dic
```

**This location is shared across all Radoub tools** - words added in Parley will be recognized in Manifest, and vice versa.

---

## Settings

Each tool has a spell check toggle in its Preferences/Settings:

| Tool | Location | Setting |
|------|----------|---------|
| Parley | Settings > UI Settings | Enable spell checking |
| Manifest | Edit > Preferences | Enable spell checking |

Changes take effect immediately without restart.

---

## Current Limitations

| Limitation | Status |
|------------|--------|
| English (US) only | Language selection planned (#510) |
| No grammar check | Spell check only, not grammar |

---

## Technical Details

Spell check is powered by:
- **Radoub.Dictionary** - Shared spell-check library
- **WeCantSpell.Hunspell** - C# Hunspell implementation (MIT license)

### File Locations

| File | Location |
|------|----------|
| Custom dictionary | `~/Radoub/Dictionaries/custom.dic` |
| Hunspell dictionary | Bundled in application |
| NWN terms | Bundled in application |

---

## See Also

- [Parley Editing Dialogs](Parley-Editing-Dialogs) - Working with dialog text
- [Manifest](Manifest) - Journal editor with spell check

---

*Page freshness: 2026-02-21*

[Home](Home) | [Index](Index)
