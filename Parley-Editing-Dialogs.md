# Editing dialogs

Create, navigate, and modify conversation trees.

---

## Opening files

<img src="images/Menu_File.png" alt="File Menu" width="60%">

- **File → New** (`Ctrl+N`) — create a new dialog
- **File → Open** (`Ctrl+O`) — open an existing `.dlg`
- **Recent Files** — quick-access submenu

Aurora caps filenames at 16 characters (excluding `.dlg`).

---

## Tree view navigation

The tree shows the conversation structure:

- **Click** — select a node and view its properties
- **Double-click** — expand or collapse children
- **Right-click** — open the context menu

### Index numbers

Toggle **Index #** in the tree toolbar to show entry and reply numbers (e.g., `[E5]`, `[R12]`) in the tree and flowchart views. The setting persists across sessions and helps when referencing nodes in scripts or notes.

### Node types

| Type | Description | Icon color |
|------|-------------|------------|
| Entry | NPC dialog line | Orange (Owner) or custom |
| Reply | Player response | Blue |
| Link | Reference to an existing node | Dashed |

---

## Adding nodes

<img src="images/Menu_Edit.png" alt="Edit Menu" width="60%">

| Action | Shortcut | Description |
|--------|----------|-------------|
| Smart Add Child | `Ctrl+D` | Adds Entry or Reply based on the parent |
| Smart Add Sibling | `Ctrl+Shift+D` | Adds a node at the same level |
| Add Entry | Context menu | Adds an NPC line |
| Add Reply | Context menu | Adds a player response |

---

## Reordering nodes

| Action | Shortcut |
|--------|----------|
| Move Up | `Ctrl+Shift+Up` |
| Move Down | `Ctrl+Shift+Down` |

---

## Undo and redo

| Action | Shortcut |
|--------|----------|
| Undo | `Ctrl+Z` |
| Redo | `Ctrl+Y` |

The undo stack preserves tree selection and expansion state.

---

## Cut, copy, paste

| Action | Shortcut |
|--------|----------|
| Cut | `Ctrl+X` |
| Copy | `Ctrl+C` |
| Paste | `Ctrl+V` |

**Paste options** (context menu):

- **Paste as Duplicate** — copies the node
- **Paste as Link** — references the original node

---

## Saving

- **File → Save** (`Ctrl+S`)
- **File → Save As** (`Ctrl+Shift+S`)
- Configure auto-save in [Settings](Parley-Settings)

---

## Conversation settings

Select the **ROOT** node for conversation-wide properties:

- Prevent Camera Zoom
- On Conversation End behavior
- On Conversation Abort behavior

---

## See also

- [Properties Panel](Parley-Properties-Panel) — edit node details
- [Spell Check](Parley-Spell-Check) — catch typos as you type
- [Keyboard Shortcuts](Parley-Keyboard-Shortcuts) — full shortcut list
- [Color-Coded NPCs](Parley-Color-Coded-NPCs) — speaker visuals

---

*Page freshness: 2026-05-24*

[Home](Home) | [Index](Index)
