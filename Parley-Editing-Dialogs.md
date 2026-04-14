# Editing Dialogs

Create, navigate, and modify conversation trees.

---

## Opening Files

<img src="images/Menu_File.png" alt="File Menu" width="60%">

- **File → New** (`Ctrl+N`): Create new dialog
- **File → Open** (`Ctrl+O`): Open existing `.dlg` file
- **Recent Files**: Quick access menu

**Filename limit**: Aurora Engine requires 16 characters max (excluding `.dlg`).

---

## Tree View Navigation

The tree shows your conversation structure:

- **Click**: Select node, view properties
- **Double-click**: Expand/collapse children
- **Right-click**: Context menu

### Index Numbers

Toggle the **Index #** checkbox in the tree toolbar to show entry/reply numbers (e.g., [E5], [R12]) in both tree and flowchart views. Useful for referencing specific nodes in scripts or documentation. This setting persists across sessions.

### Node Types

| Type | Description | Icon Color |
|------|-------------|------------|
| Entry | NPC dialog line | Orange (Owner) or custom |
| Reply | Player response | Blue |
| Link | Reference to existing node | Dashed |

---

## Adding Nodes

<img src="images/Menu_Edit.png" alt="Edit Menu" width="60%">

| Action | Shortcut | Description |
|--------|----------|-------------|
| Smart Add Child | `Ctrl+D` | Auto-adds Entry or Reply based on parent |
| Smart Add Sibling | `Ctrl+Shift+D` | Add adjacent node at same level |
| Add Entry | Context menu | Add NPC line |
| Add Reply | Context menu | Add PC response |

---

## Reordering Nodes

| Action | Shortcut |
|--------|----------|
| Move Up | `Ctrl+Shift+Up` |
| Move Down | `Ctrl+Shift+Down` |

---

## Undo/Redo

| Action | Shortcut |
|--------|----------|
| Undo | `Ctrl+Z` |
| Redo | `Ctrl+Y` |

Undo stack preserves tree selection and expansion state.

---

## Cut/Copy/Paste

| Action | Shortcut |
|--------|----------|
| Cut | `Ctrl+X` |
| Copy | `Ctrl+C` |
| Paste | `Ctrl+V` |

**Paste options** (via context menu):
- Paste as Duplicate: Creates copy of node
- Paste as Link: References original node

---

## Saving

- **File → Save** (`Ctrl+S`)
- **File → Save As** (`Ctrl+Shift+S`)
- Auto-save configurable in [Settings](Parley-Settings)

---

## Conversation Settings

Select **ROOT** node for conversation-wide properties:

- Prevent Camera Zoom
- On Conversation End behavior
- On Conversation Abort behavior

---

## See Also

- [Properties Panel](Parley-Properties-Panel) - Edit node details
- [Spell Check](Parley-Spell-Check) - Catch typos as you type
- [Keyboard Shortcuts](Parley-Keyboard-Shortcuts) - Full shortcut list
- [Color-Coded NPCs](Parley-Color-Coded-NPCs) - Speaker visuals

---

*Page freshness: 2026-04-12*

[Home](Home) | [Index](Index)
