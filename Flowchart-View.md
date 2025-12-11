# Flowchart View

Visual flowchart plugin for dialog structure.

> **⚠️ Windows Only**: Flowchart View currently only works on Windows. Linux/macOS support is blocked by WebView2 dependency issues. See [Platform Support](#platform-support) below.

---

## Overview

Displays your dialog as a flowchart with:
- Hierarchical node layout
- Color-coded speakers
- Script indicators
- Bidirectional selection sync

---

## Platform Support

| Platform | Status |
|----------|--------|
| Windows | ✅ Fully supported |
| Linux | ❌ Not working (dependency issues) |
| macOS | ❌ Not tested |

**Why?** The flowchart uses WebView2/CEF for rendering. Ubuntu 24 LTS and other modern Linux distributions have incompatible library versions. This is tracked in [GitHub Issue #321](https://github.com/LordOfMyatar/Radoub/issues/321).

---

## Installation

**Windows only:**

1. Download from [Releases](https://github.com/LordOfMyatar/Radoub/releases?q=flowchart-view)
2. Extract to `~/Parley/`
3. Enable in Settings → Plugins
4. Restart Parley

See [Using Plugins](Using-Plugins) for detailed steps.

---

## Opening the Panel

1. Load a dialog file
2. **View → Plugin Panels → Flowchart View**

Or the panel may open automatically on dialog load.

---

## Navigation

### Selection Sync

Click a node in the flowchart to select it in the tree view (and vice versa).

Toggle sync: Use the checkbox in the flowchart toolbar.

### Pan and Zoom

- **Scroll**: Pan the view
- **Mouse wheel**: Zoom in/out
- **Click + drag**: Pan

---

## Node Appearance

### Colors

Nodes use speaker colors from Parley preferences:
- **PC**: Blue
- **Owner**: Orange
- **Named NPCs**: Custom or hash-assigned

### Shapes

Speaker shapes appear as icons on nodes.

### Script Indicators

| Icon | Meaning |
|------|---------|
| ⚡ | Has action script |
| ❓ | Has condition script |

### Link Nodes

Referenced nodes (links) show:
- Dashed border
- Reduced opacity
- Point to original node

---

## Toolbar

| Button | Function |
|--------|----------|
| ⟳ | Manual refresh |
| ⏸/▶ | Toggle auto-refresh |
| Sync checkbox | Toggle selection sync |
| SVG | Export as SVG |
| PNG | Export as PNG |

---

## Export

### SVG Export

Vector format, scalable:
1. Click **SVG** button
2. Choose save location
3. Opens in any vector editor or browser

### PNG Export

Raster format at 2x resolution:
1. Click **PNG** button
2. Choose save location
3. High quality for documentation

Exports use current theme colors.

---

## Troubleshooting

### Panel Not Loading

- Check plugin is enabled in Settings
- Check logs: `~/Parley/Logs/Session_*/Plugin_*.log`

### Not Working on Linux/macOS

Flowchart View requires WebView2 which has dependency issues on Linux. There is no workaround at this time. Track progress: [GitHub Issue #321](https://github.com/LordOfMyatar/Radoub/issues/321).

### Slow Performance

Large dialogs may be slow to render. Try:
- Disable auto-refresh (⏸ button)
- Use manual refresh (⟳) when needed

### Selection Not Syncing

- Check sync checkbox is enabled
- Try manual refresh

---

## See Also

- [Using Plugins](Using-Plugins) - Plugin installation
- [Color-Coded NPCs](Color-Coded-NPCs) - Speaker colors
- [Editing Dialogs](Editing-Dialogs) - Tree view editing

---

[Home](Home) | [Index](Index)
