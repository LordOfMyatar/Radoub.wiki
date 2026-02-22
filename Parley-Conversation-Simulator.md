# Conversation Simulator

Walk through dialog branches to test your conversations with optional text-to-speech.

---

## Overview

The Conversation Simulator lets you experience dialogs as a player would, stepping through NPC lines and selecting PC responses. It tracks which paths you've tested and optionally reads the dialog aloud using text-to-speech.

**Open**: View > Conversation Simulator, or press `F6`

---

## Basic Usage

### Starting a Conversation

1. Open a dialog file in Parley
2. Press `F6` or use View > Conversation Simulator
3. The simulator shows all root entries (starting points)
4. Select one to begin

### Navigation

- **NPC text** displays in the upper panel with the speaker name
- **PC replies** appear as selectable options below
- Click a reply to advance the conversation
- **Skip** auto-advances when there's only one reply option
- **Restart** returns to the root entry selection
- **Exit** closes the simulator

### Warnings

The simulator displays warnings for common issues:

| Warning | Meaning |
|---------|---------|
| "No conditional scripts found" | Dialog has no branching based on conditions |
| "NPC entries without conditions" | Sibling NPC entries exist but only the first is reachable |
| "Loop detected" | You've returned to a previously visited state |

---

## Coverage Tracking

The simulator tracks which dialog nodes you've visited during testing.

### Reading Coverage

The coverage display shows: `X of Y nodes (Z%)`

- **X**: Nodes you've visited in this dialog
- **Y**: Total unique reply nodes
- **Z%**: Coverage percentage

Each root entry shows its own coverage: `(2/3)` means 2 of 3 replies under that entry have been visited.

### Checkmarks

- Visited replies show a checkmark (✓) prefix
- Root entries with 100% coverage show their count in the selection list

### Clearing Coverage

Click **Clear** to reset coverage tracking for the current dialog. Coverage persists across sessions until cleared.

---

## Text-to-Speech

The simulator can read dialog text aloud using your system's TTS engine.

### Platform Support

| Platform | TTS Engine | Notes |
|----------|------------|-------|
| Windows | System.Speech.Synthesis | Built-in, uses installed voices |
| macOS | Piper (preferred) or `say` | Piper: neural voices; `say`: built-in system voices |
| Linux | Piper (preferred) or espeak-ng | Piper: neural voices; espeak-ng: requires installation |

Piper provides high-quality neural text-to-speech with 13 voice models covering NWN-supported languages. When available, Piper is preferred over platform-native engines.

### Enabling TTS

1. Expand the "Text-to-Speech Settings" panel
2. Check **Enable TTS**
3. Configure voice assignments for each speaker

### TTS Controls

| Control | Function |
|---------|----------|
| **Speak** button | Manually speak current NPC text |
| **Stop** button | Stop current speech |
| **Enable TTS** | Master toggle for TTS |
| **Auto-Speak** | Automatically speak each line (NPC and PC) |
| **Auto-Advance** | Auto-advance when single reply (waits for TTS) |
| **Speed** slider | Adjust speech rate (0.5x - 2.0x) |

### Voice Assignments

Assign different voices to different speakers:

- **(Owner)**: Default NPC voice (used when speaker field is empty)
- **(PC)**: Player character voice
- **Named speakers**: Any speaker names found in the dialog

Voices are populated from your system's installed TTS voices.

### Auto-Speak Mode

When **Auto-Speak** is enabled:

1. NPC lines are spoken automatically when displayed
2. PC replies are spoken when selected
3. The simulator waits for speech to complete before advancing

### Auto-Advance Mode

When **Auto-Advance** is enabled:

- If only one reply option exists, automatically select it
- When combined with Auto-Speak, waits for TTS to finish first
- Stops at dialog forks where you must choose

---

## Text Validation

The simulator validates dialog text for NWN compatibility (Windows-1252 character set). Unsupported characters (emoji, Cyrillic, etc.) are flagged with their position and context.

Warnings show affected nodes grouped by entry/reply with the specific unsupported characters highlighted.

---

## TTS Troubleshooting

### Windows

TTS should work out of the box. If no voices appear:

1. Open Settings > Time & Language > Speech
2. Ensure speech recognition is enabled
3. Download additional voices if needed

### macOS

The `say` command is built into macOS. If unavailable:

1. Open System Settings > Accessibility > Spoken Content
2. Verify speech options are configured

### Linux

**Piper** (recommended for quality):

See [Piper TTS](https://github.com/rhasspy/piper) for installation. Parley auto-detects Piper when available.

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

- Use **Auto-Speak + Auto-Advance** for hands-free testing of linear paths
- Use different voices for NPC vs PC to distinguish speakers
- Clear coverage when you want to re-test paths
- The coverage persists per-file, so you can test across multiple sessions

---

## See Also

- [Editing Dialogs](Parley-Editing-Dialogs) - Dialog editing basics
- [Keyboard Shortcuts](Parley-Keyboard-Shortcuts) - All shortcuts including F6
- [Settings](Parley-Settings) - Application settings

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2026-02-21*
