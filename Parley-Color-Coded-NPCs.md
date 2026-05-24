# Color-coded NPCs

Visual distinction for speakers in multi-NPC conversations.

---

## Overview

Parley color-codes dialog nodes by speaker:

- Quick visual identification
- Consistent colors per speaker tag
- Customizable per NPC

<img src="images/Conversation_Cont_Lista_Becky.png" alt="Color-coded conversation" width="60%">

---

## Default colors

| Speaker | Color | Shape | Customizable |
|---------|-------|-------|--------------|
| PC (Player) | Blue | Circle | No |
| Owner (default NPC) | Orange | Square | No |
| Named NPCs | Hash-assigned | Hash-assigned | Yes |

Named NPCs keep consistent colors within a session based on their tag.

---

## Customizing speaker visuals

1. Select a node with the speaker tag.
2. In the **Node Text Panel**, click the speaker icon.
3. Pick a color and shape.
4. Parley saves the preference for that tag.

<img src="images/Conversation_Speaker_Tag.png" alt="Setting speaker tag" width="60%">

### Available shapes

- Circle
- Square
- Triangle
- Diamond
- Pentagon
- Star

### Color options

A full color picker is available for named NPCs.

---

## Case sensitivity

Speaker tags are case-sensitive. `Becky` and `BECKY` are different speakers; each gets its own color.

---

## Disabling

To disable color coding:

1. Open **Settings → UI Settings**.
2. Uncheck **NPC Speaker Coloring**.
3. All nodes return to default styling.

---

## Theme integration

Speaker colors adapt to the active theme:

- Light themes — slightly darker shades
- Dark themes — brighter, more saturated
- Accessibility themes — high contrast

---

## See also

- [Editing Dialogs](Parley-Editing-Dialogs) — tree view
- [Properties Panel](Parley-Properties-Panel) — Node Text Panel
- [Themes](Parley-Themes) — available themes
- [Flowchart View](Parley-Flowchart-View) — uses the same speaker colors

---

*Page freshness: 2026-05-24*

[Home](Home) | [Index](Index)
