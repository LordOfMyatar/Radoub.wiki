# Trebuchet Developer Architecture

Technical documentation for Trebuchet (Radoub Launcher) development.

---

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Architecture](#architecture)
- [Main Window Layout](#main-window-layout)
- [Services](#services)
- [ViewModels](#viewmodels)
- [Embedded Panels](#embedded-panels)
- [Data Flows](#data-flows)
- [Shared Dependencies](#shared-dependencies)
- [Theme System](#theme-system)
- [Testing](#testing)
- [Related Documentation](#related-documentation)

---

## Overview

[TOC](#table-of-contents)

Trebuchet is the central hub for the Radoub toolset. It provides tool launching, module management, faction editing, game launching, and shared settings configuration.

| | |
|---|---|
| **Status** | Alpha (active development) |
| **Current Version** | 1.25.0-alpha |
| **Namespace** | `RadoubLauncher` |
| **Dependencies** | Radoub.Formats, Radoub.UI |

---

## Project Structure

[TOC](#table-of-contents)

```
Trebuchet/
├── CHANGELOG.md
├── CLAUDE.md
├── NonPublic/                          # Research docs, not published
├── Trebuchet/
│   ├── Trebuchet.csproj
│   ├── App.axaml(.cs)
│   ├── Program.cs
│   ├── Controls/
│   │   ├── ModuleEditorPanel.axaml(.cs)      # IFO editor embedded panel
│   │   ├── FactionEditorPanel.axaml(.cs)     # Faction editor embedded panel
│   │   ├── LaunchTestPanel.axaml(.cs)        # Game launch & build status panel
│   │   ├── SidebarToolItemControl.axaml(.cs) # Tool card in sidebar
│   │   └── ToolCardControl.axaml(.cs)        # (legacy, retained for reference)
│   ├── Services/
│   │   ├── AreaScanService.cs              # Static: faction reference scanning in .git/.utc
│   │   ├── CommandLineService.cs
│   │   ├── ErfImportService.cs             # ERF/HAK/MOD resource extraction (#2016)
│   │   ├── GameLauncherService.cs
│   │   ├── ModuleFileLockService.cs        # Static: .mod file lock detection
│   │   ├── PaletteCacheWarmupService.cs   # Pre-warms shared item palette cache (#1633)
│   │   ├── ScriptCompilerService.cs
│   │   ├── SettingsService.cs
│   │   ├── ToolLauncherService.cs
│   │   ├── ToolRecentFilesService.cs
│   │   └── UpdateService.cs
│   ├── ViewModels/
│   │   ├── MainWindowViewModel.cs            # Core: tools, sidebar, tab state
│   │   ├── MainWindowViewModel.Build.cs      # Module build/pack logic
│   │   ├── MainWindowViewModel.DefaultBic.cs # Default character config
│   │   ├── MainWindowViewModel.GameLaunch.cs # NWN:EE launch commands
│   │   ├── MainWindowViewModel.Modules.cs    # Module open/recent/unpack
│   │   ├── ModuleEditorViewModel.cs          # IFO editing core
│   │   ├── ModuleEditorViewModel.Changes.cs  # Dirty tracking
│   │   ├── ModuleEditorViewModel.Collections.cs # HAKs, areas collections
│   │   ├── ModuleEditorViewModel.Loading.cs  # IFO load from file/mod
│   │   ├── ModuleEditorViewModel.Persistence.cs # IFO save
│   │   ├── ModuleEditorViewModel.Scripts.cs  # Script field bindings
│   │   ├── ModuleEditorViewModel.Sync.cs     # UI ↔ model sync
│   │   ├── ModuleEditorViewModel.Version.cs  # Version/expansion fields
│   │   ├── VariableViewModel.cs              # Single variable row
│   │   ├── ErfImportViewModel.cs             # ERF import wizard state (#2016)
│   │   ├── ErfResourceViewModel.cs           # Single ERF resource row
│   │   ├── FactionEditorViewModel.cs
│   │   ├── SettingsWindowViewModel.cs
│   │   └── ThemeEditorViewModel.cs
│   ├── Views/
│   │   ├── MainWindow.axaml(.cs)             # Sidebar + workspace tabs layout
│   │   ├── SettingsWindow.axaml(.cs)
│   │   ├── ThemeEditorWindow.axaml(.cs)
│   │   ├── AddFactionDialog.axaml(.cs)
│   │   ├── AlertDialog.axaml(.cs)            # Simple modal notification dialog
│   │   ├── ConfirmDialog.axaml(.cs)
│   │   └── ErfImportWindow.axaml(.cs)       # ERF import wizard (#2016)
│   ├── Themes/
│   │   ├── light.json
│   │   └── dark.json
│   └── Assets/
├── Trebuchet.Tests/                    # Unit tests
└── (Radoub.IntegrationTests/Trebuchet/) # FlaUI UI tests (13 tests, in root project)
```

---

## Architecture

[TOC](#table-of-contents)

```mermaid
graph TB
    subgraph UI["UI Layer"]
        MW[MainWindow]
        MEP[ModuleEditorPanel]
        FEP[FactionEditorPanel]
        LTP[LaunchTestPanel]
        STI[SidebarToolItemControl]
        SW[SettingsWindow]
    end

    subgraph ViewModels["ViewModel Layer"]
        MWVM[MainWindowViewModel<br/>5 partial files]
        MEVM[ModuleEditorViewModel<br/>9 files]
        FEVM[FactionEditorViewModel]
        SWVM[SettingsWindowViewModel]
    end

    subgraph Services["Service Layer"]
        TLS[ToolLauncherService]
        TRFS[ToolRecentFilesService]
        GLS[GameLauncherService]
        SCS[ScriptCompilerService]
        SS[SettingsService]
        CLS[CommandLineService]
        US[UpdateService]
        ASS[AreaScanService]
        MFLS[ModuleFileLockService]
    end

    subgraph Formats["Radoub.Formats"]
        IR[IfoReader]
        IW[IfoWriter]
        FR[FacReader]
        FW[FacWriter]
        EW[ErfWriter]
        RS[RadoubSettings]
    end

    MW --> MWVM
    MW --> MEP
    MW --> FEP
    MW --> LTP
    MW --> STI
    MEP --> MEVM
    FEP --> FEVM
    LTP --> MWVM
    STI --> TLS
    STI --> TRFS
    SW --> SWVM

    MWVM --> TLS
    MWVM --> GLS
    MWVM --> SCS
    MEVM --> IR
    MEVM --> IW
    MEVM --> EW
    FEVM --> FR
    FEVM --> FW
    FEVM --> ASS
    SWVM --> SS
    TLS --> RS
    MWVM --> MFLS
```

---

## Main Window Layout

[TOC](#table-of-contents)

The main window uses a sidebar + workspace tab design (Epic #1160, Sprints 1-4):

```
┌──────────────────────────────────────────────────────────┐
│ Title Bar: "Trebuchet - ModuleName [Tab]"                │
├──────────────────────────────────────────────────────────┤
│ Toolbar: Module name | Open | Save Module | Test Module  │
│          [Build Warning ⚠] | Settings | About            │
├──────────┬───────────────────────────────────────────────┤
│ SIDEBAR  │ WorkspaceTabs (TabControl)                    │
│ (resiz.) │ ┌────────┬──────────┬────────────┬─────────────┐│
│          │ │ Module │ Factions │ Build&Test │ Marlinspike ││
│ Tools    │ ├────────┴──────────┴────────────┴─────────────┤│
│ ──────── │ │                                              ││
│ Parley   │ │  ModuleEditorPanel                           ││
│ Manifest │ │  FactionEditorPanel                          ││
│ QMaster  │ │  LaunchTestPanel                             ││
│ Fence    │ │  MarlinspikePanel                            ││
│          │ │                                  │          │
│ Recent   │ │                                  │          │
│ Modules  │ │                                  │          │
├──────────┴─┴──────────────────────────────────┴──────────┤
│ Status Bar: Module | Game | TLK | Build | Update | Ver   │
└──────────────────────────────────────────────────────────┘
```

**No menu bar** (#1987): Trebuchet uses a toolbar-only layout. The menu bar was removed; Export Logs moved to SettingsWindow.

Key behaviors:
- Sidebar is resizable via GridSplitter
- Workspace tabs only visible when a module is loaded
- Empty state shows welcome message with "Open Module..." button
- Dynamic window title: `Trebuchet - {ModuleName} [{TabName}]`
- Keyboard shortcuts: Ctrl+1/2/3/4 to switch tabs, Ctrl+Shift+F to focus Marlinspike search
- StatusBarControl with ModuleIndicator showing current module name (#1987)

---

## Services

[TOC](#table-of-contents)

| Service | Purpose |
|---------|---------|
| **ToolLauncherService** | Discovers and launches Radoub tools |
| **ToolRecentFilesService** | Reads tool MRU lists from settings |
| **GameLauncherService** | Launches NWN:EE for testing |
| **ScriptCompilerService** | NWScript compiler wrapper |
| **SettingsService** | Application settings persistence |
| **CommandLineService** | Command-line argument parsing |
| **UpdateService** | Checks for new Trebuchet versions |
| **AreaScanService** | Scans .git/.utc files for faction references; reindexes on faction deletion |
| **ModuleFileLockService** | Detects if .mod file is locked by another process |
| **PaletteCacheWarmupService** | Pre-warms shared item palette cache on startup (#1633) |
| **ErfImportService** | Selective resource extraction from ERF/HAK/MOD/SAV archives (#2016) |

### ErfImportService

Extracts selected resources from ERF archives into the module working directory.

**Key methods**:
- `DetectConflicts(entries, targetDir)` → `HashSet<string>` of ResRefs that already exist
- `ImportResourcesAsync(erfPath, entries, targetDir, overwrite, progress, ct)` → `ErfImportResult`

Uses `ErfReader.ExtractResource()` for on-demand extraction (no full file load). Tracks imported vs overwritten vs skipped counts separately. Each import/overwrite logged to session log.

**Result**: `ErfImportResult` with `ImportedCount`, `OverwrittenCount`, `SkippedCount`, `ErrorCount`, `Errors`.

### PaletteCacheWarmupService

Pre-warms the shared item palette cache (`~/Radoub/Cache/ItemPalette/`) from Trebuchet on startup so QM and Fence get instant cache hits.

**Lifecycle**:
1. `GameDataServiceInitialized` event → `OnGameDataServiceInitialized` → fire-and-forget `WarmBifCacheAsync`
2. `ModuleLoaded` event → `OnModuleLoaded` → fire-and-forget `WarmModuleHakCacheAsync` (cancels previous HAK warm)
3. `Window.Closing` → unwire both event handlers (named methods, not lambdas, to allow `-=`) → `CancelAll()` + dispose

**Cross-process coordination**: Uses `SharedPaletteCacheService` build lock sentinels (`.building` files with PID + timestamp). QM/Fence check locks before self-building — if Trebuchet holds a lock, they wait instead of scanning redundantly.

**Event handler discipline (#2034)**: All Trebuchet window-lifetime event subscriptions use named methods (not anonymous lambdas) so `OnWindowClosing` can unsubscribe by reference. Lambda closures capture `this` and prevent the window from being garbage-collected after close. The same pattern applies to `MainWindowViewModel.Cleanup()`, `FactionEditorPanel.OnPanelUnloaded`, and `LaunchTestPanel.OnPanelUnloaded`. `MarlinspikePanel._searchCts` is disposed before reassignment in the cancel-recreate pattern and on panel `Unloaded`.

**Dependencies**: `ISharedPaletteCacheService`, `HakPaletteScannerService`, `IGameDataService`, `ItemViewModelFactory`

### ToolLauncherService

Discovers and launches Radoub tools with multi-path resolution:

```csharp
var launcher = ToolLauncherService.Instance;
var tools = launcher.Tools;  // All tools with availability status
launcher.LaunchTool("Parley");
launcher.LaunchTool(tool, "--file myfile.dlg");
```

Discovery order:
1. `RadoubSettings.Instance.[ToolName]Path` (auto-registered when tools run)
2. Same directory as Trebuchet
3. Common installation paths

### GameLauncherService

Launches NWN:EE with module for testing:

```csharp
var launcher = new GameLauncherService();
await launcher.LaunchGameWithModule(modulePath, GameLaunchMode.Test);   // +TestNewModule
await launcher.LaunchGameWithModule(modulePath, GameLaunchMode.Load);   // +LoadNewModule
```

### ScriptCompilerService

Wraps `nwn_script_comp` from [neverwinter.nim](https://github.com/niv/neverwinter.nim) for compiling NWScript (`.nss`) files before module packing.

Key behaviors:
- Discovers compiler in `tools/` subfolder or same directory as Trebuchet
- Platform-aware: `nwn_script_comp.exe` (Windows), `nwn_script_comp_macos`, `nwn_script_comp_linux`
- Detects stale scripts where `.nss` source is newer than compiled `.ncs`
- Skips include/library scripts (no `void main` or `int StartingConditional` entry point)
- Writes timestamped build logs to `%TEMP%/Radoub/BuildLogs/`
- 30-second timeout per script compilation

### CommandLineService

Supports `--settings` flag (#2006): launches Trebuchet with the SettingsWindow open on startup. Used by tools that need to direct users to shared settings (e.g., theme or font changes now managed centrally by Trebuchet).

### SettingsService

Singleton persisting to `~/Radoub/Trebuchet/TrebuchetSettings.json`.

**Export Logs** (#1987): Moved from the (now-removed) menu bar to SettingsWindow. Zips session logs for support/debugging.

Tracked settings:
- Window position, size, maximized state
- Recent modules list
- Sidebar width

**Theme authority** (#2006): Trebuchet is the sole authority for theme and font settings. `SharedThemeId`, `SharedFontSize`, and `SharedFontFamily` are persisted in `RadoubSettings.json` (not per-tool settings). All tools read these values from `RadoubSettings` and apply them on window activation. The per-tool `UseSharedTheme` toggle has been removed; themes always come from Trebuchet.

**Backups section** (#1937): SettingsWindow exposes a Backups panel for managing search-and-replace backup retention. Controls `RadoubSettings.BackupRetentionDays` (1-90 day slider) and a "Delete All Backups" button. Cleanup runs at startup via `BackupCleanupService`.

### AreaScanService

Static service that scans module areas (.git files) and creature blueprints (.utc) for faction references. Used during faction deletion to reindex remaining references.

Key methods:
- `FindGitFiles(workingDirectory)` — Locates all .git files in module
- `ScanFactionReferences(workingDirectory)` — Returns `List<AreaFactionRefs>` with creature/encounter faction IDs
- `HasFactionReferences(workingDirectory, factionIndex)` — Boolean check if faction is used
- `ReindexFactions(workingDirectory, deletedIndex, parentFactionId)` — Reassigns creatures on deleted faction to parent, decrements higher IDs. Returns `ReindexResult` with statistics

**GFF field type safety**: Preserves WORD (ushort) vs DWORD (uint) field types during reindex to prevent silent write failures.

### ModuleFileLockService

Static service detecting Windows file sharing violations on .mod files:

```csharp
if (ModuleFileLockService.IsFileLocked(modPath))
    // Show AlertDialog warning about Aurora Toolset lock
```

Detects HResult `0x80070020` (sharing violation) and `0x80070021` (lock violation).

---

## ViewModels

[TOC](#table-of-contents)

### MainWindowViewModel (5 partial files)

Split by responsibility for maintainability:

| File | Responsibility |
|------|---------------|
| `MainWindowViewModel.cs` | Core: tool list, sidebar, tab selection, window title |
| `MainWindowViewModel.Build.cs` | Module build/pack, dirty flag detection, backup |
| `MainWindowViewModel.DefaultBic.cs` | Default character file configuration |
| `MainWindowViewModel.GameLaunch.cs` | NWN:EE launch commands (test, load, plain launch) |
| `MainWindowViewModel.Modules.cs` | Module open, recent modules, unpack |

Key properties:

| Property | Type | Purpose |
|----------|------|---------|
| `Tools` | `ObservableCollection<ToolInfo>` | Available tools with status badges |
| `RecentModules` | `ObservableCollection<string>` | Recent module paths (sidebar) |
| `SelectedTabIndex` | `int` | Active workspace tab (0=Module, 1=Factions, 2=Build&Test) |
| `IsModuleLoaded` | `bool` | Controls workspace tab visibility |
| `IsBuildWarningVisible` | `bool` | Stale module toolbar indicator |

### ModuleEditorViewModel (9 files)

Split by IFO editing concern:

| File | Responsibility |
|------|---------------|
| `ModuleEditorViewModel.cs` | Core properties, constructor |
| `ModuleEditorViewModel.Loading.cs` | Load IFO from file or packed .mod |
| `ModuleEditorViewModel.Persistence.cs` | Save IFO back to disk |
| `ModuleEditorViewModel.Changes.cs` | Dirty tracking, unsaved changes |
| `ModuleEditorViewModel.Collections.cs` | HAK list, area list management |
| `ModuleEditorViewModel.Scripts.cs` | 16+ script field bindings |
| `ModuleEditorViewModel.Sync.cs` | UI ↔ IfoFile model synchronization |
| `ModuleEditorViewModel.Version.cs` | Version, expansion, XP scale fields |
| `VariableViewModel.cs` | Extracted: single variable row in Variables tab |

### FactionEditorViewModel

Manages `repute.fac` editing with area-aware faction deletion:

| Property | Type | Purpose |
|----------|------|---------|
| `Factions` | `ObservableCollection<FactionInfo>` | Faction list |
| `ReputationMatrix` | `int[,]` | Faction-to-faction reputation grid |
| `SelectedFaction` | `FactionInfo` | Currently selected faction |
| `StatusText` | `string` | Reindex summary after faction removal |

`RemoveFaction()` calls `AreaScanService.ReindexFactions()` to reassign creatures/encounters referencing the deleted faction and decrement higher faction IDs across .git and .utc files.

---

## Embedded Panels

[TOC](#table-of-contents)

The workspace tabs each host an embedded UserControl (not a separate window):

| Panel | Location | ViewModel | Purpose |
|-------|----------|-----------|---------|
| **ModuleEditorPanel** | Controls/ | ModuleEditorViewModel | IFO metadata editor (8 sub-tabs) |
| **FactionEditorPanel** | Controls/ | FactionEditorViewModel | Faction relationship matrix |
| **LaunchTestPanel** | Controls/ | MainWindowViewModel | Game launch, DefaultBic, build status |
| **MarlinspikePanel** | Controls/ | MarlinspikePanelViewModel | Module-wide search & replace (#1933, rename mode #1926) |

All panels auto-load data when a module is opened. MarlinspikePanel defers service creation to first search — `EnsureServices()` creates `ItemResolutionService` (from shared Radoub.UI) with `GameDataService` for UTM item name resolution, then creates `ModuleSearchService` with a resolver lambda. Services are nulled on module change and recreated on next search. Dialog operations (script browser, TLK browser, file pickers) route through the parent window via `TopLevel.GetTopLevel(this)`.

**Rename dispatch (PR #2169)**: When "Include filename/ResRef" is on, Replace dispatches to `ResRefRenameOrchestrator` instead of `BatchReplaceService.ExecuteReplaceAsync`. Per-row tree selection (read via `SelectedItem.Tag`, not `DataContext` — see [Marlinspike-Developer-Architecture](Marlinspike-Developer-Architecture#rename-subsystem-pr-2169-issue-1926)) scopes which files get rewritten. Auto-suffix collision dialog (`Views/AutoSuffixCollisionDialog`) handles `_2`..`_99` filename collisions. Dispatch logic lives in `Services/RenameDispatchHelpers` (pure static helpers).

Save in the toolbar coordinates across panels: IFO save + faction save + module pack.

---

## Data Flows

[TOC](#table-of-contents)

### Load Module

```mermaid
sequenceDiagram
    participant User
    participant MW as MainWindow
    participant MWVM as MainWindowViewModel
    participant MEP as ModuleEditorPanel
    participant FEP as FactionEditorPanel
    participant IR as IfoReader
    participant FR as FacReader

    User->>MW: Open Module
    MW->>MWVM: OpenModuleCommand
    MWVM->>MWVM: Check for unpacked directory
    alt Unpacked exists
        MWVM->>IR: IfoReader.Read(directory/module.ifo)
        MWVM->>MWVM: IsReadOnly = false
    else Packed only
        MWVM->>MWVM: ErfReader.Read(module.mod)
        MWVM->>IR: IfoReader.Read(ifo bytes)
        MWVM->>MWVM: IsReadOnly = true
    end
    IR-->>MEP: IfoFile → ModuleEditorPanel
    MWVM->>FR: FacReader.Read(repute.fac)
    FR-->>FEP: FacFile → FactionEditorPanel
    MWVM->>MWVM: IsModuleLoaded = true
    MW->>MW: Show workspace tabs
```

### Save Module

```mermaid
sequenceDiagram
    participant User
    participant MW as MainWindow
    participant MWVM as MainWindowViewModel
    participant MEVM as ModuleEditorViewModel
    participant FEVM as FactionEditorViewModel
    participant IW as IfoWriter
    participant FW as FacWriter
    participant EW as ErfWriter

    User->>MW: Save Module (toolbar)
    MW->>MEVM: SaveIfo()
    MEVM->>MEVM: UpdateIfoFromUI()
    MEVM->>IW: IfoWriter.Write(ifoFile)
    IW-->>MEVM: Written to working dir
    MW->>FEVM: SaveFactions()
    FEVM->>FW: FacWriter.Write(facFile)
    FW-->>FEVM: Written to working dir
    MW->>MWVM: BuildModule()
    MWVM->>EW: ErfWriter.Write(resources)
    EW->>EW: Create timestamped backup
    EW-->>MWVM: module.mod updated
```

### Unpack/Build Flow

```mermaid
sequenceDiagram
    participant User
    participant MWVM as MainWindowViewModel
    participant ER as ErfReader
    participant EW as ErfWriter

    User->>MWVM: Unpack
    MWVM->>ER: ErfReader.Read(module.mod)
    ER-->>MWVM: List<ResourceEntry>
    loop Each resource
        MWVM->>MWVM: Write to directory
    end
    MWVM->>MWVM: Reload as editable

    User->>MWVM: Build
    MWVM->>MWVM: Glob directory for resources
    MWVM->>EW: ErfWriter.Write(resources)
    EW->>EW: Create timestamped backup
    EW-->>MWVM: byte[] modData
    MWVM->>MWVM: File.WriteAllBytes(module.mod)
```

---

## Shared Dependencies

[TOC](#table-of-contents)

### Radoub.Formats

| Component | Usage |
|-----------|-------|
| `IfoReader` / `IfoWriter` | Read/write module.ifo |
| `FacReader` / `FacWriter` | Read/write repute.fac |
| `ErfReader` / `ErfWriter` | Read/write MOD files |
| `GffReader` / `GffWriter` | Read/write .git/.utc for faction reindexing |
| `RadoubSettings` | Shared game path configuration |
| `UnifiedLogger` | Session-based logging |
| `VarTableHelper` | Module variable handling |

### Radoub.UI

| Component | Usage |
|-----------|-------|
| `StatusBarControl` | Shared status bar with ModuleIndicator (#1987) |
| `ThemeManager` / `BrushManager` | Theme loading, DynamicResource brushes |
| `BoolToErrorBrushConverter` | Shared converter used in ModuleEditorPanel.axaml (replaced local BoolToBrushConverter) |
| `SafeModeService` | Visual reset functionality |
| `ModuleBrowserWindow` | Custom module file browser |
| `ScriptBrowserWindow` | Script selection for IFO |
| `TlkBrowserWindow` | TLK string lookup |

---

## Theme System

[TOC](#table-of-contents)

Uses `Radoub.UI.ThemeManager` and `BrushManager` for consistent theming:

- Theme files in `Themes/` folder
- On startup, copies bundled themes to `~/Radoub/Themes/` (timestamp-based — skips copy if target is already current)
- Shared themes accessible by all Radoub tools
- Theme ID format: `org.radoub.theme.{name}`
- All UI elements use DynamicResource brushes from BrushManager
- **Theme catalog**: Single consolidated `~/Radoub/Themes/ThemeCatalog.json` (no longer per-tool)
- **Startup optimization** (#1960): Timestamp-based theme copy, cached tool discovery, deduplicated game path detection

---

## Testing

[TOC](#table-of-contents)

### Unit Tests

Located in `Trebuchet.Tests/`:

| Test Class | Coverage |
|------------|----------|
| CommandLineServiceTests | CLI parsing |
| SettingsServiceTests | Settings persistence |
| AreaScanServiceTests | File discovery, faction scanning, reindex operations, type preservation (~37 tests) |
| ModuleFileLockServiceTests | Lock detection, sharing violations, edge cases (~7 tests) |
| FactionEditorReindexTests | ViewModel integration: RemoveFaction triggers reindex (~10 tests) |

### FlaUI Integration Tests

Located in `Radoub.IntegrationTests/Trebuchet/` (13 tests):
- Window launch and layout verification
- Tab switching (Ctrl+1/2/3)
- Module open/save workflow
- Sidebar tool card interaction
- Empty state display

---

## Related Documentation

[TOC](#table-of-contents)

- [Trebuchet](Trebuchet) - User documentation
- [Radoub.Formats](Radoub-Formats) - IFO, ERF, FAC parsers
- [Radoub.UI](Radoub-UI-Developer) - Shared UI components
- [Parley-Developer-Architecture](Parley-Developer-Architecture) - Similar tool architecture

---

*Page freshness: 2026-05-23* <!-- updated by PR #2169 (Marlinspike rename dispatch) -->
