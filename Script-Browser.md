# Script Browser

Find and assign scripts to dialog nodes.

---

## Opening

1. Select a node in the tree
2. Go to **Properties Panel → Scripts Tab**
3. Click **Browse** next to script field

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

Shows `.nss` files found in search location:

| Icon | Meaning |
|------|---------|
| (none) | Module script |
| 🎮 | Built-in game script (from BIF) |

Click a script to preview its source code.

---

## Script Preview

Right panel shows script source:

- Syntax highlighting
- Parameter declarations visible
- Read-only view

**No source available?** Base game scripts are compiled (`.ncs`). Use [nwnnsscomp](https://github.com/niv/neverwinter.nim) to decompile.

---

## Assigning Scripts

1. Select script in list
2. Click **Select** or double-click
3. Script name appears in node's script field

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

Configure editor path in **Settings → Resource Paths → External Editor**.

---

## See Also

- [Properties Panel](Properties-Panel) - Scripts tab details
- [Settings](Settings) - Resource paths and parameter settings

---

[Home](Home) | [Index](Index)
