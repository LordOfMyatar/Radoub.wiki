# Getting started

Download, install, and configure Parley.

---

## Installation

### Download

Parley ships with the Radoub package. Download from [GitHub Releases](https://github.com/LordOfMyatar/Radoub/releases).

Run Parley from the Radoub folder or launch through Trebuchet.

### Windows SmartScreen warning

On first launch, Windows may show a blue "Windows protected your PC" warning. The warning is expected for unsigned alpha software.

To proceed:

1. Click **More info**.
2. Click **Run anyway**.

The warning appears because Parley is not code-signed. Code signing is planned.

### From source

```bash
git clone https://github.com/LordOfMyatar/Radoub.git
cd Radoub/Parley
dotnet build Parley.sln -c Release
dotnet run --project Parley/Parley.csproj
```

Requires the [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0).

---

## First launch

1. Open **Settings** from the menu bar.
2. Configure resource paths (below).
3. Customize the UI (optional).

---

## Configuration

### Resource paths

Set paths in **Settings → Resource Paths**:

<img src="images/SettingsUI_Resources.png" alt="Settings - Resource Paths" width="60%">

| Setting | Purpose | Default location |
|---------|---------|------------------|
| Module Directory | Script and sound browsing | `~/Documents/Neverwinter Nights/modules` |
| Base Game Installation | Base-game resources | Auto-detected |
| External Editor | Script editing | None |

**Platform-specific module paths:**

- Windows: `~\Documents\Neverwinter Nights\modules`
- Linux: `~/.local/share/Neverwinter Nights/modules`
- macOS: `~/Library/Application Support/Neverwinter Nights/modules`

### TLK language

For dialogs that use Talk Table (StrRef) strings:

<img src="images/SettingsUI_TlkLanguage.png" alt="Settings - TLK Language" width="60%">

1. Open **Settings → Resource Paths → TLK Language Settings**.
2. Pick a language (English, German, French, Spanish, Italian, Polish).
3. Optionally enable the female text variant.
4. Reload the dialog to apply.

### UI customization

In **Settings → UI Settings**:

<img src="images/SettingsUI_UISettings.png" alt="Settings - UI" width="60%">

- **Theme** — Standard, Dark, or accessibility themes
- **Font Size** — adjust for readability
- **Font Family** — override the theme default
- **Scrollbar Behavior** — always visible or auto-hide
- **NPC Coloring** — color-code speakers in multi-NPC dialogs

### Auto-save

In **Settings → Auto-Save**:

<img src="images/SettingsUI_AutoSave.png" alt="Settings - Auto-Save" width="60%">

- Toggle automatic saving
- Set the interval in minutes
- The status bar shows the last save time

---

## Next steps

- [Editing Dialogs](Parley-Editing-Dialogs) — create and edit conversations
- [Keyboard Shortcuts](Parley-Keyboard-Shortcuts) — quick reference
- [Settings](Parley-Settings) — all configuration options

---

*Page freshness: 2026-05-24*

[Home](Home) | [Index](Index)
