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
| HAK | [HAK] | Scripts from HAK/ERF archives |
| Built-in | [BIF] | Base game scripts from BIF archives |

### Module Scripts

- Searches dialog file's directory by default
- Also checks `RadoubSettings.CurrentModulePath` (set by Trebuchet for cross-tool integration)
- Handles `.mod` file unpacking (checks temp directories)
- Finds all `.nss` files recursively
- Can override location with browse button

### HAK Scripts

- Toggle with "Show HAK" checkbox
- Scans for HAK files in: dialog directory, override path, NWN user hak folder
- Source shown as "HAK: filename.hak"
- Full source preview available (extracts `.nss` from archives)
- HAK metadata is cached for fast repeated access

### Built-in Scripts

- Toggle with "Show built-in" checkbox
- Requires game path configured in Settings
- Source shown as "BIF: filename"
- Full source preview available (NWN:EE includes `.nss` source files)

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
| [HAK] | HAK script (from ERF/HAK archive) |
| [BIF] | Built-in game script (from BIF) |

Scripts are sorted by priority: module first, then HAK, then built-in (alphabetically within each). This matches NWN's resource resolution order — module scripts override HAK scripts, which override built-in scripts.

---

## Script Preview

Right panel shows script source:

- Syntax highlighting
- Parameter declarations visible
- Read-only view

**HAK scripts:** Source extracted directly from archive.

**Built-in scripts:** Source extracted from game BIF files (NWN:EE includes `.nss` source).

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

- Only available for module scripts (not HAK or built-in)
- Configure editor path in **Settings → Resource Paths → External Editor**

---

## Implementation Notes

The Script Browser uses a shared `ScriptBrowserWindow` from Radoub.UI (used by Parley, Fence, and other tools). Each tool provides a context via `IScriptBrowserContext` that controls search locations and resource availability.

## See Also

- [Properties Panel](Parley-Properties-Panel) - Scripts tab details
- [Settings](Parley-Settings) - Resource paths and parameter settings

---

[Home](Home) | [Index](Index)

*Page freshness: 2026-02-21*
