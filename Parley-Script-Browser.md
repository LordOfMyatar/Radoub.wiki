# Script Browser

Find and assign scripts to dialog nodes.

---

## Opening

1. Select a node in the tree.
2. Open **Properties Panel → Scripts Tab**.
3. Click **Browse** next to a script field.

---

## Script sources

The browser searches three locations:

| Source | Icon | Description |
|--------|------|-------------|
| Module | (none) | `.nss` files in the dialog directory |
| HAK | `[HAK]` | Scripts from HAK or ERF archives |
| Built-in | `[BIF]` | Base-game scripts from BIF archives |

### Module scripts

- Searches the dialog file's directory by default
- Also checks `RadoubSettings.CurrentModulePath` (set by Trebuchet for cross-tool integration)
- Handles unpacked `.mod` files (checks temp directories)
- Finds `.nss` files recursively
- The browse button overrides the location

### HAK scripts

- Toggle through the **Show HAK** checkbox
- Scans the dialog directory, override path, and NWN user HAK folder
- Source shown as `HAK: filename.hak`
- Full source preview available (extracts `.nss` from the archive)
- HAK metadata is cached for fast repeated access

### Built-in scripts

- Toggle through the **Show built-in** checkbox
- Requires the game path in Settings
- Source shown as `BIF: filename`
- Full source preview available (NWN:EE ships `.nss` source files)

---

## Search location

Default: the dialog file's directory (where `.dlg` and `.nss` files co-locate).

### Location override

1. Click **browse...** to select another folder.
2. The path displays sanitized with `~` for privacy.
3. **reset** returns to the dialog directory.
4. The override is per-session only.

---

## Script list

Lists scripts found in the search location:

| Icon | Meaning |
|------|---------|
| (none) | Module script (`.nss` available) |
| `[HAK]` | HAK script (from ERF or HAK archive) |
| `[BIF]` | Built-in script (from BIF) |

Scripts sort by NWN resource priority: module first, then HAK, then built-in (alphabetical within each tier). Module scripts override HAK; HAK overrides built-in.

---

## Script preview

The right panel shows the script source:

- Syntax highlighting
- Parameter declarations visible
- Read-only view

**HAK scripts** — source extracted directly from the archive.

**Built-in scripts** — source extracted from BIF files (NWN:EE ships `.nss` source).

---

## Assigning scripts

1. Select a script in the list.
2. Click **Select** or double-click.
3. The script name fills the node's script field.

You can also type a script name directly — it does not have to appear in the browser list.

---

## Script parameters

After selecting a script, configure parameters.

### Adding parameters

1. Click `+` in the parameters section.
2. Enter the key and value.
3. Parley auto-trims whitespace.

### Parameter suggestions

Click **Suggest** to see:

- Parameters declared in the script
- Previously used parameters (cached)

### Parameter caching

Parley caches parameter information:

- Scans scripts for declarations
- Remembers used values
- Configure through [Settings](Parley-Settings#parameters)

---

## External editor

**Edit Script** opens the script in your configured editor.

- Available only for module scripts (not HAK or built-in)
- Configure the editor path in **Settings → Resource Paths → External Editor**

---

## See also

- [Properties Panel](Parley-Properties-Panel) — Scripts tab details
- [Settings](Parley-Settings) — resource paths and parameter settings

---

[Home](Home) | [Index](Index)

*Page freshness: 2026-05-24*
