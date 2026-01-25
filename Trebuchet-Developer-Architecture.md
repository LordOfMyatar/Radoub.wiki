# Trebuchet Developer Architecture

Technical documentation for Trebuchet (Radoub Launcher) development.

---

## Overview

Trebuchet is the central hub for the Radoub toolset. It provides tool launching, module management, and shared settings configuration.

**Status**: Alpha (active development)
**Current Version**: 1.4.0-alpha
**Dependencies**: Radoub.Formats, Radoub.UI

---

## Project Structure

```
Trebuchet/
├── CHANGELOG.md
├── CLAUDE.md (tool-specific guidance)
├── Trebuchet/
│   ├── Trebuchet.csproj
│   ├── App.axaml(.cs)
│   ├── Program.cs
│   ├── Views/
│   │   ├── MainWindow.axaml(.cs)
│   │   ├── SettingsWindow.axaml(.cs)
│   │   ├── ModuleEditorWindow.axaml(.cs)
│   │   └── ThemeEditorWindow.axaml(.cs)
│   ├── ViewModels/
│   │   ├── MainWindowViewModel.cs
│   │   ├── ModuleEditorViewModel.cs
│   │   ├── SettingsWindowViewModel.cs
│   │   └── ThemeEditorViewModel.cs
│   ├── Services/
│   │   ├── CommandLineService.cs
│   │   ├── SettingsService.cs
│   │   ├── ToolLauncherService.cs
│   │   ├── ToolRecentFilesService.cs
│   │   ├── GameLauncherService.cs
│   │   └── UpdateService.cs
│   ├── Controls/
│   │   └── ToolCardControl.axaml(.cs)
│   └── Themes/
│       ├── dark.json
│       └── light.json
└── Trebuchet.Tests/ (planned)
```

---

## Architecture

```mermaid
graph TB
    subgraph UI["UI Layer"]
        MW[MainWindow.axaml.cs]
        MEW[ModuleEditorWindow.axaml.cs]
        SW[SettingsWindow.axaml.cs]
        TC[ToolCardControl.axaml.cs]
    end

    subgraph ViewModels["ViewModel Layer"]
        MWVM[MainWindowViewModel]
        MEVM[ModuleEditorViewModel]
        SWVM[SettingsWindowViewModel]
    end

    subgraph Services["Service Layer"]
        TLS[ToolLauncherService]
        TRFS[ToolRecentFilesService]
        GLS[GameLauncherService]
        SS[SettingsService]
        CLS[CommandLineService]
    end

    subgraph Formats["Radoub.Formats"]
        IR[IfoReader]
        IW[IfoWriter]
        EW[ErfWriter]
        RS[RadoubSettings]
    end

    MW --> MWVM
    MW --> TC
    MEW --> MEVM
    SW --> SWVM
    TC --> TLS
    TC --> TRFS
    MWVM --> TLS
    MWVM --> GLS
    MEVM --> IR
    MEVM --> IW
    MEVM --> EW
    SW --> SS
    TLS --> RS
```

---

## Services

| Service | Purpose |
|---------|---------|
| **ToolLauncherService** | Discovers and launches Radoub tools |
| **ToolRecentFilesService** | Reads tool MRU lists from settings |
| **GameLauncherService** | Launches NWN:EE for testing |
| **SettingsService** | Application settings persistence |
| **CommandLineService** | Command-line argument parsing |

### ToolLauncherService

Discovers and launches Radoub tools with multi-path resolution:

```csharp
var launcher = ToolLauncherService.Instance;
var tools = launcher.Tools;  // All tools with availability status
launcher.LaunchTool("Parley");  // Launch by name
launcher.LaunchTool(tool, "--file myfile.dlg");  // With arguments
```

**Discovery Order**:
1. `RadoubSettings.Instance.[ToolName]Path` (auto-registered when tools run)
2. Same directory as Trebuchet
3. Common installation paths

### ToolRecentFilesService

Reads recent files from each tool's settings JSON:

```csharp
var recentFiles = ToolRecentFilesService.GetRecentFiles("Parley");
// Returns list of file paths from ParleySettings.json
```

Supports PathHelper `~` expansion for Parley's contracted paths.

### GameLauncherService

Launches NWN:EE with module for testing:

```csharp
GameLauncherService.LaunchTest(modulePath);  // +TestNewModule
GameLauncherService.LaunchLoad(modulePath);  // +LoadNewModule
```

### SettingsService

Singleton service persisting to `~/Radoub/Trebuchet/TrebuchetSettings.json`:

```csharp
var settings = SettingsService.Instance;
settings.FontSize = 14;
settings.ThemeId = "dark";
```

**Tracked Settings**:
- Window position, size, maximized state
- Font size and family
- Theme ID
- Recent modules list

---

## ViewModels

### MainWindowViewModel

Main window state and tool card data:

| Property | Type | Purpose |
|----------|------|---------|
| `Tools` | `ObservableCollection<ToolInfo>` | Available tools with status |
| `RecentModules` | `ObservableCollection<string>` | Recent module paths |
| `CanEditModule` | `bool` | Module edit button enabled state |

### ModuleEditorViewModel

Module info editing state:

| Property | Type | Purpose |
|----------|------|---------|
| `IfoFile` | `IfoFile` | Current module info |
| `IsReadOnly` | `bool` | True for packed modules |
| `HasUnsavedChanges` | `bool` | Dirty flag |
| `Areas` | `ObservableCollection<string>` | Available areas for start location |
| `HakFiles` | `ObservableCollection<string>` | HAK file list |
| `Variables` | `ObservableCollection<VarTableEntry>` | Module variables |

---

## Module Editor

### Data Flow: Load Module

```mermaid
sequenceDiagram
    participant User
    participant MEW as ModuleEditorWindow
    participant MEVM as ModuleEditorViewModel
    participant IR as IfoReader

    User->>MEW: Open Module
    MEW->>MEW: Check for unpacked directory
    alt Unpacked exists
        MEW->>IR: IfoReader.Read(directory/module.ifo)
        MEW->>MEVM: IsReadOnly = false
    else Packed only
        MEW->>MEW: ErfReader.Read(module.mod)
        MEW->>IR: IfoReader.Read(ifo bytes)
        MEW->>MEVM: IsReadOnly = true
    end
    IR-->>MEVM: IfoFile
    MEVM->>MEVM: Populate all tabs
```

### Data Flow: Save Module

```mermaid
sequenceDiagram
    participant User
    participant MEVM as ModuleEditorViewModel
    participant IW as IfoWriter
    participant EW as ErfWriter

    User->>MEVM: Save
    MEVM->>MEVM: UpdateIfoFromUI()
    MEVM->>IW: IfoWriter.Write(ifoFile)
    IW-->>MEVM: byte[] ifoData
    alt Unpacked
        MEVM->>MEVM: File.WriteAllBytes(module.ifo)
    else Packed
        MEVM->>EW: ErfWriter.Update(mod, ifoData)
        EW->>EW: Create backup
        EW-->>MEVM: Updated MOD
    end
```

### Unpack/Build Flow

```mermaid
sequenceDiagram
    participant User
    participant MEVM as ModuleEditorViewModel
    participant ER as ErfReader
    participant EW as ErfWriter

    User->>MEVM: Unpack
    MEVM->>ER: ErfReader.Read(module.mod)
    ER-->>MEVM: List<ResourceEntry>
    loop Each resource
        MEVM->>MEVM: Write to directory
    end
    MEVM->>MEVM: Reload as editable

    User->>MEVM: Build
    MEVM->>MEVM: Glob directory for resources
    MEVM->>EW: ErfWriter.Write(resources)
    EW->>EW: Create timestamped backup
    EW-->>MEVM: byte[] modData
    MEVM->>MEVM: File.WriteAllBytes(module.mod)
```

---

## Shared Dependencies

### Radoub.Formats

| Component | Usage |
|-----------|-------|
| `IfoReader` / `IfoWriter` | Read/write module.ifo |
| `ErfReader` / `ErfWriter` | Read/write MOD files |
| `RadoubSettings` | Shared game path configuration |
| `UnifiedLogger` | Session-based logging |
| `VarTableHelper` | Module variable handling |

### Radoub.UI

| Component | Usage |
|-----------|-------|
| `ThemeManager` | Theme loading and switching |
| `SafeModeService` | Visual reset functionality |
| `ModuleBrowserWindow` | Custom module file browser |
| `ScriptBrowserWindow` | Script selection for IFO |

---

## Theme System

Uses `Radoub.UI.ThemeManager` for consistent theming:

- Theme files in `Themes/` folder
- On startup, copies bundled themes to `~/Radoub/Themes/`
- Shared themes accessible by all Radoub tools
- Theme ID format: `org.radoub.theme.{name}`

---

## Related Documentation

- [Radoub.Formats](Radoub-Formats) - IFO, ERF parsers
- [Radoub.UI](Radoub-UI-Developer) - Shared UI components
- [Parley-Developer-Architecture](Parley-Developer-Architecture) - Similar tool architecture

---

*Page freshness: 2026-01-24*
