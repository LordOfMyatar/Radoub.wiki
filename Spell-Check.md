# Spell Check

*Not that kind of spell — we're checking your spelling, not your Fireballs!*

Radoub tools spell-check text fields as you type.

---

## Overview

Misspelled words underline with a red squiggle. Right-click for suggestions.

### Supported tools

| Tool | Checked fields |
|------|----------------|
| **Parley** | Dialog Text, Comments |
| **Manifest** | Category Name, Category Comment, Entry Text |

**Not checked:** script names, tags, speakers, and other code identifiers.

---

## Using spell check

### Identifying errors

| Visual | Meaning |
|--------|---------|
| Red underline | Word not in the dictionary |
| No underline | Word recognized |

### Correcting errors

Right-click a misspelled word for options:

| Action | Description |
|--------|-------------|
| Suggestion 1–5 | Replace with the suggested word |
| Ignore | Skip this word for the session |
| Add to Dictionary | Add the word permanently |

---

## Dictionary support

Spell check uses three layers:

| Dictionary | Contents |
|------------|----------|
| Hunspell (en_US) | Standard English dictionary |
| NWN/D&D terms | ~450 fantasy terms (spells, creatures, deities, etc.) |
| Custom dictionary | Your personal word list |

### NWN dictionary

The bundled NWN dictionary covers:

- Spell names (Fireball, Stoneskin, etc.)
- Creature types (Balor, Beholder, etc.)
- Class and race names
- Deity names (Lathander, Mystra, etc.)
- Location names (Neverwinter, Waterdeep, etc.)
- Common D&D terminology

### Custom dictionary

Words you add save to `~/Radoub/Dictionaries/custom.dic`. The location is shared across every Radoub tool, so words added in Parley apply in Manifest and vice versa.

---

## Settings

Each tool has a spell-check toggle:

| Tool | Location | Setting |
|------|----------|---------|
| Parley | Settings > UI Settings | Enable spell checking |
| Manifest | Edit > Preferences | Enable spell checking |

Changes take effect immediately.

---

## Current limitations

| Limitation | Status |
|------------|--------|
| English (US) only | Language selection planned |
| No grammar check | Spell check only, not grammar |

---

## File locations

| File | Location |
|------|----------|
| Custom dictionary | `~/Radoub/Dictionaries/custom.dic` |
| Hunspell dictionary | Bundled |
| NWN terms | Bundled |

---

## See also

- [Parley Editing Dialogs](Parley-Editing-Dialogs) — working with dialog text
- [Manifest](Manifest) — journal editor with spell check
- [Installing Additional Language Dictionaries](Installing-Additional-Language-Dictionaries) — add languages

---

*Page freshness: 2026-05-24*

[Home](Home) | [Index](Index)
