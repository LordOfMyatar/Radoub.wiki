# Script Browser

Find and assign scripts to dialog nodes.

---

## Opening

1. Select a node in the tree
2. Go to **Properties Panel → Scripts Tab**
3. Click **Browse** next to script field

---

## Script Sources

The browser searches these locations:

| Source | Icon | Description |
|--------|------|-------------|
| Module | (none) | `.nss` files in dialog directory |
| Built-in | 🎮 | Base game scripts from BIF archives |

**Not currently searched:** HAK/ERF files. Scripts in HAK files must be extracted or referenced by name.

### Module Scripts

- Searches dialog file's directory by default
- Finds all `.nss` files recursively
- Can override location with browse button

### Built-in Scripts

- Toggle with "Show built-in" checkbox
- Requires game path configured in Settings
- Source shown as "BIF: filename"
- No source preview (compiled `.ncs` only)

---

## Search Location

Default: Dialog file's directory (where `.dlg` and `.nss` files co-locate).

### Location Override

1. Click **browse...** to select alternate folder
2. Path shown (sanitized with `~` for privacy)
3. **reset** returns to dialog directory
4. Override is per-session only

---

## Script List

Shows scripts found in search location:

| Icon | Meaning |
|------|---------|
| (none) | Module script (`.nss` available) |
| 🎮 | Built-in game script (from BIF) |

Module scripts appear first, then built-in (alphabetically sorted).

---

## Script Preview

Right panel shows script source:

- Syntax highlighting
- Parameter declarations visible
- Read-only view

**Built-in scripts:** No source available (compiled). Shows placeholder message with link to NWN Lexicon.

**No source available?** Base game scripts are compiled (`.ncs`). Use [nwnnsscomp](https://github.com/niv/neverwinter.nim) to decompile.

---

## Assigning Scripts

1. Select script in list
2. Click **Select** or double-click
3. Script name appears in node's script field

You can also type script names directly - they don't have to be in the browser list.

---

## Script Parameters

After selecting a script, configure parameters:

### Adding Parameters

1. Click **+** button in parameters section
2. Enter key and value
3. Parameters auto-trim whitespace

### Parameter Suggestions

Click **Suggest** to see:
- Parameters declared in script
- Previously used parameters (cached)

### Parameter Caching

Parley caches parameter information:
- Scans scripts for parameter declarations
- Remembers parameters you've used
- Configure in [Settings](Settings#parameters)

---

## External Editor

Click **Edit Script** to open in your configured editor.

- Only available for module scripts (not built-in)
- Configure editor path in **Settings → Resource Paths → External Editor**

---

## See Also

- [Properties Panel](Parley-Properties-Panel) - Scripts tab details
- [Settings](Parley-Settings) - Resource paths and parameter settings

---

[Home](Home) | [Index](Index)
