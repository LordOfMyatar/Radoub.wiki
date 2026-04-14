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
| User Files | (none) | Loose files in dialog directory |
| HAK files | ☐ | Module HAK archives |
| Base Game | ○ | Base game resources from BIF archives |

### Source Checkboxes

Toggle which sources to search:

- **User Files**: Override folder sounds (enabled by default)
- **HAK files**: Module HAK archives (enabled by default)
- **Base Game**: Base game sounds from BIF archives (disabled by default, slower scan)
- **Mono Only**: Hide stereo files incompatible with NWN dialogs (enabled by default)

All settings persist between sessions.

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

The Mono Only filter (default ON) hides incompatible stereo files. ADPCM WAV files from the base game are automatically converted to PCM for playback compatibility.

---

## See Also

- [Properties Panel](Parley-Properties-Panel) - Node editing
- [Settings](Parley-Settings) - Resource path configuration

---

*Page freshness: 2026-04-12*

[Home](Home) | [Index](Index)
