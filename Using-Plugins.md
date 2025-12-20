# Using Plugins

Install and manage Parley plugins.

---

## What Are Plugins?

Plugins extend Parley without modifying core code:

- Spell checking and grammar tools
- Dialog analysis and statistics
- Custom visualization tools
- Integration with external tools

> **Note**: [Flowchart View](Parley-Flowchart-View) is now a built-in native feature (View → Flowchart or F5) and no longer requires a plugin.

**Safety features:**
- Run as separate processes (isolated)
- Crashes don't affect Parley
- Auto-disabled after 3 crashes

---

## Plugin Location

| Platform | Path |
|----------|------|
| Windows | `%USERPROFILE%\Parley\Plugins\` |
| Linux | `~/Parley/Plugins/` |
| macOS | `~/Parley/Plugins/` |

---

## Installing Plugins

1. **Download** plugin ZIP
2. **Extract** to your Parley folder (`~/Parley/`)
3. **Restart** Parley to discover plugin
4. **Enable** in Settings → Plugins
5. **Restart** again to start plugin

Two restarts required: discover, then start.

### Folder Structure

After installation:
```
~/Parley/
├── Plugins/
│   └── plugin-name/
│       ├── plugin.json
│       └── plugin.py
└── Python/
    └── parley_plugin/
```

---

## Managing Plugins

### Enable/Disable

1. Open **Settings → Plugins**
2. Toggle plugin switch
3. Restart Parley

### View Plugin Info

Settings → Plugins shows:
- Name and version
- Author
- Description

### Check Logs

Plugin logs: `~/Parley/Logs/Session_*/Plugin_*.log`

### Uninstall

1. Disable in Settings
2. Delete folder from `~/Parley/Plugins/`
3. Restart Parley

---

## Available Plugins

No third-party plugins are currently published. Check [GitHub Releases](https://github.com/LordOfMyatar/Radoub/releases) for future plugin announcements.

> **Legacy Note**: Flowchart View was originally a plugin but is now a native feature as of v0.1.53. See [Flowchart View](Parley-Flowchart-View) for details.

---

## Troubleshooting

### Plugin Not Appearing

- Check folder structure: `~/Parley/Plugins/plugin-name/plugin.json`
- Click "Refresh Plugin List" in Settings
- Restart Parley

### Plugin Crashes

- Check requirements (Python 3.10+)
- Review plugin logs
- Auto-disabled after 3 crashes

### Parley Won't Start

1. Delete `~/Parley/PluginSettings.json`
2. Restart Parley (all plugins disabled)
3. Re-enable one at a time

---

## Safety

**Alpha Status**: Trust only plugins from [Radoub GitHub](https://github.com/LordOfMyatar/Radoub).

**Current Capabilities:**
- Separate Python processes
- gRPC communication with Parley
- Can query dialog data
- All output logged

**Report Issues:**
- Malicious behavior: [GitHub Issues](https://github.com/LordOfMyatar/Radoub/issues)
- Plugin bugs: Contact plugin author

---

## See Also

- [Flowchart View](Parley-Flowchart-View) - Built-in visualization (all platforms)
- [Plugin Development](Parley-Plugin-Development) - Create your own plugins
- [Settings](Parley-Settings) - Plugin management
- [Troubleshooting](Troubleshooting) - General issues

---

[Home](Home) | [Index](Index)
