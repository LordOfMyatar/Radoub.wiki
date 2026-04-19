# Color-Coded NPCs

Visual distinction for speakers in multi-NPC conversations.

---

## Overview

Parley color-codes dialog nodes by speaker:
- Quick visual identification
- Consistent colors per speaker tag
- Customizable per-NPC preferences

<img src="images/Conversation_Cont_Lista_Becky.png" alt="Color-coded conversation" width="60%">

---

## Default Colors

| Speaker | Color | Shape | Customizable |
|---------|-------|-------|--------------|
| PC (Player) | Blue | Circle | No |
| Owner (default NPC) | Orange | Square | No |
| Named NPCs | Hash-assigned | Hash-assigned | Yes |

Named NPCs get consistent colors within a session based on their tag.

---

## Customizing Speaker Visuals

1. Select a node with the speaker tag
2. In **Node Text Panel**, click the speaker icon
3. Choose color and shape
4. Preference saved for that tag

<img src="images/Conversation_Speaker_Tag.png" alt="Setting speaker tag" width="60%">

### Available Shapes

- Circle
- Square
- Triangle
- Diamond
- Pentagon
- Star

### Color Options

Full color picker available for named NPCs.

---

## Case Sensitivity

Speaker tags are **case-sensitive**:
- `Becky` and `BECKY` are different speakers
- Each gets its own color assignment

---

## Disabling

To disable color coding:

1. Open **Settings → UI Settings**
2. Uncheck **NPC Speaker Coloring**
3. All nodes show default styling

---

## Theme Integration

Speaker colors adapt to theme:
- Light themes: Slightly darker shades
- Dark themes: Brighter, more saturated
- Accessibility themes: High contrast options

---

## See Also

- [Editing Dialogs](Parley-Editing-Dialogs) - Tree view
- [Properties Panel](Parley-Properties-Panel) - Node Text Panel
- [Themes](Parley-Themes) - Available themes
- [Flowchart View](Parley-Flowchart-View) - Uses same speaker colors

---

*Page freshness: 2026-04-18*

[Home](Home) | [Index](Index)
