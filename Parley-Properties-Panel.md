# Properties Panel

Edit node details: text, scripts, sounds, and metadata.

---

## Node Tab

Basic node properties:

<img src="images/Tab_Node.png" alt="Node Tab" width="60%">

| Field | Description |
|-------|-------------|
| Comment | Internal notes (not shown in-game) |
| Quest/Journal | Link to journal entries |
| Sound | Voiceover audio file |

**Sound field**: Click browse (`...`) to open [Sound Browser](Parley-Sound-Browser).

---

## Scripts Tab

Manage conditional and action scripts.

<img src="images/Tab_Scripts.png" alt="Scripts Tab" width="60%">

### Conditional Scripts (Appears When)

Controls when a dialog option appears:

| Field | Description |
|-------|-------------|
| Script Name | NWScript that returns TRUE/FALSE |
| Parameters | Script parameters (auto-trimmed) |

**Buttons:**
- **Browse**: Open [Script Browser](Parley-Script-Browser)
- **Suggest**: Show cached parameter suggestions
- **Edit**: Open in external editor

### Action Scripts

Executes when node is selected:

Same fields and buttons as conditional scripts.

### Script Parameters

- Auto-trim removes leading/trailing whitespace
- Parameter browser shows available parameters from script
- Cached suggestions based on script analysis
- See [Settings](Parley-Settings) for parameter configuration

---

## Node Text Panel

Quick access to frequently edited properties:

| Field | Description |
|-------|-------------|
| Text | Dialog text shown in-game |
| Speaker Tag | NPC speaker identifier |

### Speaker Visuals

Customize per-speaker colors and shapes:

| Speaker | Default | Customizable |
|---------|---------|--------------|
| PC (Player) | Blue circle | No |
| Owner (default NPC) | Orange square | No |
| Named NPCs | Hash-assigned | Yes |

Click speaker icon to customize. See [Color-Coded NPCs](Parley-Color-Coded-NPCs).

---

## Scrap Panel

Holds deleted nodes for recovery:

- Persists between sessions (unlike Aurora Toolset)
- **Restore**: Recover individual nodes
- **Clear**: Empty scrap contents

---

## See Also

- [Sound Browser](Parley-Sound-Browser) - Find audio files
- [Script Browser](Parley-Script-Browser) - Find scripts
- [Editing Dialogs](Parley-Editing-Dialogs) - Tree navigation

---

[Home](Home) | [Index](Index)
