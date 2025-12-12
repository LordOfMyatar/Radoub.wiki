# Flowchart View

Visual flowchart for dialog structure using native Avalonia controls.

> **Cross-Platform**: Flowchart View works on Windows, Linux, and macOS. As of v0.1.53, it uses native Avalonia controls instead of WebView.

---

## Overview

Displays your dialog as a flowchart with:
- Hierarchical node layout (Sugiyama algorithm)
- Color-coded speakers
- Script indicators
- Bidirectional selection sync
- Multiple layout modes

---

## Opening the Flowchart

### Keyboard Shortcut

Press **F5** to open the flowchart (uses current layout mode).

### Menu

**View → Flowchart → Open** (or F5)

---

## Layout Modes

Choose your preferred layout from **View → Flowchart → Layout**:

| Mode | Description |
|------|-------------|
| **Floating Window** | Opens flowchart in separate window (default) |
| **Side-by-Side** | Embeds flowchart panel in resizable column beside tree |
| **Tabbed** | Adds flowchart as tab in left pane with Dialog Tree |

Your layout preference is saved and restored on next launch.

---

## Navigation

### Selection Sync

Click a node in the flowchart to select it in the tree view (and vice versa).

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

### Scrolling

Use scrollbars to navigate large flowcharts.

---

## Node Appearance

### ROOT Node

The flowchart shows a ROOT node at the top displaying the dialog filename. All starting entries branch from ROOT.

### Colors

Nodes use speaker colors from Parley preferences:
- **PC**: Blue
- **Owner**: Orange
- **Named NPCs**: Custom or hash-assigned

### Script Indicators

| Icon | Meaning |
|------|---------|
| ⚡ | Has action script |
| ❓ | Has condition script |

### Link Nodes

Referenced nodes (links) show:
- Reduced opacity (70%)
- Gray background
- Point to original node

---

## Export

### PNG Export

**View → Flowchart → Export → PNG**

Exports the current flowchart view as a PNG image at 96 DPI. The export captures the actual rendered graph with proper hierarchical layout.

### SVG Export

**View → Flowchart → Export → SVG**

Exports as SVG vector format. Note: SVG uses a simplified grid layout and may not reflect the exact visual hierarchy shown in the viewer.

---

## Toolbar (Floating/Side-by-Side)

| Button | Function |
|--------|----------|
| **+** | Zoom in |
| **-** | Zoom out |
| **Reset** | Reset to 100% zoom |
| **Fit** | Fit to window |

---

## Known Limitations

- **Scrollbars**: Don't update automatically when zooming (use scrollbar after zoom)
- **Panning**: Use scrollbars to navigate; mouse drag panning not yet supported
- **SVG Layout**: SVG export uses simplified grid layout

---

## Troubleshooting

### Flowchart Not Updating

If the flowchart doesn't update after editing:
1. Close and reopen the flowchart (F5)
2. Or switch layout modes to force refresh

### Nodes Not Clickable

Ensure you're clicking directly on a node border/background, not empty space.

### Selection Not Syncing

Selection sync should work automatically. If a node seems not selected, try clicking it again.

---

## See Also

- [Keyboard Shortcuts](Keyboard-Shortcuts) - F5 and zoom shortcuts
- [Color-Coded NPCs](Color-Coded-NPCs) - Speaker colors
- [Editing Dialogs](Editing-Dialogs) - Tree view editing
- [Settings](Settings) - UI preferences

---

[Home](Home) | [Index](Index)