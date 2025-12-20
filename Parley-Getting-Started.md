# Getting Started

Download, install, and configure Parley.

---

## Installation

### Binary Releases (Recommended)

Download from [GitHub Releases](https://github.com/LordOfMyatar/Radoub/releases).

**Self-Contained Builds** (No .NET required):

| Platform | File | Instructions |
|----------|------|--------------|
| Windows | `Parley-win-x64.zip` | Extract and run `Parley.exe` |
| macOS | `Parley-osx-arm64.zip` | Extract, open `Parley.app`. First launch: System Preferences → Security → Allow |
| Linux | `Parley-linux-x64.tar.gz` | Extract, `chmod +x Parley`, run `./Parley` |

**Framework-Dependent Builds** (Smaller, requires [.NET 9 Runtime](https://dotnet.microsoft.com/download/dotnet/9.0)):

Files with `-fd` suffix: `Parley-win-x64-fd.zip`, etc.

### Windows SmartScreen Warning

On first launch, Windows may show a blue "Windows protected your PC" warning. This is expected for unsigned alpha software.

**To proceed:**
1. Click **"More info"**
2. Click **"Run anyway"**

This warning appears because Parley is not code-signed. Code signing is planned for future releases.

### From Source

```bash
git clone https://github.com/LordOfMyatar/Radoub.git
cd Radoub/Parley
dotnet build Parley.sln -c Release
dotnet run --project Parley/Parley.csproj
```

Requires [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0).

---

## First Launch

1. Open **Settings** → **Preferences** (or `Ctrl+,`)
2. Configure resource paths (see below)
3. Customize UI (optional)

---

## Configuration

### Resource Paths

Configure paths in **Settings → Resource Paths**:

<img src="images/SettingsUI_Resources.png" alt="Settings - Resource Paths" width="60%">

| Setting | Purpose | Default Location |
|---------|---------|------------------|
| Module Directory | Script/sound browsing | `~/Documents/Neverwinter Nights/modules` |
| Base Game Installation | Base game resources | Auto-detected |
| External Editor | Script editing | None |

**Platform-specific module paths:**
- Windows: `~\Documents\Neverwinter Nights\modules`
- Linux: `~/.local/share/Neverwinter Nights/modules`
- macOS: `~/Library/Application Support/Neverwinter Nights/modules`

### TLK Language

For dialogs using Talk Table (StrRef) strings:

<img src="images/SettingsUI_TlkLanguage.png" alt="Settings - TLK Language" width="60%">

1. **Settings → Resource Paths → TLK Language Settings**
2. Select language (English, German, French, Spanish, Italian, Polish)
3. Optionally enable female text variant
4. Change takes effect on dialog reload

### UI Customization

In **Settings → UI Settings**:

<img src="images/SettingsUI_UISettings.png" alt="Settings - UI" width="60%">

- **Theme**: Standard, Dark, or accessibility themes
- **Font Size**: Adjust for readability
- **Font Family**: Override theme default
- **Scrollbar Behavior**: Always visible or auto-hide
- **NPC Coloring**: Color-code speakers in multi-NPC dialogs

### Auto-Save

In **Settings → Auto-Save**:

<img src="images/SettingsUI_AutoSave.png" alt="Settings - Auto-Save" width="60%">

- Enable/disable automatic saving
- Set interval (minutes)
- Status bar shows last save time

---

## Next Steps

- [Editing Dialogs](Parley-Editing-Dialogs) - Create and edit conversations
- [Keyboard Shortcuts](Parley-Keyboard-Shortcuts) - Quick reference
- [Settings](Parley-Settings) - All configuration options

---

[Home](Home) | [Index](Index)
