# Properties panel

Edit node details — text, scripts, sounds, and metadata.

---

## Node tab

Basic node properties:

<img src="images/Tab_Node.png" alt="Node Tab" width="60%">

| Field | Description |
|-------|-------------|
| Comment | Internal notes (not visible in-game) |
| Quest/Journal | Link to journal entries |
| Sound | Voiceover audio file |

For the **Sound** field, click browse (`...`) to open the [Sound Browser](Parley-Sound-Browser).

---

## Scripts tab

Manage conditional and action scripts.

<img src="images/Tab_Scripts.png" alt="Scripts Tab" width="60%">

### Conditional scripts (Appears When)

Controls whether a dialog option appears:

| Field | Description |
|-------|-------------|
| Script Name | NWScript that returns `TRUE`/`FALSE` |
| Parameters | Script parameters (auto-trimmed) |

**Buttons:**

- **Browse** — open the [Script Browser](Parley-Script-Browser)
- **Suggest** — show cached parameter suggestions
- **Edit** — open in the external editor

### Action scripts

Run when the node is selected. Same fields and buttons as conditional scripts.

### Script parameters

- Auto-trim strips leading and trailing whitespace
- The parameter browser shows declared parameters from the script
- Cached suggestions come from script analysis
- See [Settings](Parley-Settings) for cache configuration

---

## Node text panel

Quick access to frequently edited properties:

| Field | Description |
|-------|-------------|
| Text | In-game dialog text |
| Speaker Tag | NPC speaker identifier |

### Speaker visuals

Customize per-speaker colors and shapes:

| Speaker | Default | Customizable |
|---------|---------|--------------|
| PC (Player) | Blue circle | No |
| Owner (default NPC) | Orange square | No |
| Named NPCs | Hash-assigned | Yes |

Click the speaker icon to customize. See [Color-Coded NPCs](Parley-Color-Coded-NPCs).

### NPC info display

For NPC dialog nodes, Parley shows creature info below the speaker field:

| Info | Description |
|------|-------------|
| **Portrait** | Portrait ResRef from the creature blueprint |
| **Soundset** | Soundset name and gender from the creature blueprint |

The data resolves through cached UTC files from the module.

### Soundset preview

When an NPC has a valid soundset, a preview panel appears:

1. Pick a sound type from the dropdown (Hello, Goodbye, Attack, Death, etc.).
2. Click play.
3. Sounds load from SSF files through the game data service.

---

## Scrap panel

Holds deleted nodes for recovery:

- Persists between sessions (unlike the Aurora Toolset)
- **Restore** — recover individual nodes
- **Clear** — empty the scrap

---

## See also

- [Sound Browser](Parley-Sound-Browser) — find audio files
- [Script Browser](Parley-Script-Browser) — find scripts
- [Editing Dialogs](Parley-Editing-Dialogs) — tree navigation

---

*Page freshness: 2026-05-24*

[Home](Home) | [Index](Index)
