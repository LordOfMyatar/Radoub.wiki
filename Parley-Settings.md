# Settings

All Parley configuration options.

Open: **Settings → Preferences** or `Ctrl+,`

---

## Resource Paths

Configure game and module directories.

<img src="images/SettingsUI_Resources.png" alt="Settings - Resources" width="60%">

| Setting | Purpose |
|---------|---------|
| Module Directory | Script/sound browser default location |
| Base Game Installation | Base game resources, TLK file |
| External Editor | Program for editing scripts |

### TLK Language

<img src="images/SettingsUI_TlkLanguage.png" alt="Settings - TLK Language" width="60%">

| Setting | Purpose |
|---------|---------|
| Language | Display language for StrRef strings |
| Female variant | Use gendered text variant |

Supported: English, German, French, Spanish, Italian, Polish.

---

## UI Settings

Customize appearance.

<img src="images/SettingsUI_UISettings.png" alt="Settings - UI" width="60%">

| Setting | Options |
|---------|---------|
| Theme | Standard, Dark, accessibility variants |
| Font Size | Adjust text size |
| Font Family | Override theme default |
| Scrollbar Behavior | Always visible / Auto-hide |
| NPC Speaker Coloring | Enable/disable color coding |
| Spell Check | Enable/disable spell checking |

### Spell Check

| Setting | Default | Description |
|---------|---------|-------------|
| Enable spell checking | On | Underlines misspelled words in Text and Comments fields |

Right-click misspelled words for suggestions, ignore, or add to dictionary.

**Note**: Currently English (US) only. Additional languages planned for future release.

See [Spell Check](Parley-Spell-Check) for full documentation.

### Themes

<img src="images/SettingsUI_Themes.png" alt="Settings - Themes" width="60%">

See [Themes](Parley-Themes) for available themes.

---

## Auto-Save

<img src="images/SettingsUI_AutoSave.png" alt="Settings - Auto-Save" width="60%">

| Setting | Description |
|---------|-------------|
| Enable | Toggle automatic saving |
| Interval | Minutes between saves |

Status bar shows last save time.

---

## Parameters

Script parameter system configuration.

<img src="images/SettingsUI_Parameters.png" alt="Settings - Parameters" width="60%">

| Setting | Description |
|---------|-------------|
| Cache location | Where parameter data is stored |
| Auto-scan | Scan scripts for parameters automatically |

---

## Logging

Debug and troubleshooting options.

<img src="images/SettingsUI_Logging.png" alt="Settings - Logging" width="60%">

| Setting | Description |
|---------|-------------|
| Log Level | TRACE, DEBUG, INFO, WARN, ERROR |
| Log Location | Where logs are written |

**Log Levels:**
- **ERROR**: Only errors
- **WARN**: Warnings and errors
- **INFO**: Normal operation (default)
- **DEBUG**: Detailed operation info
- **TRACE**: Maximum detail (verbose)

See [Troubleshooting](Troubleshooting) for using logs.

---

## Plugins

Manage Python-based plugins.

<img src="images/SettingsUI_Plugins.png" alt="Settings - Plugins" width="60%">

| Action | Description |
|--------|-------------|
| Enable/Disable | Toggle plugins on/off |
| Refresh | Rescan plugin directory |

See [Using Plugins](Using-Plugins) for details.

---

## See Also

- [Getting Started](Parley-Getting-Started) - Initial configuration
- [Spell Check](Parley-Spell-Check) - Dictionary and custom words
- [Themes](Parley-Themes) - Available themes
- [Troubleshooting](Troubleshooting) - Log analysis

---

[Home](Home) | [Index](Index)
