# Troubleshooting

Common issues and solutions.

---

## Known issues and bugs

For the current list of known issues and bugs:

- [Open known issues](https://github.com/LordOfMyatar/Radoub/issues?q=is%3Aissue+label%3A%22Known+Issue%22+is%3Aopen)
- [All known issues (open and closed)](https://github.com/LordOfMyatar/Radoub/issues?q=is%3Aissue+label%3A%22Known+Issue%22)
- [Open bugs](https://github.com/LordOfMyatar/Radoub/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
- [All open issues](https://github.com/LordOfMyatar/Radoub/issues?q=is%3Aissue+is%3Aopen)

---

## Reporting issues

See [Support Scope](Support-Scope) for the reporting process and [How to Capture Logs](How-to-Capture-Logs) for log locations.

---

## Common issues

### File does not open

**Symptoms:** error message or crash when opening a `.dlg` file.

**Solutions:**

- Verify the file is not corrupted (try the Aurora Toolset).
- Check the file is not read-only.
- Confirm the filename is at most 16 characters (Aurora limit).

### Changes are not saving

**Symptoms:** edits disappear after closing.

**Solutions:**

- Check for duplicate parameter keys (blocks save).
- Verify write permissions on the file.
- Check the status bar for save errors.

### Undo does not work

**Symptoms:** `Ctrl+Z` does nothing or requires multiple presses.

**Solution:** fixed in v0.1.39. Update to the latest version.

---

## FlowView issues

### FlowView is not displaying

1. Enable FlowView via **View > FlowView**.
2. Reset state with safe mode: `Parley --safemode`.
3. Confirm a dialog file is open.

---

## SafeMode recovery

SafeMode resets visual settings to defaults when themes or fonts make the UI unusable.

### Starting in SafeMode

**Parley**:
```bash
Parley --safemode
# or
Parley -s
```

**Manifest**:
```bash
Manifest --safemode
# or
Manifest -s
```

**Quartermaster**:
```bash
Quartermaster --safemode
# or
Quartermaster -s
```

**Fence**:
```bash
Fence --safemode
# or
Fence -s
```

**Relique**:
```bash
Relique --safemode
# or
Relique -s
```

### What SafeMode resets

**All tools:**

- Theme — resets to Light
- Fonts — resets to system defaults (14pt)

**Parley additional:**

- FlowView — disabled
- Parameter cache — cleared
- Optional — clear scrap (deleted-node history)

### When to use SafeMode

- The UI is unreadable due to theme or font issues.
- The app crashes on startup after a settings change.

### After SafeMode

Settings persist, so visual settings remain at defaults until you change them again.

---

## Performance issues

### Slow Sound or Script Browser

BIF scanning is slow on large installs.

**Workarounds:**

- Uncheck **BIF archives** when not needed.
- Use the location override to narrow the search.

---

## Platform-specific

### Windows

#### SmartScreen warning

On first launch, Windows may show a "Windows protected your PC" warning — expected behavior for unsigned applications.

<img src="images/WindowsProtectedYourPC_a.png" alt="Windows SmartScreen Warning" width="50%">

To run the application:

1. Click **More info**.
2. Click **Run anyway**.

<img src="images/WindowsProtectedYourPC_b.png" alt="Windows SmartScreen Run Anyway" width="50%">

The warning appears because the applications are not yet code-signed. Code signing is planned.

### macOS

- **"Cannot be opened"** — open **System Preferences > Security > Allow**.
- **Apple Silicon** — use the `osx-arm64` build.

### Linux

#### Sound files do not play

**Symptoms:** the Sound Browser preview does not play, or BIF sounds show the "play" animation but produce no sound. HAK sounds may work while BIF sounds fail. Log shows: `can't play WAVE-file format 0x0011 which is not PCM or FLOAT encoded`.

**Cause:** Neverwinter Nights uses IMA ADPCM (format `0x0011`) for many sound files. The default Linux audio player `aplay` supports only PCM and FLOAT.

**Solution:** install `ffplay` (part of FFmpeg):

```bash
# Ubuntu/Debian
sudo apt install ffmpeg

# Fedora
sudo dnf install ffmpeg

# Arch Linux
sudo pacman -S ffmpeg
```

Restart Parley after installation. Check the logs for `LinuxAudioPlayer: Using ffplay` to confirm.

**Player preference:** Parley picks ffplay > paplay > aplay. ffplay handles every NWN audio format, including IMA ADPCM.

---

## Log locations

See [How to Capture Logs](How-to-Capture-Logs) for log locations and export steps.

---

## Getting help

- [GitHub Issues](https://github.com/LordOfMyatar/Radoub/issues) — bug reports
- [GitHub Discussions](https://github.com/LordOfMyatar/Radoub/discussions) — questions

---

*Page freshness: 2026-05-24*

[Home](Home) | [Index](Index)
