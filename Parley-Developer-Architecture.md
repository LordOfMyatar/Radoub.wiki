# Parley Developer: Architecture

Code organization and data flow paths for Parley's core operations.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Dependency Injection](#dependency-injection)
  - [Service Interfaces](#service-interfaces)
  - [DI Registration](#di-registration)
  - [Initialization Chain](#initialization-chain)
- [MainWindow Decomposition](#mainwindow-decomposition)
  - [MainWindowServices Container](#mainwindowservices-container)
  - [MainWindowControllers Container](#mainwindowcontrollers-container)
  - [Controllers](#controllers)
  - [Property Panel Populators](#property-panel-populators)
  - [MainWindow Partial Files](#mainwindow-partial-files)
- [MainViewModel Decomposition](#mainviewmodel-decomposition)
- [Parsers and Writers](#parsers-and-writers)
- [Services and Managers](#services-and-managers)
  - [Conversation Simulator](#conversation-simulator)
  - [Text-to-Speech](#text-to-speech-v0180)
- [TreeView Models](#treeview-models)
  - [View Synchronization](#view-synchronization)
  - [TreeView Node Models](#treeview-node-models)
- [Data Flow: Write Path](#data-flow-write-path)
- [Data Flow: Read Path](#data-flow-read-path)
- [Data Flow: Delete Path](#data-flow-delete-path)
- [Data Flow: Paste Path](#data-flow-paste-path)
- [Data Flow: Scrap Restoration](#data-flow-scrap-restoration)
- [Data Flow: Undo/Redo](#data-flow-undoredo)
- [Flowchart System](#flowchart-system)
- [Token System](#token-system-v01113)
- [SettingsWindow Controllers](#settingswindow-controllers-v01105)
- [Search System](#search-system-v01155)
  - [Replace](#replace)
- [Usage Guidelines](#usage-guidelines)

---

## Architecture Overview

```mermaid
graph TB
    subgraph Entry["Application Entry"]
        P[Program.cs]
        DI[DI Container]
    end

    subgraph UI["UI Layer"]
        MW[MainWindow.axaml.cs]
        MWS[MainWindowServices]
        MWC[MainWindowControllers]
        SW[SettingsWindow.axaml.cs]
    end

    subgraph VM["ViewModel Layer"]
        MVM[MainViewModel]
        MVMF[FileOperations]
        MVME[EditOperations]
        MVMN[NodeOperations]
        MVMT[TreeOperations]
        MVMS[ScrapOperations]
    end

    subgraph Services["Service Layer"]
        DFS[DialogFileService]
        NOM[NodeOperationsManager]
        ONM[OrphanNodeManager]
        SM[ScrapManager]
        DCS[DialogClipboardService]
        POM[PasteOperationsManager]
    end

    subgraph Formats["Radoub.Formats"]
        DR[DlgReader]
        DW[DlgWriter]
        DA[DlgAdapter]
    end

    P --> DI
    DI --> MW
    MW --> MWS
    MW --> MWC
    MWC --> MW
    MWS --> MW
    MW --> MVM
    MVM --> MVMF
    MVM --> MVME
    MVM --> MVMN
    MVM --> MVMT
    MVM --> MVMS
    MVM --> DFS
    MVM --> NOM
    MVM --> DCS
    DFS --> DA
    DA --> DR
    DA --> DW
    NOM --> ONM
    NOM --> SM
    DCS --> POM
```

**Refactoring Summary** (Sprints 1-7, v0.1.145-v0.1.154):
- MainViewModel reduced from 3,500+ lines to ~1,500 lines across 5 partial files
- MainWindow split into 11 partial files + 9 controllers
- Dependency injection via `Microsoft.Extensions.DependencyInjection`
- Singleton patterns replaced with constructor injection
- Service interfaces defined for testability
- SettingsService decomposed into 8 sub-services (#1269)
- ScrapManager decomposed into ScrapSerializationService + ScrapRestoreService (#1271)
- NodeOperationsManager split into 3 partials (#1540)
- FileMenuController split into 3 partials (#1540)
- ConversationSimulatorViewModel split into 3 partials (#1530)
- FlowchartManager split into 5 partials (#1530)
- Controller unit tests added (678 tests across 71 files)

---

## Dependency Injection

### Service Interfaces

Five core interfaces in `Services/Interfaces/` enable testability and DI:

| Interface | Implementation | Purpose |
|-----------|---------------|---------|
| `ISettingsService` | `SettingsService` | User settings and preferences |
| `IDialogContextService` | `DialogContextService` | Current dialog/file context |
| `IScriptService` | `ScriptService` | Script file lookup and caching |
| `IPortraitService` | `PortraitService` | Portrait asset management |
| `IJournalService` | `JournalService` | Journal/quest entry data |

### DI Registration

All services registered as **Singleton** in `Program.ConfigureServices()`:

```csharp
// Core services with interface registration
services.AddSingleton<SettingsService>();
services.AddSingleton<ISettingsService>(sp => sp.GetRequiredService<SettingsService>());
services.AddSingleton<DialogContextService>();
services.AddSingleton<IDialogContextService>(sp => sp.GetRequiredService<DialogContextService>());
// ... ScriptService, PortraitService, JournalService follow same pattern
```

**DI-Registered Services**:

| Category | Services |
|----------|----------|
| Core (interface + concrete) | SettingsService, DialogContextService, ScriptService, PortraitService, JournalService |
| Sub-services | RecentFilesService, UISettingsService, WindowLayoutService, SpeakerPreferencesService, ParameterCacheService, LoggingSettingsService, ModulePathsService, EditorPreferencesService |
| Legacy (migrated from static Instance) | GameResourceService, ExternalEditorService, SpellCheckService, SoundCache, CoverageTracker |
| Factory-created | ITtsService (via `TtsServiceFactory.Create()`) |

**Static access**: `Program.Services` (`IServiceProvider`) - available application-wide.

### Initialization Chain

```
Program.Main()
  → ConfigureServices() → BuildServiceProvider()
  → App.axaml.cs
  → MainWindow(IServiceProvider)
      → MainWindowServices(serviceProvider)  // Resolves DI services
      → MainWindowControllers()              // Empty container
      → InitializeServices()                 // Deferred service init
      → InitializeControllers()              // Controller init
      → RegisterEventHandlers()
      → SetupUILayout()
```

---

## MainWindow Decomposition

### MainWindowServices Container

`Views/Helpers/MainWindowServices.cs` - Aggregates all window-level services.

**DI-resolved** (from container):

| Property | Type |
|----------|------|
| Settings | ISettingsService |
| DialogContext | IDialogContextService |
| Script | IScriptService |
| Portrait | IPortraitService |
| Journal | IJournalService |
| UISettings | UISettingsService |

**Locally instantiated** (not in DI):

| Property | Type |
|----------|------|
| Audio | AudioService |
| SoundPlayback | SoundPlaybackService |
| Creature | CreatureService |
| KeyboardShortcuts | KeyboardShortcutManager |
| DragDrop | TreeViewDragDropService |
| GameData | GameDataService |
| ImageService | ImageService |

**Deferred initialization** (set after MainWindow fully loads):

| Property | Type |
|----------|------|
| PropertyPopulator | PropertyPanelPopulator |
| PropertyAutoSave | PropertyAutoSaveService |
| ParameterUI | ScriptParameterUIManager |
| ScriptPreview | ScriptPreviewService |
| NodeCreation | NodeCreationHelper |
| ResourceBrowser | ResourceBrowserManager |
| DebugLogging | DebugAndLoggingHandler |
| WindowPersistence | WindowPersistenceManager |
| Dialog | DialogFactory |

Access pattern: `_services.Audio.Play()`, `_services.Settings.ModulePath`

### MainWindowControllers Container

`Views/Helpers/MainWindowControllers.cs` - Holds all UI coordination controllers.

| Controller | Purpose |
|------------|---------|
| Flowchart | Flowchart layout, export, sync |
| TreeView | TreeView UI interactions |
| ScriptBrowser | Script browser window management |
| ParameterBrowser | Parameter browser and declaration caching |
| Quest | Quest/journal UI |
| FileMenu | File operations (New, Open, Save, Rename) - 3 partials: base + Dialogs + ModuleInfo |
| EditMenu | Edit operations (Undo, Redo, Cut, Copy, Paste) |
| SpeakerVisual | Speaker avatar display and validation |
| DialogBrowser | Dialog browser panel, file selection, module path discovery, Copy-to-Module (ResRef-only variant — DLG has no Tag/LocName, #2065) |

Access pattern: `_controllers.Flowchart.OpenFloatingFlowchart()`, `_controllers.FileMenu.Save()`

### Controllers

Controllers in `Views/Helpers/` coordinate complex UI interactions between MainWindow, services, and the ViewModel. Each receives dependencies via constructor:

```csharp
// Typical controller signature
public class SpeakerVisualController
{
    public SpeakerVisualController(
        Window window,
        ISettingsService settings,
        Func<bool> isPopulatingProperties)
```

**Controller unit tests** exist in `Parley.Tests/Controllers/`:
- EditMenuControllerTests
- FileMenuControllerTests
- QuestUIControllerTests
- SpeakerVisualControllerTests
- TreeViewUIControllerTests

### Property Panel Populators

`PropertyPanelPopulator` is a coordinator with three sub-populators:

| Populator | Responsibility |
|-----------|----------------|
| PropertyPanelPopulator | Coordinates sub-populators, manages panel state |
| SpeakerPropertiesPopulator | Speaker avatar, name, soundset display |
| ScriptPropertiesPopulator | Script fields, parameter display |
| QuestPropertiesPopulator | Quest/journal property fields |

### MainWindow Partial Files

MainWindow core is ~421 lines. Logic is split into 11 partial files:

| File | Purpose |
|------|---------|
| `MainWindow.axaml.cs` | Constructor, DI init, keyboard shortcuts |
| `MainWindow.Lifecycle.cs` | Window open/close/loaded events |
| `MainWindow.FileHandlers.cs` | File menu operations (new/open/save/rename) |
| `MainWindow.MenuHandlers.cs` | View/Flowchart/Edit/Scrap/Help/Settings menus |
| `MainWindow.NodeHandlers.cs` | Node CRUD, selection, drag-drop, clipboard, `OnTreeViewContextMenuOpening` (#2035) |
| `MainWindow.Properties.cs` | Property panel, quest properties |
| `MainWindow.AutoSave.cs` | Auto-save timer management and property-level auto-save |
| `MainWindow.ResourceBrowsing.cs` | Resource browser dialog coordination (sound/creature pickers) |
| `MainWindow.TreeOps.cs` | Tree expand/collapse, refresh, expansion state, `OnShowNodeIndexChanged` (#2035) |
| `MainWindow.SoundHandlers.cs` | Sound playback handlers |
| `MainWindow.Theme.cs` | Theme application and switching |

**Key fields in MainWindow**:

| Field | Type | Purpose |
|-------|------|---------|
| `_viewModel` | MainViewModel | Core state coordinator |
| `_controls` | SafeControlFinder | Type-safe control lookup |
| `_windows` | WindowLifecycleManager | Child window management |
| `_services` | MainWindowServices | Service container |
| `_controllers` | MainWindowControllers | Controller container |
| `_uiState` | UiStateManager | UI state tracking |

**MainWindow.axaml Notable Bindings** (#2035):
- TreeView toolbar: "Index #" checkbox bound to `ShowNodeIndexNumbers` (UISettingsService)
- TreeView item template: `IndexPrefix` TextBlock with visibility bound to the setting
- TreeView context menu: `ContextMenu.Opening` handler disables "Go to Parent Node" on non-link nodes (menu items found by iterating `ContextMenu.Items`, not `x:Name`, because ContextMenu controls aren't in the main visual tree)
- FlowchartPanel: `IndexPrefix` TextBlock on nodes; "Go to Parent Node" uses `IsEnabled="False"` on non-link nodes

---

## MainViewModel Decomposition

MainViewModel core is ~343 lines. Business logic is split into partial files:

| File | Lines | Purpose |
|------|-------|---------|
| `MainViewModel.cs` | ~343 | Properties, service fields, constructor |
| `MainViewModel.FileOperations.cs` | ~200 | Load, Save, New, Close, Recent files |
| `MainViewModel.EditOperations.cs` | ~381 | Undo, Redo, Cut, Copy, Paste |
| `MainViewModel.NodeOperations.cs` | ~310 | Add, Delete, Move nodes. `AddNodeWithUndoAndRefresh` rolls back the model (`DetachCreatedNode` + `UndoRedoService.DiscardLastSavedState`) if the tree refresh throws (#2260, #2166 pattern) |
| `MainViewModel.TreeOperations.cs` | ~520 | Tree population, expansion state, navigation (old refresh methods removed in #2050 — now uses TreeRefreshCoordinator) |
| `MainViewModel.ScrapOperations.cs` | ~99 | Scrap management and recovery |

**Service dependencies** (locally created, not DI):

| Field | Type |
|-------|------|
| `_settings` | ISettingsService |
| `_dialogContext` | IDialogContextService |
| `_undoRedoService` | UndoRedoService (capacity: 50) |
| `_scrapManager` | ScrapManager |
| `_editorService` | DialogEditorService |
| `_clipboardService` | DialogClipboardService |
| `_orphanManager` | OrphanNodeManager |
| `_treeNavManager` | TreeNavigationManager |
| `_nodeOpsManager` | NodeOperationsManager |
| `_indexManager` | IndexManager |
| `_cloningService` | NodeCloningService |
| `_referenceManager` | ReferenceManager |
| `_pasteManager` | PasteOperationsManager |
| `_saveService` | DialogSaveService |

**Key constraint**: MainViewModel is **closed for new logic**. New business logic goes to Services.

---

## Parsers and Writers

DLG parsing uses `Radoub.Formats.Dlg` (shared library):

| Component | Purpose |
|-----------|---------|
| **DlgReader** | Binary DLG → DlgFile model |
| **DlgWriter** | DlgFile model → Binary DLG |
| **DlgAdapter** | DlgFile ↔ Parley Dialog model + TLK resolution |

### DialogFileService (Public API)

Primary interface for all dialog file I/O:

```csharp
var service = new DialogFileService();
var dialog = await service.LoadFromFileAsync("conversation.dlg");
await service.SaveToFileAsync(dialog, "output.dlg");
```

**Methods**:
- `LoadFromFileAsync()` / `LoadFromStreamAsync()` / `LoadFromBufferAsync()`
- `SaveToFileAsync()` / `SaveToStreamAsync()`
- `ConvertToJsonAsync()` / `LoadFromJsonAsync()`
- `IsValidDlgFile()` / `ValidateStructure()`

---

## Services and Managers

### File and Dialog Services

| Service | Purpose |
|---------|---------|
| **DialogFileService** | Facade for file operations (load/save) |
| **DialogSaveService** | Save validation and execution |
| **DialogValidator** | Structure and pointer validation |
| **DialogEditorService** | Node editing operations |

### Node Operations

| Service | Purpose |
|---------|---------|
| **NodeOperationsManager** | Node add/delete operations (3 partials) |
| **NodeOperationsManager.MoveOperations** | Move, reorder, reparent operations |
| **NodeOperationsManager.TreeHelpers** | FindParentNode, sibling lookup, tree navigation |
| **TreeNavigationManager** | Tree traversal, expansion state, node finding |
| **OrphanNodeManager** | Orphan detection and cleanup |
| **IndexManager** | Pointer index management and validation |

### Clipboard and Paste

| Service | Purpose |
|---------|---------|
| **DialogClipboardService** | Copy/paste operations |
| **NodeCloningService** | Deep node cloning with circular reference detection |
| **PasteOperationsManager** | Paste as duplicate with type validation |

### State Management

| Service | Purpose |
|---------|---------|
| **UndoRedoService** | Manages undo/redo state history (wraps `UndoManager`, capacity 50). `UndoManager` uses a `LinkedList` so over-capacity trim is O(1); `DiscardLastSavedState` drops the newest snapshot to support add-operation rollback (#2260) |
| **ScrapManager** | Scrap coordinator, delegates to sub-services |
| **ScrapSerializationService** | JSON persistence, migration of scrap data |
| **ScrapRestoreService** | Node restoration logic |
| **ReferenceManager** | Reference counting and pointer detachment |

### UI Services

| Service | Purpose |
|---------|---------|
| **TreeRefreshCoordinator** | Unified tree refresh with state machine (Idle→Refreshing→RestoringState→Idle), composite key selection matching, and fallback chain (#2050) |
| **PropertyAutoSaveService** | Auto-save property changes (uses TreeRefreshCoordinator). Applies `PropertyFlushGuard` via `getLastPopulatedNode` — refuses to flush when the panel's source node ≠ the selected node, so a focus-change save cannot write stale TextBox text onto the wrong node (#2521; mirrors the #2382 guard on SaveCurrentNodeProperties) |
| **ScriptParameterUIManager** | Parameter UI row management |
| **ParameterValidationService** | Duplicate key validation, theme-aware error colors |
| **ParameterPersistenceService** | UI-to-model sync, auto-trim, parameter caching |
| **NodeCreationHelper** | Smart node creation with debouncing |
| **ResourceBrowserManager** | Sound/Creature browser dialogs, recent items persistence |
| **KeyboardShortcutManager** | Data-driven keyboard shortcuts |
| **DialogSearchService** | Single-file search via DlgSearchProvider |
| **ModuleDirectoryResolver** | Resolves module directory for module-wide search; prioritizes `--mod` path over file-derived path |
| **DebugAndLoggingHandler** | Log export, scrap operations |
| **WindowPersistenceManager** | Window/panel persistence |

### Conversation Simulator

| Service | Purpose |
|---------|---------|
| **ConversationSimulatorViewModel** | Core conversation state and properties (4 partials) |
| **ConversationSimulatorViewModel.ConversationFlow** | StartConversation, AdvanceConversation, SelectReply |
| **ConversationSimulatorViewModel.CoverageAnalysis** | Path tracking, entry/reply coverage calculation. Builds both a full-subtree reply map (`CollectRepliesUnderNode`) and a direct-child map (`CollectDirectReplies`) per start entry (#482) |
| **ConversationSimulatorViewModel.Navigation** | Back/Previous button (#2524). Navigation history stack of `NavigationSnapshot`; `GoBack`/`CanGoBack`/`PushNavigationSnapshot`/`ResetNavigationHistory` |
| **ConversationManager** | Low-level dialog traversal logic |
| **CoverageTracker** | Persists visited node tracking per dialog file. `GetCoverageStats` returns per-entry direct-child coverage alongside subtree coverage; reports per-entry totals even for never-visited files (0/N not 0/0) (#482) |

The start-entry selection menu shows dual coverage per entry: `(x/y direct, x/y all)`. The 4 TTS toggles (TtsEnabled, TtsRate, AutoSpeak, AutoAdvance) persist via SettingsService/EditorPreferencesService and are restored on simulator reopen (#1570).

Back navigation (#2524): `SelectReply` pushes a `NavigationSnapshot` (`_isSelectingRootEntry`, `_currentEntry`, a copy of `_currentReplies`, `_pathDepth`, `_selectedReplyIndex`, `HasEnded`) before every forward transition; `StartConversation` clears the stack. `GoBack` pops and restores that state, clears ended/loop flags (so a leaf can be re-entered), and rebuilds the display with `_suppressAutoSpeak` set so restore never re-speaks. Coverage is preserved — Back only restores navigation position, it does not un-record visited nodes.

TTS stop/auto-advance coupling (#2523): `ITtsService.Stop()` fires `SpeakCompleted` synchronously on Windows/espeak/say (Piper is silent). `StopSpeaking` — and `GoBack` before its own `Stop()` — arms `_userStoppedSpeaking`, which `OnTtsSpeakCompleted` checks first to suppress auto-advance and clear any pending PC-reply advance. The flag is cleared at each fresh speak so a silent Piper stop can't leave it stuck.

```mermaid
sequenceDiagram
    participant UI as SimulatorWindow
    participant VM as ConversationSimulatorViewModel
    participant TTS as ITtsService
    participant CM as ConversationManager

    UI->>VM: SelectReply(index)
    VM->>VM: Record coverage
    alt AutoSpeak enabled
        VM->>TTS: Speak(PC reply)
        TTS-->>VM: SpeakCompleted
    end
    VM->>CM: GetNextEntry(reply)
    CM-->>VM: Next NPC entry
    VM->>VM: Update NpcText, Replies
    alt AutoSpeak enabled
        VM->>TTS: Speak(NPC text)
        TTS-->>VM: SpeakCompleted
        alt user did not press Stop/Back
            alt AutoAdvance + single reply
                VM->>VM: SelectReply(0)
            end
        end
    end
```

Back / Stop path:

```mermaid
sequenceDiagram
    participant UI as SimulatorWindow
    participant VM as ConversationSimulatorViewModel
    participant TTS as ITtsService

    UI->>VM: GoBack()  (or StopSpeaking)
    VM->>VM: arm _userStoppedSpeaking
    VM->>TTS: Stop()
    TTS-->>VM: SpeakCompleted (sync on Win/espeak/say)
    VM->>VM: suppress auto-advance, clear pending PC-reply
    VM->>VM: pop NavigationSnapshot, restore state (suppressAutoSpeak)
```

### Text-to-Speech (v0.1.80+)

| Service | Purpose |
|---------|---------|
| **ITtsService** | Platform-agnostic TTS interface |
| **WindowsTtsService** | Windows TTS via System.Speech.Synthesis |
| **EspeakTtsService** | Linux TTS via espeak-ng command |
| **MacOsSayTtsService** | macOS TTS via `say` command |
| **PiperTtsService** | Neural TTS via Piper (cross-platform) |
| **TtsServiceFactory** | Creates platform-appropriate TTS service |

All command-line TTS backends (Espeak / MacOsSay / Piper) and the external-editor / Manifest launch paths build process arguments via `ProcessStartInfo.ArgumentList` (per-token, no shell escaping) so spoken text and paths with spaces or shell metacharacters pass verbatim (#2260). Each command service exposes a pure `static BuildArguments(...)` returning the token list for unit testing.

The simulator routes text through `Radoub.Formats.Tokens.TokenParser.GetSpeechText` before speaking (#1570): markup tags are stripped but inner content of highlight/color tokens is kept; standard tokens resolve via `TokenDefinitions.SpeechPlaceholders` (names → "Adventurer", pronouns → they/them/their, gendered nouns → neutral nouns; descriptive tokens fall back to the literal token name); custom tokens are dropped. The map covers both case variants of each gendered token.

```mermaid
graph TD
    F[TtsServiceFactory] --> |Windows| W[WindowsTtsService]
    F --> |macOS| M{say available?}
    M --> |Yes| S[MacOsSayTtsService]
    M --> |No| E1[EspeakTtsService]
    F --> |Linux| E2[EspeakTtsService]
    F --> |Piper configured| P[PiperTtsService]
    F --> |Other| N[NullTtsService]

    W --> I[ITtsService]
    S --> I
    E1 --> I
    E2 --> I
    P --> I
    N --> I
```

**ITtsService Interface**:
- `Speak(text, voiceName, rate)` - Speak text with optional voice and rate
- `Stop()` - Cancel current speech
- `SpeakCompleted` event - Fired when speech finishes
- `IsSpeaking`, `IsAvailable` - Status properties
- `GetVoiceNames()` - Available system voices

### Supporting Services

| Service | Purpose |
|---------|---------|
| **SettingsService** | Settings coordinator, delegates to sub-services. Theme/font properties removed from `ISettingsService` (#2006) — now in `RadoubSettings`. `DeferredAutoDetectPaths()` added (#2024) — ResourcePathDetector moved from constructor to `OnWindowOpened`. `ExternalEditorPath`/`ManifestPath` migrated onto shared `RadoubSettings.CodeEditorPath`/`ManifestPath` (#2357) — `EditorPreferencesService` passes through; one-time `SettingsPathMigration.AdoptLegacyIfSharedEmpty` on load; local keys no longer written |
| **UnifiedLogger** | Session-based logging with path sanitization |
| **ThemeManager** | Theme loading via `ApplySharedTheme()`; re-applies on window activation (#2006) |
| **GameResourceService** | NWN resource resolution |
| **ScriptService** | Script file lookup and caching |
| **SoundService** / **AudioService** | Sound playback |

### SettingsService Sub-Services (v0.1.148+)

SettingsService delegates to specialized sub-services for single responsibility:

| Sub-Service | Responsibility |
|-------------|----------------|
| **RecentFilesService** | Recent files MRU list |
| **UISettingsService** | Scrollbar, UI preferences (font size/family moved to `RadoubSettings` in #2006), `ShowNodeIndexNumbers` toggle (#2035) |
| **WindowLayoutService** | Window position and panel layout |
| **SpeakerPreferencesService** | NPC speaker visual preferences (colors, shapes) |
| **ParameterCacheService** | Script parameter cache configuration |
| **LoggingSettingsService** | Log retention, log level, debug window visibility |
| **ModulePathsService** | Module paths MRU list management |
| **EditorPreferencesService** | Auto-save, NPC coloring, confirmations, simulator, script editor, spell check |

All sub-services are DI-registered as Singletons and injected into SettingsService constructor.

### Sound Browser Services (v0.1.106+, overhauled v0.1.162)

| Service | Purpose |
|---------|---------|
| **SoundScanner** | File system, HAK, and BIF archive scanning for WAV files |
| **SoundCache** | Thread-safe singleton for HAK/KEY/BIF caching |
| **SoundExtractor** | Temp extraction and validation of archived sounds |
| **SoundFilterService** | Mono/text search filtering (extracted from SoundBrowserWindow for testability) |
| **SoundValidator** | WAV format analysis — mono/stereo, sample rate, ADPCM detection |

**Source Labels** (v0.1.162):
| UI Label | Source | Default |
|----------|--------|---------|
| User Files | Override/sounds in user docs folder | On |
| HAK Files | Module HAK archives | On |
| Base Game | KEY/BIF base game data (slower) | Off |

**Filter Persistence**: Mono-only and source checkboxes persist in `~/Radoub/Parley/settings.json` via `SoundBrowserMonoOnly` and `SoundBrowserInclude*` settings.

**Validation Flow**: Loose files pre-validated at scan time (`SoundValidator.IsMonoWav`). HAK/BIF sounds start as `ChannelUnknown=true`, validated on selection. After validation, list item display updates in-place via `RefreshSoundListItem`.

**Audio Playback** (`Radoub.UI/Services/AudioService.cs`): Non-PCM WAV formats (IMA ADPCM, DviAdpcm) auto-converted to PCM via `WaveFormatConversionStream` before `WaveOutEvent` playback.

```mermaid
graph TD
    SBW[SoundBrowserWindow] --> SF[SoundFilterService]
    SBW --> SS[SoundScanner]
    SBW --> SE[SoundExtractor]
    SF --> |filters| SFI[SoundFileInfo list]
    SS --> SC[SoundCache]
    SE --> SC
    SC --> |HAK| ERF[ErfReader]
    SC --> |KEY| KR[KeyReader]
    SC --> |BIF| BR[BifReader]
```

**Models** (`Models/Sound/`):
- `SoundFileInfo` - Sound metadata (path, source, mono status, archive info)
- `BifSoundInfo` - BIF sound reference (ResRef, path, table index)
- `HakCacheEntry` / `KeyCacheEntry` - Cache entries with timestamps

---

## TreeView Models


### View Synchronization

| Service | Purpose |
|---------|---------|
| **DialogChangeEventBus** | Pub/sub event system for TreeView/FlowView sync |
| **TreeViewDragDropService** | Drag-drop validation and positioning logic |

**DialogChangeEventBus** (v0.1.71+):
- Singleton pattern for decoupled event publishing
- Events: `NodeAdded`, `NodeDeleted`, `NodeMoved`, `NodeModified`, `DialogRefreshed`, `NodeCollapsed`/`NodeExpanded`
- MainWindow subscribes to refresh FlowView panels on changes
- Enables TreeView operations to notify FlowView without tight coupling
- **`DialogChangeKind`** (v0.1.166+, #2032): `Structural` (default) vs `TextOnly`. `TextOnly` signals to subscribers that only a node's displayed text/property changed — views should repaint the affected node in place (via `TreeViewSafeNode.NotifyTextChanged()`) instead of rebuilding. Prevents focus loss when text edits trigger auto-save.

**TreeViewDragDropService** (v0.1.71+):
- Validates drop operations (type rules, descendant checks, link rejection)
- Calculates insert positions (Before/After/Into)
- Returns `DropValidationResult` with IsValid, ErrorMessage, InsertIndex
- Parent-assignment rules (NPC/PC alternation, root-drop legality) delegated to shared `DialogDragDropValidator` (v0.1.166+, #2060)
- Parent resolution, sibling-insert index math, and the circular-reference check all delegate to `DialogDragDropValidator` (#2109) — `GetParentNode` → `ResolveParent`, `GetSiblingIndex` → `GetSiblingInsertIndex`, descendant check → `IsDescendant`. Dead `GetParentNodeForDialogNode`/`GetSiblingIndexForDialogNode`/`FindParentTreeNode` removed; the old `IsDescendantOf` tree-walk (only caught self) replaced by the shared graph walk.
- Works with `NodeOperationsManager.MoveNodeToPosition()` for execution
- **`NotifyDropCompleted()`** fires `DropCompleted` event consumed by `MainWindow.OnDragDropCompleted` → `MoveNodeToPosition`. Restored in v0.1.166 after #463 refactor left the dispatch silently broken (`OnTreeViewDrop` returned a tuple the Avalonia routed-event dispatcher discarded).

**DialogDragDropValidator** (v0.1.166+, #2060; fully unified #2109):
- Shared, view-agnostic owner of all DialogNode-level drag-drop topology. Both TreeView and FlowView are thin adapters mapping their node wrappers onto this API.
- Reparent decisions: `ValidateReparent` covers "drop as child of target" (Into) and "drop to root" (`target == null`) — NPC/PC alternation, self-drop guard, circular-reference detection. Returns `DropValidationResult { IsValid, TargetKind (Node/Root/Invalid), RejectReason }`.
- Topology helpers (#2109): `ResolveParent(node, dialog)` (null = root), `AreSiblings(a, b, dialog)`, `ResolveSiblingReorder(dragged, target, dialog)` → `SiblingReorderResult { Found, Parent, FromIndex, ToIndex }`, `GetSiblingInsertIndex(target, parent, dialog, insertAfter)`, and public `IsDescendant(source, possibleDescendant)`.
- FlowView's `AreSiblings`/`ExecuteSiblingReorder` and TreeView's `GetParentNode`/`GetSiblingIndex` now delegate here — sibling-reorder rules can no longer drift between views.

**DropZoneHeightService** (v0.1.174+, #2382):
- Pure helper for the TreeView drop-zone calc. An expanded `TreeViewItem.Bounds.Height` includes its child subtree, which pushed the header row into the top-20% "Before" zone and rejected valid Into/Before drops onto expanded threads.
- `ResolveZoneHeight(fullItemHeight, headerHeight?)` returns the header height (the `PART_LayoutRoot` Border) when valid, else the full bounds. `TreeViewUIController` resolves the header part and feeds this into `CalculateDropPosition`.

**PropertyFlushGuard** (v0.1.174+, #2382):
- Guards `MainWindow.SaveCurrentNodeProperties` against cross-node data loss. After a drag-drop refresh the TreeView could restore selection to a sibling while the property panel still displayed the dragged node; the next flush wrote the displayed text onto the wrong node (e.g. "No" became "Yes").
- `PopulatePropertiesPanel` records `_lastPopulatedNode`; `ShouldFlush(selectedNode, lastPopulatedNode)` returns true only when both refer to the same DialogNode instance, so a flush is refused when the panel is out of sync with the selection.

**TreeRefreshCoordinator lazy-load fix** (v0.1.175+, #2392):
- Root-cause companion to PropertyFlushGuard. `FindTreeViewNodeRecursive` searched only materialized tree children; children are lazy-loaded (#82), so a node reparented under a *collapsed* ancestor was not yet built and the fallback chain selected a sibling instead.
- Fix forces `parent.PopulateChildren()` at each level before descending, so the moved node is found regardless of expansion state. Mirrors the search-navigation traversal fix (#1842).

**PanelWidthClamper** (v0.1.166+, #2049):
- Static helper that clamps a stored flowchart panel width to `[200, windowWidth - 400]`
- Reset-if-invalid: width `< 100` or `> 95% of window` → defaults to `50% of window`
- Applied on restore and on save so corrupt `FlowchartPanelWidth` settings cannot survive a session

### TreeView Node Models

**Files** (`Models/`):

| File | Lines | Purpose |
|------|-------|---------|
| **TreeViewSafeNode.cs** | 473 | Core node wrapper and subclasses |
| **TreeViewNodePopulator.cs** | 123 | Lazy loading and child population |
| **TreeViewValidation.cs** | 53 | Unreachable sibling detection |

**Classes**:

| Model | Purpose |
|-------|---------|
| **TreeViewSafeNode** | Wrapper for DialogNode with circular reference protection |
| **TreeViewSafeLinkNode** | Link node for IsLink=true pointers (terminal, no children) |
| **TreeViewRootNode** | ROOT node representing the dialog file |
| **TreeViewPlaceholderNode** | Placeholder for lazy loading |

**TreeViewSafeNode Features**:
- Lazy loading via `IsExpanded` setter (delegates to `TreeViewNodePopulator`)
- Terminal node detection (`[END DIALOG]` vs `[CONTINUE]`)
- Depth limit: 250 levels max (`TreeViewNodePopulator.MaxDepth`)
- `IndexPrefix` property — computes `[E5]`/`[R12]` from the node's position in `Dialog.Entries`/`Dialog.Replies` via `Dialog.GetNodeIndex()` (#2035)

**TreeViewValidation**:
- `CalculateUnreachableSiblings()` - Detects NPC entries unreachable due to prior unconditional sibling

---

## Data Flow: Write Path

```mermaid
sequenceDiagram
    participant UI as MainWindow
    participant VM as MainViewModel
    participant DFS as DialogFileService
    participant DP as DialogParser
    participant DW as DialogWriter

    UI->>VM: OnSaveClick
    VM->>VM: Pre-save validation
    VM->>DFS: SaveToFileAsync
    DFS->>DP: WriteToFileAsync
    DP->>DW: CreateDlgBuffer
    DW->>DW: ConvertDialogToGff
    DW->>DW: CreateAuroraCompatibleGffStructures
    DW->>DW: WriteBinaryGff
    DW-->>DP: Binary buffer
    DP-->>DFS: Success
    DFS-->>VM: Complete
```

### Key DialogWriter Methods

**Field Creation**:
- `CreateRootFields()` - 9 BioWare root fields
- `CreateSingleEntryFields()` - 12 fields per entry
- `CreateSingleReplyFields()` - 11 fields per reply
- `CreatePointerFields()` - 4 fields per pointer

**Binary Writing**:
- `WriteBinaryGff()` - Main binary serialization
- `WriteFieldIndices()` - Aurora field index format
- `WriteListIndices()` - 7 list sections required

---

## Data Flow: Read Path

```mermaid
sequenceDiagram
    participant UI as MainWindow
    participant VM as MainViewModel
    participant DFS as DialogFileService
    participant DP as DialogParser
    participant GBR as GffBinaryReader
    participant DB as DialogBuilder

    UI->>VM: OnOpenClick
    VM->>DFS: LoadFromFileAsync
    DFS->>DP: ParseFromFileAsync
    DP->>GBR: ParseGffHeader
    GBR->>GBR: ParseFields, ParseStructs, ParseLabels
    GBR-->>DP: GFF components
    DP->>DB: BuildDialogFromGffStruct
    DB->>DB: BuildDialogNodeFromStruct
    DB->>DB: BuildDialogPtrFromStruct
    DB-->>DP: Dialog object
    DP-->>DFS: Dialog
    DFS-->>VM: Dialog loaded
```

---

## Data Flow: Delete Path

```mermaid
sequenceDiagram
    participant VM as MainViewModel
    participant NOM as NodeOperationsManager
    participant SM as ScrapManager
    participant ONM as OrphanNodeManager

    VM->>VM: Save undo state
    VM->>NOM: DeleteNode
    NOM->>NOM: CheckForIncomingLinks
    NOM->>NOM: CollectNodeAndChildren
    NOM->>SM: AddToScrap
    NOM->>ONM: IdentifyOrphanedLinkChildren
    NOM->>NOM: DeleteNodeRecursive
    NOM->>NOM: RecalculatePointerIndices
    NOM->>ONM: RemoveOrphanedPointers
    NOM->>ONM: RemoveOrphanedNodes
    NOM-->>VM: Complete
    VM->>VM: CoordinatedRefreshAndSelect(sibling)
```

**Key Points**:
- Nodes added to scrap BEFORE deletion
- Shared nodes preserved (multiple incoming links)
- Child links (`IsLink=true`) do NOT prevent orphaning
- Orphaned nodes collected and added to scrap

---

## Data Flow: Paste Path

```mermaid
sequenceDiagram
    participant VM as MainViewModel
    participant POM as PasteOperationsManager
    participant IM as IndexManager

    VM->>VM: Save undo state
    VM->>POM: PasteAsDuplicate
    POM->>POM: Validate type compatibility
    alt Paste to ROOT
        POM->>POM: PasteToRoot
        POM->>POM: Convert NPC Reply → Entry if needed
        POM->>POM: Add to dialog.Entries
        POM->>POM: Create start pointer
    else Paste to Parent
        POM->>POM: PasteToParent
        POM->>POM: Add to Entries/Replies
        POM->>POM: Create pointer from parent
    end
    POM->>IM: RecalculatePointerIndices
    POM-->>VM: PasteResult
```

**Type Validation**:
- Entry→Reply alternation enforced (Aurora requirement)
- PC Reply cannot be pasted to ROOT
- NPC Reply auto-converted to Entry at ROOT

---

## Data Flow: Scrap Restoration

```mermaid
sequenceDiagram
    participant VM as MainViewModel
    participant SM as ScrapManager
    participant IM as IndexManager

    VM->>VM: Save undo state
    VM->>SM: RestoreFromScrap
    SM->>SM: Validate dialog loaded
    SM->>SM: Validate parent selected
    SM->>SM: GetNodeFromScrap
    SM->>SM: Validate type compatibility
    SM->>SM: Add to Entries/Replies list
    SM->>SM: Create pointer to restored node
    SM->>IM: RecalculatePointerIndices
    SM->>SM: RemoveFromScrap (after success)
    SM-->>VM: RestoreResult
```

---

## Data Flow: Undo/Redo

```mermaid
sequenceDiagram
    participant VM as MainViewModel
    participant UM as UndoRedoService
    participant SM as ScrapManager

    VM->>UM: PopUndo
    UM-->>VM: Previous state JSON
    VM->>VM: RebuildDialogFromJson
    VM->>SM: RemoveRestoredNodes
    SM->>SM: Compare scrap vs current dialog
    SM->>SM: Remove entries matching restored nodes
    VM->>VM: Refresh tree and UI
```

**Key Points**:
- After undo restores deleted nodes, scrap entries are cleaned up
- Only removes scrap entries for the current file

---

## Flowchart System

```mermaid
graph LR
    D[Dialog] --> C[DialogToFlowchartConverter]
    C --> FG[FlowchartGraph]
    FG --> A[FlowchartGraphAdapter]
    A --> GP[GraphPanel]
```

**Components**:
- `FlowchartNode` - Node view model (id, type, text, speaker, conditions, actions, `IndexPrefix` derived from `Id` (#2035))
- `FlowchartEdge` - Edge between nodes (source, target, conditional, link)
- `FlowchartGraph` - Graph container (nodes dictionary, edges list)
- `DialogToFlowchartConverter` - Dialog → FlowchartGraph transformation

**Node Types**:
- `Entry` - NPC dialog
- `Reply` - PC response
- `Link` - Visual link to existing node

**Collapse/Expand** (v0.1.71+):
- `FlowchartGraph.CollapsedNodes` - HashSet tracking collapsed node IDs
- `FlowchartPanelViewModel` manages collapse state
- Double-click node or use toolbar buttons to toggle
- Child count indicators show hidden children

**Configurable Node Width** (v0.1.159+):
- `UISettingsService.FlowchartNodeWidth` (100-400px, default 200)
- `FlowchartPanelViewModel` exposes computed properties: `NodeWidth`, `NodeMinWidth` (60%), `NodeTextMaxWidth` (width - 20)
- AXAML binds via `RelativeSource AncestorType=UserControl` (same pattern as `NodeMaxLines`)
- `FlowchartExportService.ExportToPngAsync()` renders the current graph panel (SVG export removed in #2024)
- Settings slider in `SettingsWindow.axaml` with live preview via `SettingsChanged` event

**Drag-Drop** (v0.1.159+):
- `FlowchartPanel.axaml.cs` handles drag gestures (5px threshold, left-click)
- **Sibling reorder**: `NodeOperationsManager.ReorderSibling()` — remove-at/insert-at within parent's `Pointers` or `Dialog.Starts`
- **Reparent**: delegates to existing `MoveNodeToPosition()` with Entry↔Reply alternation validation
- Circular reference prevention via descendant check
- Link nodes can be dragged (moves the pointer, not the target node)
- Cursor feedback: `DragMove` for siblings, `DragLink` for valid reparent, `No` for invalid
- Events route through `FlowchartManager` for all 3 layout modes → `MainWindow` → `MainViewModel`

**FlowchartManager** (v0.1.73+, 5 partials):
- `FlowchartManager.cs` - Base constructor, state tracking, callbacks for events
- `FlowchartManager.Layout.cs` - Layout mode switching (Floating, Side-by-Side, Tabbed)
- `FlowchartManager.PanelSync.cs` - Flowchart panel update and dialog change sync
- `FlowchartManager.Export.cs` - PNG export functionality (SVG removed in #2024)
- `FlowchartManager.NodeSync.cs` - Node click ↔ tree selection sync, keyboard parity, drag-drop event routing

**View Synchronization**:
- `DialogChangeEventBus` notifies FlowView of TreeView changes
- `FlowchartManager` subscribes and refreshes all FlowView panels (floating, embedded, tabbed)
- Selection sync: clicking TreeView node highlights in FlowView and vice versa
- Drag-drop: `SiblingReorderRequested` and `ReparentRequested` events flow through FlowchartManager → MainWindow → MainViewModel

---

## Token System (v0.1.113+)

NWN color token parsing and rendering for dialog text.

**Components** (`Radoub.Formats/Tokens/`):
- `TokenParser` - Parses `<c###>` color tags and `</c>` close tags
- `TokenTextBlock` - Avalonia control for rendering colored text segments
- `CustomTokenConfigLoader` - Loads user-defined custom (non-color) tokens (v0.1.162+)
- `CustomTokenConfig` / `CustomTokenDefinition` - Models for standalone and paired custom tokens

**UI Components** (`Views/`):
- `TokenSelectorWindow` - Token insertion dialog with Standard, Highlight, Custom Tokens, and Custom Colors tabs
  - Exists in both `Radoub.UI` (shared, used by Manifest) and `Parley` (`DialogEditor.Views`) — tech debt duplication

**User Configuration**:
- `~/Radoub/token-colors.json` - User-defined color definitions
- `~/Radoub/custom-tokens.json` - User-defined custom tokens (standalone or paired CUSTOM tags)

**Custom Token Config Format** (v0.1.162+):
```json
{
  "tokens": [
    { "name": "Label", "type": "standalone", "tag": "<CUSTOM500>" },
    { "name": "Wrap", "type": "paired", "openTag": "<CUSTOM2001>", "closeTag": "<CUSTOM2000>" }
  ]
}
```
- Tags must match `<CUSTOM\d+>` pattern
- Loader validates: duplicate names, missing fields, invalid tag syntax — skips invalid entries with warning
- Shared across all tools (Parley, Manifest)

**Keyboard Shortcut**:
- **Ctrl+T** - Open Token Selector for quick token insertion

**Token Types**:
| Type | Examples | Purpose |
|------|----------|---------|
| Standard | `<FullName>`, `<FirstName>` | Character name substitution |
| Highlight | `<StartAction>`, `<StartCheck>` | Visual highlighting in dialog |
| Color | `<c###>` | RGB color (ASCII characters) |
| Custom (standalone) | `<CUSTOM500>` | User-defined variable placeholder |
| Custom (paired) | `<CUSTOM2001>...text...<CUSTOM2000>` | User-defined text wrapping |

---

## SettingsWindow Controllers (v0.1.105+)

SettingsWindow code-behind is organized into section-specific controllers in `Views/Controllers/`:

| Controller | Responsibility |
|------------|----------------|
| **ResourcePathsController** | Game paths, module paths, TLK settings |
| ~~**ThemeSettingsController**~~ | Deleted (#2006) — theme/font settings moved to Trebuchet's RadoubSettings |
| **DictionarySettingsController** | Primary language, custom dictionaries |
| **UISettingsController** | Font, scrollbar, NPC coloring, spell check |
| **LoggingSettingsController** | Log level, retention, debug panel |
| **AutoSaveSettingsController** | Auto-save enabled state and interval |
| **ParameterCacheController** | Cache settings, stats, clear cache |

**Pattern**: Each controller receives Window reference and `Func<bool> isInitializing`:

```csharp
_uiController = new UISettingsController(this, () => _isInitializing);
```

**Delegation**: SettingsWindow event handlers delegate to controllers:

```csharp
private void OnFontSizeChanged(object? sender, RangeBaseValueChangedEventArgs e)
    => _uiSettingsController?.OnFontSizeChanged(sender, e);
```

**Result**: SettingsWindow.axaml.cs reduced from 1,904 to 449 lines.

---

## Usage Guidelines

### Before Adding New Logic

1. Check this architecture map for correct location
2. DO NOT add business logic to MainViewModel - it is **closed for new logic**
3. Create new service/manager instead
4. Controllers go in `Views/Helpers/` for UI coordination
5. Add logging to confirm code executes in right place
6. Run regression tests before committing

### Before Adding New Services

1. If the service needs testability or DI, define an interface in `Services/Interfaces/`
2. Register in `Program.ConfigureServices()` as Singleton
3. Resolve via `MainWindowServices` constructor or `Program.Services`
4. Add mock implementation for unit testing

### Before Adding New Controllers

1. Place in `Views/Helpers/`
2. Accept dependencies via constructor (Window, services, callbacks)
3. Add unit tests in `Parley.Tests/Controllers/`
4. Register in `MainWindowControllers` container

### Before Adding New Write Logic

1. Check DialogWriter first - most write logic is there
2. Verify field counts match Aurora spec
3. Test round-trip (save → load → verify)

### Before Adding New Read Logic

1. Check GffBinaryReader first
2. Check DialogBuilder for model construction
3. Verify structs vs fields - don't confuse them
4. Test with multiple DLG files

### Before Adding New UI Logic

1. Check if controller already exists in `Views/Helpers/`
2. Consider creating controller instead of adding to MainWindow partial
3. MainViewModel should only coordinate state
4. Use `_services` and `_controllers` containers for access

---

## Search System (v0.1.155+)

Single-file and module-wide search for dialog content, scripts, metadata.

### Components

| Component | Location | Purpose |
|-----------|----------|---------|
| **DialogSearchService** | `Services/` | Single-file search and replace orchestration |
| **SearchBar** | `Controls/` | Inline search UI (Ctrl+F) |
| **ModuleSearchWindow** | `Views/` | Module-wide search UI (Ctrl+Shift+F) |

### Single-File Search (Ctrl+F)

```mermaid
sequenceDiagram
    participant U as User
    participant SB as SearchBar
    participant DSS as DialogSearchService
    participant DSP as DlgSearchProvider
    participant MW as MainWindow

    U->>SB: Ctrl+F → type query
    SB->>SB: Debounce (300ms)
    SB->>DSS: Search(filePath, criteria)
    DSS->>DSP: Search(gff, criteria)
    DSP-->>DSS: SearchMatch[]
    DSS-->>SB: Match count
    U->>SB: Enter / Shift+Enter
    SB->>DSS: NextMatch() / PreviousMatch()
    DSS-->>SB: Current match
    SB-->>MW: NavigateToMatch event
    MW->>MW: NavigateToDialogNode()
    MW->>MW: FindTreeNodeByReference() → ExpandToNode() → Select
```

**SearchBar features**:
- Field filter ComboBox (Content, Identity, Script, Metadata)
- Regex and case-sensitive options
- `FindControl<T>()` resolution (required for TabItem deferred content)
- Enter/Shift+Enter for next/previous, Escape to dismiss
- Status bar shows matched field name and text preview

**DialogSearchService**:
- Re-reads file from disk on each search (captures unsaved state)
- Wraps `DlgSearchProvider` from `Radoub.Formats.Search`
- `NextMatch()` / `PreviousMatch()` with wraparound

### Module-Wide Search (Ctrl+Shift+F)

```mermaid
sequenceDiagram
    participant U as User
    participant MSW as ModuleSearchWindow
    participant MSS as ModuleSearchService
    participant SPF as SearchProviderFactory

    U->>MSW: Ctrl+Shift+F → enter query
    MSW->>MSS: ScanModuleAsync(path, criteria, progress, token)
    MSS->>MSS: DiscoverFiles(.dlg)
    loop Each .dlg file
        MSS->>SPF: GetProvider(ResourceTypes.Dlg)
        SPF-->>MSS: DlgSearchProvider
        MSS->>MSS: SearchSingleFile()
        MSS-->>MSW: IProgress<ScanProgress>
    end
    MSS-->>MSW: ModuleSearchResults
    MSW->>MSW: DisplayResults (TreeView: File → Matches)
    U->>MSW: Double-click result
    MSW->>MSW: Launch new Parley instance (--file arg)
```

**ModuleSearchWindow features**:
- Progress reporting (phase, current file, file count, match count)
- CancellationToken support for mid-search cancel
- TreeView results: file nodes (with count) → match nodes (with preview)
- Parse errors shown as separate nodes
- FileTypeFilter forced to `.dlg` for Parley

### Keyboard Shortcuts

| Shortcut | Phase | Handler |
|----------|-------|---------|
| `Ctrl+F` | Tunneling | `OnFind()` — show SearchBar |
| `F3` | Bubbling | `OnFindNext()` — next match |
| `Shift+F3` | Bubbling | `OnFindPrevious()` — previous match |
| `Ctrl+Shift+F` | Bubbling | `OnSearchModule()` — open ModuleSearchWindow |
| `Ctrl+H` | Tunneling | `OnFindReplace()` — show SearchBar with replace row |

**Tunneling phase** for Ctrl+F intercepts before TextBox consumes the keystroke.

### Replace

Find & Replace for single-file and module-wide contexts.

**Single-file replace** (Ctrl+H):

| Component | Purpose |
|-----------|---------|
| `SearchBar` | Replace row (hidden by default, toggled with Ctrl+H). Replace / Replace All buttons. |
| `DialogSearchService.ReplaceCurrent()` | Replace current match in the loaded file |
| `DialogSearchService.ReplaceAll()` | Replace all matches in the loaded file |
| `SearchBar.FileModified` | Event fired after replace; triggers file reload in MainWindow |

**Module-wide replace** (ModuleSearchWindow):

| Component | Purpose |
|-----------|---------|
| Replace text box | Replacement string input |
| Replace All / Replace Selected | Buttons invoking `BatchReplaceService` from Radoub.UI |

**Keyboard integration**:
- `Ctrl+H` — tunneling binding in `KeyboardShortcutManager`, calls `OnFindReplace()` on `IKeyboardShortcutHandler`
- `Edit > Replace...` menu item in MainWindow

### Tree Navigation

`NavigateToDialogNode()` in `MainWindow.MenuHandlers.cs`:
1. Extract `DlgMatchLocation` (node type + index)
2. Look up `DialogNode` from `Entries`/`Replies` by index
3. `FindTreeNodeByReference()` — recursive, calls `PopulateChildren()` to force lazy-load
4. `ExpandToNode()` — marks all ancestors `IsExpanded=true`
5. Select node in TreeView, update status bar with match details

---

## See Also

- [Parley-Developer-Testing](Parley-Developer-Testing) - Testing guide
- [Parley-Developer-Delete-Behavior](Parley-Developer-Delete-Behavior) - Delete operation details
- [Parley-Developer-CopyPaste](Parley-Developer-CopyPaste) - Clipboard operations
- [Parley-Developer-Scrap-System](Parley-Developer-Scrap-System) - Orphan and scrap handling

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2026-07-20* <!-- PR #2656 (#2655 sprint, #2515): MainWindow.FileHandlers ShowSaveAsDialogAsync now uses shared Radoub.UI SaveBlueprintWindow (Extensions [dlg], Context ParleyScriptBrowserContext built as DialogBrowserController does, DefaultResRef = filename-without-ext or "new_dialog"). Removes the 2025-10-23 hang workaround (FilePickerSaveOptions had been stripped to bare minimum to dodge an OS-picker hang) plus the now-unneeded StorageProvider null-guard and the dead Avalonia.Platform.Storage using. Parley previously had NO module-default save location at all, so this is genuinely new behavior, not merely a workaround removal — ParleyScriptBrowserContext.CurrentFileDirectory falls back to RadoubSettings.CurrentModulePath (incl .mod working-dir resolution), so a brand-new dialog defaults to the module. ValidateFilenameAsync is KEPT as the authoritative post-dialog gate: the dialog validates charset + length<=16 while Parley's check is length-only, so the dialog is a strict superset and a dialog-accepts-then-Parley-rejects path is unreachable. SaveCurrentNodeProperties/SaveDialogAsync/PopulateRecentFilesMenu and the try/catch are unchanged. | prior: PR #2652 (#2524/#2523 sprint): #2524 Back button (ConversationSimulatorViewModel.Navigation partial, NavigationSnapshot history stack, GoBack/CanGoBack, _suppressAutoSpeak on restore, coverage preserved); #2523 TTS Stop halts playback cross-platform (_userStoppedSpeaking armed in StopSpeaking + GoBack, checked in OnTtsSpeakCompleted; Win/espeak/say fire SpeakCompleted sync, Piper silent; flag cleared at fresh speak). PR #2519 (#2445 sprint): #482 dual coverage (CollectDirectReplies + per-entry direct/subtree in CoverageTracker); #1570 TTS persistence (4 simulator toggles via SettingsService) + TokenParser.GetSpeechText/SpeechPlaceholders; #2521 PropertyAutoSaveService flush guard (Ctrl+D stale-text capture). PR #2388 (#2382 sprint): #2109 full drag-drop unification; #2357 RadoubSettings path passthrough; #2324 DeleteNodeRecursive typed; #2382 DropZoneHeightService + PropertyFlushGuard. PR #2393 (#2392) TreeRefreshCoordinator lazy-load fix. Prior: PR #2323 (#2260) AddNode rollback, UndoManager O(1) trim, TTS ArgumentList -->

