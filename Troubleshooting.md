# Troubleshooting

Common issues and solutions.

---

## Known Issues & Bugs

For the current list of known issues and bugs, see:
- [Open bugs](https://github.com/LordOfMyatar/Radoub/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
- [All open issues](https://github.com/LordOfMyatar/Radoub/issues?q=is%3Aissue+is%3Aopen)

---

## Reporting Issues

See [Support Scope](Support-Scope) for how to report issues and [How to Capture Logs](How-to-Capture-Logs) for log file locations.

---

## Common Issues

### File Won't Open

**Symptoms**: Error message or crash when opening `.dlg` file.

**Solutions**:
- Verify file isn't corrupted (try in Aurora Toolset)
- Check file isn't read-only
- Check filename length (max 16 chars for Aurora)

### Changes Not Saving

**Symptoms**: Edits disappear after closing.

**Solutions**:
- Check for duplicate parameter keys (blocks save)
- Verify write permissions on file
- Check status bar for save errors

### Undo Not Working

**Symptoms**: Ctrl+Z does nothing or requires multiple presses.

**Solution**: Fixed in v0.1.39. Update to latest version.

---

## Plugin Issues

### Plugin Not Loading

1. Check folder structure: `~/Parley/Plugins/name/plugin.json`
2. Verify Python 3.10+ installed
3. Check plugin logs: `~/Parley/Logs/Session_*/Plugin_*.log`

### FlowView Not Working

FlowView is now a native Avalonia implementation (no longer a plugin). If FlowView isn't displaying:

1. Ensure FlowView is enabled: View menu → FlowView
2. Try SafeMode to reset FlowView state: `Parley --safemode`
3. Check that a dialog file is open

### Plugin Crashes Repeatedly

- Auto-disabled after 3 crashes
- Check logs for error details
- Use SafeMode to reset plugin data: `Parley --safemode`
- Or manually delete `~/Radoub/Parley/PluginSettings.json`

---

## SafeMode Recovery

SafeMode resets visual settings to defaults when themes or fonts cause the UI to become unusable.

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

### What SafeMode Resets

**All Tools**:
- Theme: Reset to Light
- Fonts: Reset to system defaults (14pt)

**Parley Additional**:
- FlowView: Disabled
- Parameter cache: Cleared
- Plugin data: Reset
- Optional: Clear scrap (deleted nodes history)

### When to Use SafeMode

- UI is unreadable due to theme/font issues
- App crashes on startup after changing settings
- Plugin-related crashes

### After SafeMode

Settings are saved, so your visual settings will remain at defaults until you change them again in the Settings window.

---

## Performance Issues

### Slow Sound/Script Browser

BIF scanning is slow on large installs.

**Workarounds**:
- Uncheck "BIF archives" if not needed
- Use location override to narrow search

---

## Platform-Specific

### Windows

#### SmartScreen Warning

When first launching Parley or Manifest, Windows may display a "Windows protected your PC" warning. This is expected behavior for unsigned applications.

<img src="images/WindowsProtectedYourPC_a.png" alt="Windows SmartScreen Warning" width="50%">

**To run the application:**
1. Click **More info**
2. Click **Run anyway**

<img src="images/WindowsProtectedYourPC_b.png" alt="Windows SmartScreen Run Anyway" width="50%">

This warning appears because our applications are not yet code-signed. Code signing is planned for a future release.

### macOS

- **"Cannot be opened"**: System Preferences → Security → Allow
- **Apple Silicon**: Use `osx-arm64` build

### Linux

#### Sound Files Not Playing

**Symptoms**: Sound preview in Sound Browser doesn't play audio, or BIF sounds show "play" animation but produce no sound. HAK sounds may work while BIF sounds fail. Log shows: `can't play WAVE-file format 0x0011 which is not PCM or FLOAT encoded`

**Cause**: Neverwinter Nights uses IMA ADPCM audio format (0x0011) for many sound files. The default Linux audio player `aplay` only supports PCM and FLOAT formats.

**Solution**: Install `ffplay` (part of FFmpeg):

```bash
# Ubuntu/Debian
sudo apt install ffmpeg

# Fedora
sudo dnf install ffmpeg

# Arch Linux
sudo pacman -S ffmpeg
```

Restart Parley after installation. Check logs for `LinuxAudioPlayer: Using ffplay` to confirm.

**Player Preference**: Parley selects players in order: ffplay → paplay → aplay. ffplay supports all NWN audio formats including IMA ADPCM.

---

## Log Locations

See [How to Capture Logs](How-to-Capture-Logs) for log file locations and how to export them.

---

## Getting Help

- [GitHub Issues](https://github.com/LordOfMyatar/Radoub/issues) - Bug reports
- [GitHub Discussions](https://github.com/LordOfMyatar/Radoub/discussions) - Questions

---

[Home](Home) | [Index](Index)
