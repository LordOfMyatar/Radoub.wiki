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
│ (resiz.) │ ┌──────┬────────┬─────────┬──────────┬────────┐│
│          │ │Module│Factions│Build&Tst│Marlinspike│Palette││
│ Tools    │ ├──────┴────────┴─────────┴──────────┴────────┤│
│ ──────── │ │                                              ││
│ Parley   │ │  ModuleEditorPanel                           ││
│ Manifest │ │  FactionEditorPanel                          ││
│ QMaster  │ │  LaunchTestPanel                             ││
│ Fence    │ │  MarlinspikePanel / PaletteEditorPanel       ││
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
- Keyboard shortcuts: Ctrl+1/2/3/4/5 to switch tabs (5 = Palette), Ctrl+Shift+F to focus Marlinspike search
- **Palette tab** (#2477): `PaletteEditorPanel` hosts the shared `Radoub.UI` `PaletteEditorControl` (ITP palette editor). The panel is a thin adapter — resolves the module working dir, supplies the disk-load / save-commit delegates and a `TlkService` StrRef resolver, shows an empty state when no module is loaded, and reloads on module switch. Editor logic lives in `Radoub.UI` (see Radoub-UI-Developer → Palette editor) so it can be embedded in other tools later. **Double-click → launch** (#2485): the panel subscribes to the control's `BlueprintActivated(resRef)` event, resolves the file path from the active `PaletteContext.Store` and the owning tool from the pure `Controls/PaletteToolDispatch.ToolNameFor(PaletteResourceType)` (Item→Relique, Creature→Quartermaster, Placeable→Reliquary, Store→Fence), then launches via `ToolLauncherService.LaunchToolWithFile`. Launch logic stays in Trebuchet — the shared control owns none. This is a second resource-type→tool map alongside `MarlinspikePanel.ResourceTypeToToolName` (different key types; consolidation noted in #2568).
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
| **ErfCreationService** | Creates a new empty ERF-family archive from scratch; validates the filename via `AuroraFilenameValidator` and the `fileType` against the ERF-family set, sets `BuildYear`/`BuildDay`, wraps `ErfWriter.Write` with an empty resource list. `CreateErf(fileType="ERF ")` + thin `CreateHak` wrapper — one generalized service, no parallel `HakCreationService` (#2268, #2267) |
| **ErfAssetService** | Adds files into an existing ERF/HAK/MOD zip-style — ResRef from filename, type from extension, dedup, backup + atomic replace (#2268) |
| **ModuleCreationService** | Clones a blank-forest template `.mod` (area + `module.ifo` + palettes) to a new module path; backend only, not UI-wired pending area creation (#2268) |
| **HakConflictCheckerService** | Detects resources (ResRef+type) present in 2+ of a module's HAKs; winner is the first HAK in priority order (#1162) |
| **WizardGapService** | Decides whether first-run / version-gate setup fires and in which mode (Welcome / WelcomeBack). Inputs: `WizardHasRun`, `AcknowledgedWizardGaps`, gap registry, and a version gate comparing `RadoubSettings.LastSetupVersion` against `SetupReviewVersion` (#1020, #2419). The tabbed `SettingsWindow` is the setup UI (the standalone FirstRunWizard was removed in #2419) |
| **DesktopShortcutService** | Creates a desktop shortcut for Trebuchet — Windows `.lnk` (WScript.Shell COM) / Linux `.desktop` (freedesktop) (#1437) |

### ErfImportService

Extracts selected resources from ERF archives into the module working directory.

**Key methods**:
- `DetectConflicts(entries, targetDir)` → `HashSet<string>` of ResRefs that already exist
- `ImportResourcesAsync(erfPath, entries, targetDir, overwrite, progress, ct)` → `ErfImportResult`

Uses `ErfReader.ExtractResource()` for on-demand extraction (no full file load). Tracks imported vs overwritten vs skipped counts separately. Each import/overwrite logged to session log.

**Result**: `ErfImportResult` with `ImportedCount`, `OverwrittenCount`, `SkippedCount`, `ErrorCount`, `Errors`.

**Path traversal hardening (#2245)**: Both `DetectConflicts` and `ImportResourcesAsync` validate `entry.ResRef` against `^[a-zA-Z0-9_\-]{1,16}$` (Aurora spec) before any `Path.Combine`, and verify the resolved `Path.GetFullPath(target)` starts with `targetDirectory + Path.DirectorySeparatorChar` as defense-in-depth. `ErfReader` reads ResRef as raw ASCII from the archive without filtering separators or `..`, so a crafted ERF/HAK with `ResRef = "../../tmp/pwned"` would previously escape `targetDirectory`. Rejected entries are logged at WARN and recorded as `Errors`; `DetectConflicts` silently skips them since they cannot be imported.

### Archive creation (#2268, #2267)

ERF-family archives (ERF/HAK/MOD) can be created and filled from scratch, the inverse of the import flow:

- **ErfCreationService.CreateErf(path, description?, overwrite?, fileType="ERF ")** — validates the filename stem via `AuroraFilenameValidator` and `fileType` against the ERF-family set (`ERF /HAK /MOD /SAV /NWM `), sets `BuildYear`/`BuildDay`, then writes an empty V1.0 archive of that type (`ErfWriter.Write` with an empty resource list). **CreateHak(path, description?, overwrite?)** is a thin wrapper (`fileType = "HAK "`). Wired into the toolbar as "New ERF..." and "New HAK...".
- **ErfAssetService.AddFiles(erfPath, filePaths, overwriteExisting, createBackup?)** — adds files into an existing archive zip-style: ResRef = filename stem, type = `ResourceTypes.FromExtension` (unknown extension or invalid ResRef → rejected, recorded in `ErfAddResult.Errors`). Reads the archive once into a buffer, extracts existing resources from it, then rewrites via temp + `AtomicFile.Replace`. Duplicate ResRef+type is skipped unless `overwriteExisting`. Wired as "Add to ERF..." and "Add to HAK...".
- **ModuleCreationService.CreateModule(path, templatePath, overwrite?)** — clones a blank-forest template `.mod` (one area + `module.ifo` + palettes) to a new module path. Backend + unit-tested only; not UI-wired until area creation exists.

**Picker profiles (#2267).** `MainWindow.AddFilesToArchiveAsync(path, ArchiveContentKind)` picks the default folder + type filter by content kind: `ModuleContent` (ERF) defaults to the module working folder and filters blueprints/scripts/dialog; `HakMedia` (HAK) defaults to the first existing game hak folder (`RadoubSettings.GetAllHakSearchPaths`) and filters models/textures/sounds/2DAs — HAK content lives outside the module. The Add-to-ERF target picker offers `.erf/.hak/.mod` and blocks the open module's own archive via `ModulePathHelper.IsCurrentModuleArchive` (adding to a `.mod` that way would corrupt it — use Save Module); Add-to-HAK offers `.hak` only.

**Register in module IFO (#2267).** The New HAK dialog carries an optional "add to open module (IFO HAK list)" checkbox (disabled when no module is loaded). On confirm it calls `ModuleEditorViewModel.AddHakByName` (strip `.hak`, case-insensitive dedup, mark dirty) — the same helper the HAK-list "Add" field uses — so the HAK is written to the IFO on the next Save Module, not immediately.

Backups from `ErfAssetService` go to the managed `Archives/` bucket (see Backups, below) rather than beside the working file, since ERFs/HAKs are large.

### PaletteCacheWarmupService

Pre-warms the shared item palette cache (`~/Radoub/Cache/ItemPalette/`) from Trebuchet on startup so QM and Fence get instant cache hits.

**Lifecycle**:
1. `GameDataServiceInitialized` event → `OnGameDataServiceInitialized` → fire-and-forget `WarmBifCacheAsync`
2. `ModuleLoaded` event → `OnModuleLoaded` → fire-and-forget `WarmModuleHakCacheAsync` (cancels previous HAK warm)
3. `Window.Closing` → unwire both event handlers (named methods, not lambdas, to allow `-=`) → `CancelAll()` + dispose

**Cross-process coordination**: Uses `SharedPaletteCacheService` build lock sentinels (`.building` files with PID + timestamp). QM/Fence check locks before self-building — if Trebuchet holds a lock, they wait instead of scanning redundantly.

**Event handler discipline (#2034)**: All Trebuchet window-lifetime event subscriptions use named methods (not anonymous lambdas) so `OnWindowClosing` can unsubscribe by reference. Lambda closures capture `this` and prevent the window from being garbage-collected after close. The same pattern applies to `MainWindowViewModel.Cleanup()`, `FactionEditorPanel.OnPanelUnloaded`, and `LaunchTestPanel.OnPanelUnloaded`. `MarlinspikePanel._searchCts` is disposed before reassignment in the cancel-recreate pattern and on panel `Unloaded`.

**Dependencies**: `ISharedPaletteCacheService`, `HakPaletteScannerService`, `IGameDataService`, `ItemViewModelFactory`

### Unsaved-changes guard (#2453)

Every path that abandons the current module — closing the window, or switching modules via Open / the recent list — prompts before discarding unsaved Module or Faction (IFO) edits. Before #2453 the close handler did teardown only and the module-switch commands set `CurrentModulePath` directly, so dirty edits were silently lost.

Decision logic is isolated in the pure `CloseGuard` static (`Services/CloseGuard.cs`, unit-tested) so it carries no Avalonia dependency:

- `CloseGuard.Evaluate(hasUnsavedChanges)` → `CloseDecision { NeedsPrompt, Action }` (no changes → `Proceed`, no prompt).
- `CloseGuard.Resolve(ClosePromptResult)` → `CloseAction` (`Save`→`SaveThenProceed`, `Discard`→`Proceed`, `Cancel`→`Abort`).

The prompt is the three-way `UnsavedChangesDialog` (Save / Discard / Cancel) — a destructive-action modal, the sanctioned exception to the non-modal rule.

| Path | Wiring |
|------|--------|
| Window close | `MainWindow.OnWindowClosing` — if `_viewModel.HasAnyUnsavedEditorChanges` and not already confirmed, `e.Cancel = true`, await `HandleUnsavedChangesOnCloseAsync`, then re-issue `Close()` behind a `_closeConfirmed` guard (Avalonia's `Closing` can't await). |
| Module switch | `MainWindowViewModel.OpenModule` / `OpenRecentModule` (now `async Task`) — `await ConfirmDiscardOrSaveAsync()`; `false` aborts the switch. |

`MainWindowViewModel` owns the shared pieces: `HasAnyUnsavedEditorChanges` (module OR faction dirty), `SaveDirtyEditorsAsync` (saves each dirty editor via its `SaveCommand`, returns `false` if any stays dirty so the caller aborts), and `ConfirmDiscardOrSaveAsync` (runs the dialog + `CloseGuard.Resolve`, reused by the switch paths). The close path keeps its own copy of the dialog/save sequence because it also needs the cancel/re-close mechanics.

### ToolLauncherService

Discovers and launches Radoub tools with multi-path resolution:

```csharp
var launcher = ToolLauncherService.Instance;
var tools = launcher.Tools;  // All tools with availability status
launcher.LaunchTool("Parley");
launcher.LaunchToolWithFile(tool, filePath);   // opens a file
```

**Process launch (#2248)**: launches use `ProcessStartInfo.ArgumentList` (not string-concat `Arguments`) so file paths with spaces or a literal quote survive parsing. Args are built by the pure static `ProcessArgumentBuilder` (`FileOpenArgs`, `SingleFileArg`, `CompileArgs`) — unit-tested without spawning a process. Tool launch runs with `UseShellExecute=false` (launching a known exe by full path). Same pattern applies to the Marlinspike external-editor launch and `ScriptCompilerService` single/batch compile.

Singleton ctor sequence:
1. Build static `_tools` registry (5 entries; all `ToolInfo.Name` values match the built executable filename — `AssemblyName` is left null and falls back to `Name`). Relique's binary was renamed from `ItemEditor.exe` → `Relique.exe` in #2080.
2. `RefreshPathsFromSiblingDirectory(GetTrebuchetDirectory())` — for each tool, if `{TrebuchetDir}/{AssemblyName ?? Name}.exe` exists, overwrite `RadoubSettings.{Tool}Path` unconditionally. Fixes stale cached paths after in-place update (#2079). No-op when directory is null/empty or sibling exe is absent.
3. `DiscoverTools()` per-tool cascade for `ExecutablePath`:
   1. `RadoubSettings.Instance.[ToolName]Path` (just-refreshed in step 2 if a sibling existed)
   2. Same directory as Trebuchet
   3. Development path (`Radoub/{Tool}/{Tool}/bin/{Debug|Release}/net9.0/{exe}` — caches via `CacheToolPath`)
   4. Common installation paths (`Program Files\Radoub`, `~/Radoub`, `/usr/local/bin`, etc. — caches via `CacheToolPath`)

`RefreshPathsFromSiblingDirectory` is `internal` (Trebuchet.csproj exposes `InternalsVisibleTo Trebuchet.Tests`) so unit tests drive it against a temp directory without going through full discovery. See `Trebuchet.Tests/ToolLauncherSiblingRefreshTests.cs` for the 5 coverage cases (overwrite, no-sibling no-op, null-directory no-op, AssemblyName mapping, all-tools).

**Read/write symmetry (#2247)**: `GetToolPathFromSettings(toolName)` and `CacheToolPath(toolName, path)` must recognize the same set of names — asymmetry causes "discovered path is read but never written back" bugs. The legacy `"itemeditor"` read-side alias was dropped in #2247 because no live caller passed it (all internal callers use `tool.Name = "Relique"`; `ItemEditorLauncher` and `ToolDispatchService` read `RadoubSettings.ReliquePath` directly without routing through `ToolLauncherService`). `Trebuchet.Tests/ToolLauncherCacheSymmetryTests.cs` locks the symmetry via reflection.

### ToolRecentFilesService

Reads per-tool MRU lists from `~/Radoub/{ToolName}/{ToolName}Settings.json` (key `"RecentFiles"`, value is a `string[]` of paths with `~` expansion via `PathHelper.ExpandPath`). Filenames that don't exist on disk are filtered out. Results are cached in-process for 1 minute, keyed by tool name.

Switch-based mapping for the settings filename lives in `GetSettingsPathFor(radoubSettingsDir, toolName)` (internal static, pure — testable without singleton/UserProfile entanglement). Known tools: Parley, Manifest, Quartermaster, Fence, Relique. Unknown tool name returns null, which yields an empty MRU list.

**#2247**: The `"Relique"` case was missing from the original 4-tool generation, so `GetRecentFiles("Relique")` always returned an empty list and the Relique tool card's Recent Files dropdown was permanently empty. Coverage in `Trebuchet.Tests/ToolRecentFilesServiceTests.cs`.

### About dialog body

`MainWindowViewModel.OpenAbout` populates `AboutWindowConfig.AdditionalInfo` via `BuildAdditionalInfo(IEnumerable<ToolInfo>)` (internal static). The body is built from the live `ToolLauncherService.Tools` collection so new tools appear automatically without code edits. Prior implementation (pre-#2247) was a hardcoded string literal that listed only Parley/Manifest/Quartermaster/Fence and conflated Quartermaster as "Creature/Item Editor"; Relique was missing. Coverage in `Trebuchet.Tests/AboutAdditionalInfoTests.cs`.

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
- Compiler args built via `ProcessArgumentBuilder.CompileArgs` + `ProcessStartInfo.ArgumentList` (#2248) — script paths with spaces/quotes no longer corrupt the command line
- Chunks the script list via `ProcessArgumentBuilder.ChunkScriptPaths` so each invocation stays under ~30 K chars (#2343). Passing ~1100 paths as one `-c` command line overflowed the Windows 32 K `CreateProcess` limit (error 206) before the compiler ran. `CompileScriptsAsync` loops chunks via the private `CompileChunkAsync` and aggregates per-script results; exit-code failure inference is scoped per chunk so chunks don't clobber each other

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

**Font-size slider (#2152)**: the Settings font slider is an absolute point size (8–32) bound to `SettingsWindowViewModel.FontSizePoints`, which writes `RadoubSettings.SharedFontSize` directly (live preview on drag, restore on Cancel). `App.ApplyFontSettings` applies `SharedFontSize` verbatim and listens to `RadoubSettings.PropertyChanged` for `SharedFontSize`/`SharedFontFamily`. The previous Trebuchet-local `FontSizeScale` percent (which never touched `SharedFontSize`, so other tools never saw slider changes) was removed entirely — field, property, load/save, `SettingsData` member, and its unit tests. Combined with `ThemeManager.ResolveEffectiveFontSize` (Radoub.UI), the slider now propagates to every tool on launch.

**Backups section** (#1937): SettingsWindow exposes a Backups panel for managing search-and-replace backup retention. Controls `RadoubSettings.BackupRetentionDays` (1-90 day slider) and a "Delete All Backups" button. Cleanup runs at startup via `BackupCleanupService`.

`BackupCleanupService` (in `Radoub.UI`) recognizes two flat-file backup buckets under `~/Radoub/Backups/` — `SearchReplace/` and `Archives/` (`{name}_{yyyyMMdd_HHmmss}.ext`) — plus the per-module `{Module}/{Timestamp}/` batch layout. The `Archives/` bucket (#2268) holds ERF/MOD archive backups written by `ErfAssetService` and falls under the same retention policy. Adding a new flat-file bucket means registering its name in `FlatFileBuckets` and naming files with the trailing-timestamp convention the retention parser expects.

**Tabbed Settings doubles as first-run setup (#2419)**: SettingsWindow is a 5-tab window — Game/Home, Logging, Backups, Appearance, Review — with a Next / Save / Cancel footer. It serves both normal settings (toolbar) and the first-run / version-gate setup flow; the standalone FirstRunWizard was removed. `SettingsWindowViewModel` takes a `SettingsSetupMode` (Normal / Welcome / WelcomeBack):

- **Normal** — toolbar-opened settings; no banner, no module picker.
- **Welcome** — true first run; shows a welcome banner and the Review tab's "Choose a module…" picker (reuses `ModuleBrowserWindow`) and desktop-shortcut offer.
- **WelcomeBack** — a newer build raised `SetupReviewVersion` above the user's `LastSetupVersion`, or a required no-default setting is unfilled; shows a "new settings" review banner.

On launch, `App.OnMainWindowOpenedShowSetupIfNeeded` builds the gap registry, calls `WizardGapService.Decide` (with `LastSetupVersion` + `SetupReviewVersion`), and opens `SettingsWindow` in the decided mode if `ShouldShow`. Save and Cancel in setup mode both call `RadoubSettings.AcknowledgeWizardGaps(keys, appVersion)` — stamping `WizardHasRun` and `LastSetupVersion` so setup does not re-nag (B1). Save only writes the theme when the user actually changed it, so an auto-opened setup never clobbers the active theme.

```mermaid
flowchart LR
    App[App.OnMainWindowOpened] --> Decide[WizardGapService.Decide]
    Decide -->|ShouldShow| SW[SettingsWindow setup mode]
    Decide -->|None| Main[MainWindow]
    SW -->|Save/Cancel| Ack[RadoubSettings.AcknowledgeWizardGaps<br/>WizardHasRun + LastSetupVersion]
```

### AreaScanService

Static service that scans module areas (.git files) and creature blueprints (.utc) for faction references. Used during faction deletion to reindex remaining references.

Key methods:
- `FindGitFiles(workingDirectory)` — Locates all .git files in module
- `ScanFactionReferences(workingDirectory)` — Returns `List<AreaFactionRefs>` with creature/encounter faction IDs
- `HasFactionReferences(workingDirectory, factionIndex)` — Boolean check if faction is used
- `ReindexFactions(workingDirectory, deletedIndex, parentFactionId, backupRoot?)` — Reassigns creatures on deleted faction to parent, decrements higher IDs. Returns `ReindexResult` with statistics. Optional `backupRoot` is a test seam; production uses `BackupService` default (`~/Radoub/Backups/`).

**GFF field type safety**: Preserves WORD (ushort) vs DWORD (uint) field types during reindex to prevent silent write failures.

**Safe-write contract (#2246)**: Every modified `.git` / `.utc` is snapshotted via `BackupService.BackupArchiveAsync` to `~/Radoub/Backups/<modname>/<timestamp>/` before mutation, then written via `SafeWriteGff` (temp sibling + `File.Replace`). A crash, AV lock, or `File.ReadAllBytes` failure mid-reindex can no longer leave faction references inconsistent across files. The `BackupArchiveAsync` call is wrapped in `Task.Run` because `FactionEditorViewModel` invokes `ReindexFactions` directly from the Avalonia UI thread, and `BackupService` awaits without `ConfigureAwait(false)` — a naive `.GetAwaiter().GetResult()` deadlocks on the captured sync context.

### ModulePackService

Static service that packs a module working directory back into a `.mod` (or `.erf`) archive. Extracted from `MainWindowViewModel.Build.cs` in #2246 to make the safe-write contract directly unit-testable.

Key method:
- `PackDirectoryToMod(workingDir, modFilePath, backupRoot?, fileReader?)` — Returns resource count written

Safe-write contract:

1. **Pre-read pass.** Every source file is read into memory via the injected `IFileBytesReader` (defaults to `File.ReadAllBytes`) before any destructive write begins. A single unreadable file throws here, leaving the prior `.mod` intact.
2. **Snapshot.** The existing `.mod` is copied to `~/Radoub/Backups/<modname>/<timestamp>/` via `BackupService` before being touched.
3. **Atomic rename.** New ERF bytes are written to `<modFilePath>.tmp` then renamed via `File.Replace`, so a crash between write and rename cannot destroy the user's only `.mod` copy.

`IFileBytesReader` is the test seam. Production wires `SystemFileBytesReader`; the unit test suite injects `ThrowOnNameReader` to force deterministic read failures without OS file-lock gymnastics (Windows shares reads liberally, so simulating an unreadable file via `FileShare.None` is unreliable across editors / AVs).

Called from `MainWindowViewModel.BuildModuleAsync` and `RecompileSelectedScripts`. Both call sites wrap the call in `Task.Run` so the pre-read + pack pipeline never blocks the UI thread.

### ModuleFileLockService

Static service detecting Windows file sharing violations on .mod files:

```csharp
if (ModuleFileLockService.IsFileLocked(modPath))
    // Show AlertDialog warning about Aurora Toolset lock
```

Detects HResult `0x80070020` (sharing violation) and `0x80070021` (lock violation). The non-sharing-violation catch is narrowed to specific I/O exception types (`IOException` / `UnauthorizedAccessException` / `SecurityException`) and logs at DEBUG rather than swallowing silently (#2248).

### UpdateService

Singleton checking GitHub releases for new Trebuchet versions. Lifecycle hardening (#2248):

- `IsNewerVersion(latest, current)` (internal static) uses `int.TryParse` and strips `+gitHash` / `-prerelease` suffixes, so a malformed segment like `0.2.0+abc123` no longer throws and silently suppresses updates. Covered by `Trebuchet.Tests/UpdateServiceVersionTests.cs`.
- The shared `HttpClient` has no client-wide timeout (downloads run long); the update *check* enforces its own 15s budget via a linked `CancellationTokenSource`, distinguishing timeout from user cancellation in logs.
- `Dispose()` is guarded by `_disposed` and nulls the static `_instance` so a later `Instance` access constructs a fresh service instead of reusing a disposed one.
- The download temp path is passed through `UnifiedLogger.SanitizePath` before logging (was leaking the Windows username).

### DefaultBic save routing

`MainWindowViewModel.DefaultBic.cs` `SaveDefaultBicToModuleAsync` routes through `_moduleEditorViewModel` when the module editor is loaded — setting `DefaultBic`/`UseDefaultBic` and triggering the editor save so the full in-memory IFO (name, scripts, HAKs, variables) persists together. The earlier disk round-trip (read `module.ifo`, mutate only DefaultBic, write back) silently discarded every other unsaved editor edit (#2248). Direct disk write is kept only for the no-editor case, where no in-memory edits are at risk.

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

**Rename dispatch (PR #2169)**: When "Include filename/ResRef" is on, Replace dispatches to `ResRefRenameOrchestrator` instead of `BatchReplaceService.ExecuteReplaceAsync`. Per-row tree selection (read via `SelectedItem.Tag`, not `DataContext` — see [Marlinspike-Developer-Architecture](Marlinspike-Developer-Architecture#rename-subsystem-pr-2169-issue-1926)) scopes which files get rewritten. Filename collisions (`_2`..`_99`) and validator-skipped names surface in one consolidated `Views/RenameConflictDialog` (PR #2454, built from `Services/RenameConflictSummary`); the old per-collision `AutoSuffixCollisionDialog` was deleted. Dispatch logic lives in `Services/RenameDispatchHelpers` (pure static helpers).

**Marlinspike Bug Bash (PR #2221, sprint #2216)**: closed four followups from PR #2169.
- **ITP refs in rename + standard replace** (#2178): `ResRefReferenceScanner.ScanItpPaletteTree` walks `MAIN` + nested `LIST` to emit `"MAIN > {indexPath} > RESREF"` references; `GffReferenceLocationApplier.ApplyItpPaletteNode` mirrors the walk to write. `ItpSearchProvider.Replace` (formerly stubbed) covers the standard non-rename replace path. `RenameDispatchHelpers.BuildResidualPreview` produces a sub-preview of non-filename rows that are processed via `BatchReplaceService.ExecuteReplaceAsync` immediately after the orchestrator returns — so ITP Name (Text field, outside the rename scanner's ResRef scope) is updated in the same operation. Eliminates the previous "click Replace All twice" workaround.
- **Search index staleness** (#2072): `MarlinspikePanel.EnsureServices` records the module working-directory's UTC mtime; subsequent calls invalidate cached services if mtime advanced or path changed. New `ErfImportWindow.ImportSucceeded` event is wired in `MainWindow.OnImportErfClick` to call `MarlinspikePanel.InvalidateSearchIndex()` after a successful import. Pure decision lives in `Services/SearchIndexStaleness`.
- **Phase 4 verify retry** (#2181): orchestrator uses `Radoub.UI.Services.Search.FileVerifyWithRetry` (delegate-injected probe + sleep, 4 attempts at 50 ms by default) to absorb transient Windows directory-cache / AV scanner lag after `File.Move`. Pre-emptive `.tmp` residue cleanup before the move covers the secondary suspect.
- **Double-click dispatch** (#2183): `Services/ResultDispatcher` (pure) returns a `DispatchAction` (`ToolLaunch` / `ExternalEditor` / `OsDefault` / `NoFile` / `FileMissing`); `MarlinspikePanel.OnResultDoubleTapped` consumes the plan and performs the side effect. Reuses `SettingsService.CodeEditorPath` from the script-compiler failed-scripts list.

**Launcher UX Polish (PR #2223, sprint #2219)**:
- **Stale tool paths after in-place update** (#2079): `ToolLauncherService` singleton ctor now invokes `RefreshPathsFromSiblingDirectory` before `DiscoverTools()` — see the [ToolLauncherService](#toollauncherservice) section above for the full ctor sequence.
- **`AutoSuffixCollisionDialog` accessibility** (#2184): `Views/AutoSuffixCollisionDialog.axaml` switched from fixed `Width/Height` + `CanResize="False"` to `SizeToContent="WidthAndHeight"` + `MinWidth/MinHeight="480/220"` + `CanResize="True"`. Dialog stays modal (rename is destructive — CLAUDE.md exception applies); `MarlinspikePanel.DispatchResRefRenameAsync` per-plan loop with `await dialog.ShowDialog(_parentWindow)` is unchanged. `TextWrapping="Wrap"` was already in place. **(Superseded by PR #2454: this dialog was deleted; collisions now show in the consolidated `RenameConflictDialog`.)**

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
    participant MPS as ModulePackService
    participant BS as BackupService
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
    MWVM->>MPS: ModulePackService.PackDirectoryToMod(workingDir, modPath)
    MPS->>MPS: Pre-read all source files into memory
    Note over MPS: Read failure here aborts before any write
    MPS->>BS: BackupService.BackupArchiveAsync(modPath)
    BS-->>MPS: Snapshot in ~/Radoub/Backups/<modname>/<ts>/
    MPS->>EW: ErfWriter.Write(erf, modPath.tmp)
    MPS->>MPS: File.Replace(modPath.tmp, modPath)
    MPS-->>MWVM: resource count
```

The `MPS` participant is `ModulePackService` (extracted in #2246). `BS` is `BackupService` from `Radoub.UI`. The pre-read + temp + atomic rename + backup pipeline replaces the prior direct `ErfWriter.Write(erf, modPath)` overwrite that had no crash safety.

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

*Page freshness: 2026-07-02* <!-- updated by PR #2643 (#2267 HAK creation: generalized ErfCreationService with fileType param + BuildYear/BuildDay + thin CreateHak wrapper (no parallel HakCreationService); New HAK... + Add to HAK... toolbar buttons; AddFilesToArchiveAsync(ArchiveContentKind) picks folder+filter by kind — ModuleContent=module folder/blueprints, HakMedia=game hak folder/models+textures+sounds+2DAs; Add-to-ERF picker widened to .erf/.hak/.mod; New HAK dialog "add to open module IFO HAK list" checkbox → ModuleEditorViewModel.AddHakByName (shared with HAK-list Add field, staged for next Save Module). Followups #2644 data-driven picker profiles / #2645 New ERF-vs-HAK overwrite-confirm consistency / #2612 item 8 ValidFileTypes dup. Sprint #2444 complete.) | prior: PR #2607 (#2268 archive creation: new ErfCreationService (New ERF empty archive) + ErfAssetService (Add to ERF, zip-style add — ResRef from filename/type from extension, dedup, backup+atomic replace; target .erf-only, open-module blocked via ModulePathHelper.IsCurrentModuleArchive) + ModuleCreationService (blank-forest .mod clone, backend only/not UI-wired). BackupCleanupService generalized "SearchReplace" → FlatFileBuckets {SearchReplace, Archives}; ErfAssetService backups land in ~/Radoub/Backups/Archives/ under retention. Followups #2608 palette picker / #2609 Tag-Name picker incl HAK / #2610 ERF(on)+HAK(off) backup toggles / #2611 configurable backup root / #2612 service-dup tech-debt) | prior: PR #2564 (#2562 ITP E2 #2485: PaletteEditorPanel now wires the control's BlueprintActivated(resRef) event to launch-on-double-click — resolves file via PaletteContext.Store.GetFilePath + tool via new pure Controls/PaletteToolDispatch.ToolNameFor(PaletteResourceType) (Item→Relique/Creature→Quartermaster/Placeable→Reliquary/Store→Fence, 4 unit tests), launches via ToolLauncherService.LaunchToolWithFile; launch logic stays Trebuchet-side, none in Radoub.UI. Second resource-type→tool map alongside MarlinspikePanel.ResourceTypeToToolName, consolidation tracked #2568) + PR #2483 (#2477 ITP palette editor — new Palette workspace tab (Ctrl+5) hosting Radoub.UI PaletteEditorControl via thin PaletteEditorPanel: module-folder resolve, save-commit + TlkService StrRef-resolver delegates, empty state, reload-on-module-switch) + PR #2169 (Marlinspike rename dispatch) + PR #2221 (Marlinspike Bug Bash sprint) + PR #2223 (Launcher UX Polish: ToolLauncherService sibling refresh + AutoSuffixCollisionDialog accessibility) + PR #2274 (ErfImportService path traversal hardening) + PR #2279 (Relique integration gaps: ToolRecentFilesService + About dialog dynamic + cache-name symmetry) + PR #2281 (ModulePackService extraction + safe-write contract for pack & faction reindex: pre-read, ~/Radoub/Backups/ snapshot, temp + File.Replace; UI-thread deadlock fix; IFileBytesReader test seam) + PR #2312 (process launch + lifecycle hygiene #2248: ProcessArgumentBuilder/ArgumentList, DefaultBic save routing, Timer Dispose(WaitHandle), UpdateService TryParse/timeout/dispose/SanitizePath, narrowed bare-catch) + PR #2326 (#2152 font slider → SharedFontSize pt, dead FontSizeScale removed) + PR #2330 (#2293 module variables now use shared Radoub.UI VariablesPanel; local VariableViewModel deleted; CanAdd bound to IsModuleLoaded; live validation via panel self-subscribe) + PR #2345 (#2343 ScriptCompilerService chunks batch compile under the 32K command-line limit) + PR #2452 (#1985 Utility & Polish sprint: HakConflictCheckerService + HakConflictWindow on the Module Editor HAK tab; first-run/welcome-back FirstRunWizardWindow gated by WizardGapService + RadoubSettings WizardHasRun/AcknowledgedWizardGaps; DesktopShortcutService for the wizard's shortcut offer) + PR #2454 (#2179/#2182 consolidated RenameConflictDialog replaces deleted AutoSuffixCollisionDialog; #2389 ToolRecentFilesService Trebuchet exclusion documented + tested) + PR #2456 (#2453 unsaved-changes guard: pure CloseGuard decision static + UnsavedChangesDialog 3-way Save/Discard/Cancel; MainWindow.OnWindowClosing cancel-then-reclose guard; OpenModule/OpenRecentModule now async + await ConfirmDiscardOrSaveAsync; MainWindowViewModel.HasAnyUnsavedEditorChanges/SaveDirtyEditorsAsync. #2455 flaky LaunchTab_HasBuildStatusSection fixed — scroll-and-retry find, not a content regression) + PR #2463 (#2419 first-run setup folded into a 5-tab SettingsWindow: Game/Home, Logging, Backups, Appearance, Review; standalone FirstRunWizardWindow/ViewModel removed; SettingsSetupMode Normal/Welcome/WelcomeBack; WizardGapService gains a version gate vs RadoubSettings.LastSetupVersion/SetupReviewVersion; Save honors existing theme) -->
