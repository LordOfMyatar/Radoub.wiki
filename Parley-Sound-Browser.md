# Sound Browser

Find and assign audio files to dialog nodes.

---

## Opening

1. Select a node in the tree
2. Go to **Properties Panel → Node Tab**
3. Click browse (`...`) next to Sound field

<img src="images/SoundBrowser.png" alt="Sound Browser" width="60%">

---

## Sound Sources

The browser searches multiple locations:

| Source | Icon | Description |
|--------|------|-------------|
| Override | (none) | Loose files in dialog directory |
| HAK files | ☐ | Module HAK archives |
| BIF archives | ○ | Base game resources |

### Source Checkboxes

Toggle which sources to search:

- **Game resources**: Override folder sounds
- **HAK files**: Module HAK archives
- **BIF archives**: Base game sounds (slower scan)

Settings persist between sessions.

---

## Searching

- Type in search box to filter by filename
- Results update as you type
- Status bar shows count: "150 sounds (25 from HAK)"

---

## Preview

1. Select a sound in the list
2. Click **Play** button
3. Status bar shows format info

**Validation:**
- Mono files: Ready for dialog use
- Stereo files: Show warning (NWN dialogs require mono)
- Invalid format: Shows error icon

---

## Assigning Sounds

1. Select sound in list
2. Click **Select** or double-click
3. Sound filename appears in node's Sound field

---

## Location Override

Override the default search location:

1. Click **browse...** to select alternate folder
2. **reset** returns to dialog directory
3. Override is per-session only

---

## NWN Audio Requirements

| Property | Requirement |
|----------|-------------|
| Format | WAV |
| Channels | Mono (stereo not supported) |
| Sample Rate | Any standard rate |

The mono-only filter (default ON) hides incompatible stereo files.

---

## See Also

- [Properties Panel](Parley-Properties-Panel) - Node editing
- [Settings](Parley-Settings) - Resource path configuration

---

*Page freshness: 2026-03-19*

[Home](Home) | [Index](Index)
