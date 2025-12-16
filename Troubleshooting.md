# Troubleshooting

Common issues and solutions.

---

## Known Issues & Bugs

For the current list of known issues and bugs, see:
- [Open bugs](https://github.com/LordOfMyatar/Radoub/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
- [All open issues](https://github.com/LordOfMyatar/Radoub/issues?q=is%3Aissue+is%3Aopen)

---

## Reporting Issues

<img src="images/Menu_ExportLogs.png" alt="Export Logs Menu" width="60%">

1. **Enable Debug Logging**: Settings → Logging → Set to DEBUG
2. **Reproduce the issue**
3. **Export logs**: File → Export Logs
4. **Report**: [GitHub Issues](https://github.com/LordOfMyatar/Radoub/issues)

Include:
- Steps to reproduce
- Screenshots if applicable
- Log files
- Platform (Windows/Linux/macOS)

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

### Flowchart Not Displaying

The Flowchart View plugin currently only works on Windows. A native cross-platform implementation is planned (see [Epic #325](https://github.com/LordOfMyatar/Radoub/issues/325)).

### Plugin Crashes Repeatedly

- Auto-disabled after 3 crashes
- Check logs for error details
- Delete `~/Parley/PluginSettings.json` to reset all plugins

---

## Performance Issues

### Slow Tree Operations

Large dialogs (30+ nodes) may lag during operations.

**Workarounds**:
- Collapse unused branches
- Split very large dialogs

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

- **Missing libraries**: Install `libice6`, `libsm6`, `libx11-6`
- **Flowchart plugin**: Not supported (use upcoming native version)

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

| Platform | Path |
|----------|------|
| Windows | `%USERPROFILE%\Parley\Logs\` |
| Linux | `~/Parley/Logs/` |
| macOS | `~/Parley/Logs/` |

Logs organized by session: `Session_YYYYMMDD_HHMMSS/`

---

## Getting Help

- [GitHub Issues](https://github.com/LordOfMyatar/Radoub/issues) - Bug reports
- [GitHub Discussions](https://github.com/LordOfMyatar/Radoub/discussions) - Questions

---

[Home](Home) | [Index](Index)
