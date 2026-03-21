# Flowchart View

Visual flowchart for dialog structure using native Avalonia controls.

> **Cross-Platform**: Flowchart View works on Windows, Linux, and macOS. As of v0.1.53, it uses native Avalonia controls instead of WebView.

---

## Overview

Displays your dialog as a flowchart with:
- Hierarchical node layout (Sugiyama algorithm)
- Color-coded speakers
- Script and quest tag indicators
- Bidirectional selection sync
- Multiple layout modes
- Collapse/expand subtrees (v0.1.71+)

---

## Opening the Flowchart

### Keyboard Shortcut

Press **F5** to open the flowchart in Floating Window mode.

### Menu

**View > Flowchart > Open** (or F5)

---

## Layout Modes

Choose your preferred layout from **View > Flowchart > Layout**:

| Mode | Description |
|------|-------------|
| **Floating Window** | Opens flowchart in separate window (default) |
| **Side-by-Side** | Embeds flowchart panel to the right of the Script/Node tabs |
| **Tabbed** | Adds flowchart as tab in left pane with Dialog Tree |

Your layout preference is saved and restored on next launch.

---

## Navigation

### Selection Sync

Click a node in the flowchart to select it in the tree view (and vice versa).

### Collapse/Expand (v0.1.71+)

Manage visual complexity by collapsing subtrees:

| Control | Action |
|---------|--------|
| **Double-click node** | Toggle collapse/expand for that subtree |
| **Collapse All** button | Collapse all nodes with children |
| **Expand All** button | Expand all collapsed nodes |

Collapsed nodes show a child count indicator:
- **5** = 5 hidden children (collapsed)
- **5** = 5 visible children (expanded)

The status bar shows hidden node count: "12 nodes shown (8 hidden)"

Collapse state syncs with TreeView - collapsing in flowchart collapses in tree.

### Context Menu

Right-click a node in the flowchart to access the same operations available in TreeView:

| Action | Description |
|--------|-------------|
| **Add Node** | Add child node |
| **Add Sibling** | Add sibling node |
| **Delete** | Delete selected node |
| **Cut/Copy/Paste** | Clipboard operations |
| **Paste as Link** | Create link to copied node |
| **Move Up/Down** | Reorder among siblings |
| **Expand/Collapse** | Toggle subtree visibility |
| **Go to Parent** | Navigate to parent node |
| **Go to Link Target** | Navigate to linked node |

### Zoom Controls

| Control | Action |
|---------|--------|
| **+** button | Zoom in |
| **-** button | Zoom out |
| **Reset** button | Return to 100% |
| **Fit** button | Fit graph to window |
| **Ctrl + Mouse Wheel** | Zoom in/out |
| **Ctrl + Plus/Minus** | Zoom in/out |
| **Ctrl + 0** | Reset zoom |

### Panning

| Control | Action |
|---------|--------|
| **Middle Mouse Drag** | Pan the flowchart |
| **Shift + Left Mouse Drag** | Pan the flowchart (alternative) |

### Scrolling

Scrollbars update automatically when zooming.

---

## Node Appearance

### ROOT Node

The flowchart shows a ROOT node at the top displaying the dialog filename. All starting entries branch from ROOT.

### Colors

Nodes have theme-aware backgrounds for text readability, with thick colored borders showing speaker identity. All colors use semantic theme resources (DynamicResource) for proper light/dark mode support.

- **ROOT**: Neutral gray (structural node)
- **PC (Reply)**: Blue border
- **Owner**: Orange border
- **Named NPCs**: Custom or hash-assigned border colors

### Node Indicators

| Icon | Meaning |
|------|---------|
| ⚡ | Has action script |
| ❓ | Has condition script |
| 📋 | Has quest tag assigned |

### Link Nodes

Referenced nodes (links) show:
- Reduced opacity (70%)
- Gray background
- Point to original node

---

## Export

### PNG Export

**View > Flowchart > Export > PNG**

Exports the current flowchart view as a PNG image at 96 DPI. The export captures the actual rendered graph with proper hierarchical layout.

### SVG Export

**View > Flowchart > Export > SVG**

Exports as SVG vector format. Uses hierarchical tree layout with subtree width balancing for readable output.

---

## Toolbar (Floating/Side-by-Side)

| Button | Function |
|--------|----------|
| **+** | Zoom in |
| **-** | Zoom out |
| **Reset** | Reset to 100% zoom |
| **Fit** | Fit to window |
| **Collapse All** | Collapse all subtrees |
| **Expand All** | Expand all subtrees |

---

## Known Limitations

- **SVG Layout**: SVG export uses hierarchical tree layout which may differ slightly from the Sugiyama layout shown in the viewer
- **Manual Repositioning**: Nodes cannot be manually repositioned; layout is automatic (Sugiyama algorithm)

---

## Troubleshooting

### Flowchart Not Updating

The flowchart now auto-updates when nodes are added, deleted, or moved (v0.1.71+). If issues persist:
1. Close and reopen the flowchart (F5)
2. Or switch layout modes to force refresh

### Nodes Not Clickable

Ensure you're clicking directly on a node border/background, not empty space.

### Selection Not Syncing

Selection sync should work automatically. If a node seems not selected, try clicking it again.

---

## See Also

- [Keyboard Shortcuts](Parley-Keyboard-Shortcuts) - F5 and zoom shortcuts
- [Color-Coded NPCs](Parley-Color-Coded-NPCs) - Speaker colors
- [Editing Dialogs](Parley-Editing-Dialogs) - Tree view editing
- [Settings](Parley-Settings) - UI preferences

---

*Page freshness: 2026-03-19*

[Home](Home) | [Index](Index)
