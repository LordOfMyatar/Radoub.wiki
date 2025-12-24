# Spell Check

Parley includes built-in spell checking for dialog text and comments.

---

## Overview

Spell check helps catch typos and spelling errors as you write dialog. Misspelled words are underlined with a squiggly line, and right-clicking provides spelling suggestions.

**Checked fields:**
- Dialog Text (main content)
- Comments (author notes)

**Not checked:**
- Script names, tags, speakers (intentionally excluded as these contain code identifiers)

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

This location is shared across all Radoub tools, so words added in Parley will be recognized in future Radoub applications.

---

## Settings

Enable or disable spell check in **Settings > UI Settings**:

| Setting | Default | Description |
|---------|---------|-------------|
| Enable spell checking | On | Toggle spell check on/off |

Changes take effect immediately without restart.

---

## Current Limitations

| Limitation | Status |
|------------|--------|
| English (US) only | Language selection planned for future release |
| No grammar check | Spell check only, not grammar |

---

## See Also

- [Editing Dialogs](Parley-Editing-Dialogs) - Working with dialog text
- [Settings](Parley-Settings) - Configuration options
- [Properties Panel](Parley-Properties-Panel) - Text and comment fields

---

[Home](Home) | [Index](Index)