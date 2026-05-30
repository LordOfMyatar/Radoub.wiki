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
- Status bar shows the total count plus a per-source breakdown for the sources that are enabled, for example: "150 sounds (100 base game, 25 from HAK)"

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

1. Select a sound in the list
2. Click **OK**, or double-click the sound
3. Sound filename appears in node's Sound field

---

## Location Override

Search an alternate folder instead of the dialog directory:

1. Enable the other-location checkbox, then click the browse button to pick a folder
2. Unchecking the checkbox returns the search to the dialog directory
3. The override applies to the current session only

---

## NWN Audio Requirements

| Property | Requirement |
|----------|-------------|
| Format | WAV |
| Channels | Mono (stereo not supported) |
| Sample Rate | Any standard rate |

The Mono Only filter (default ON) hides incompatible stereo files. Non-PCM base-game WAV files (such as ADPCM) are automatically converted to PCM for playback compatibility.

---

## See Also

- [Properties Panel](Parley-Properties-Panel) - Node editing
- [Settings](Parley-Settings) - Resource path configuration

---

*Page freshness: 2026-05-30*

[Home](Home) | [Index](Index)
