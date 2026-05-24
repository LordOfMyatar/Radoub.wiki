# Conversation Simulator

Walk through dialog branches to test conversations, with optional text-to-speech.

---

## Overview

The Conversation Simulator plays dialogs as a player would — stepping through NPC lines and choosing PC replies. It tracks which paths you've tested and can read text aloud through your system TTS.

Open via **View > Conversation Simulator** or `F6`.

---

## Basic usage

### Starting a conversation

1. Open a dialog file.
2. Press `F6` (or **View > Conversation Simulator**).
3. The simulator shows all root entries (starting points).
4. Pick one to begin.

### Navigation

- NPC text appears in the upper panel with the speaker name.
- PC replies appear below as selectable options.
- Click a reply to advance.
- **Skip** auto-advances when only one reply exists.
- **Restart** returns to the root-entry selection.
- **Exit** closes the simulator.

### Warnings

| Warning | Meaning |
|---------|---------|
| "No conditional scripts found" | Dialog has no condition-based branching |
| "NPC entries without conditions" | Sibling NPC entries exist but only the first is reachable |
| "Loop detected" | You returned to a previously visited state |

---

## Coverage tracking

The simulator tracks visited nodes per dialog.

### Reading coverage

The display shows `X of Y nodes (Z%)`:

- **X** — nodes visited in this dialog
- **Y** — total unique reply nodes
- **Z%** — coverage percentage

Each root entry shows its own coverage: `(2/3)` means 2 of 3 replies have been visited.

### Checkmarks

- Visited replies show a `✓` prefix.
- Root entries at 100% coverage show their count in the selection list.

### Clearing coverage

**Clear** resets coverage for the current dialog. Coverage persists across sessions until cleared.

---

## Text-to-speech

The simulator can read dialog text aloud through your system's TTS engine.

### Platform support

| Platform | TTS engine | Notes |
|----------|------------|-------|
| Windows | System.Speech.Synthesis | Built-in; uses installed voices |
| macOS | Piper (preferred) or `say` | Piper for neural voices; `say` for built-in system voices |
| Linux | Piper (preferred) or espeak-ng | Piper for neural voices; espeak-ng requires installation |

Piper offers high-quality neural TTS with 13 voice models covering NWN-supported languages. When Piper is available, Parley prefers it over the platform engine.

### Enabling TTS

1. Expand the **Text-to-Speech Settings** panel.
2. Check **Enable TTS**.
3. Assign voices to each speaker.

### TTS controls

| Control | Function |
|---------|----------|
| **Speak** | Speak the current NPC text |
| **Stop** | Stop current speech |
| **Enable TTS** | Master toggle |
| **Auto-Speak** | Speak each line automatically (NPC and PC) |
| **Auto-Advance** | Advance when only one reply (waits for TTS) |
| **Speed** | Speech rate (0.5×–2.0×) |

### Voice assignments

Assign voices per speaker:

- **(Owner)** — default NPC voice (used when the speaker field is empty)
- **(PC)** — player character voice
- **Named speakers** — any speaker names found in the dialog

Voices come from your system's installed TTS voices.

### Auto-Speak mode

When **Auto-Speak** is enabled:

1. NPC lines speak as they display.
2. PC replies speak on selection.
3. The simulator waits for speech to finish before advancing.

### Auto-Advance mode

When **Auto-Advance** is enabled:

- A single reply option is selected automatically.
- Combined with Auto-Speak, it waits for TTS to finish first.
- It stops at forks where a choice is required.

---

## Text validation

The simulator validates dialog text for NWN compatibility (Windows-1252). Unsupported characters (emoji, Cyrillic, etc.) are flagged with position and context.

Warnings group affected nodes by entry or reply and highlight the unsupported characters.

---

## TTS troubleshooting

### Windows

TTS usually works out of the box. If no voices appear:

1. Open **Settings > Time & Language > Speech**.
2. Confirm speech recognition is enabled.
3. Download additional voices.

### macOS

The `say` command ships with macOS. If unavailable:

1. Open **System Settings > Accessibility > Spoken Content**.
2. Verify speech options.

### Linux

**Piper** (recommended for quality): see [Piper TTS](https://github.com/rhasspy/piper) for installation. Parley auto-detects Piper when present.

**espeak-ng** (fallback):

```bash
# Ubuntu/Debian
sudo apt install espeak-ng

# Fedora
sudo dnf install espeak-ng

# Arch
sudo pacman -S espeak-ng
```

---

## Tips

- Use **Auto-Speak + Auto-Advance** for hands-free linear testing.
- Assign different voices to NPC and PC to tell them apart.
- Clear coverage when re-testing paths.
- Coverage persists per file across sessions.

---

## See also

- [Editing Dialogs](Parley-Editing-Dialogs) — dialog editing basics
- [Keyboard Shortcuts](Parley-Keyboard-Shortcuts) — all shortcuts including `F6`
- [Settings](Parley-Settings) — application settings

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2026-05-24*
