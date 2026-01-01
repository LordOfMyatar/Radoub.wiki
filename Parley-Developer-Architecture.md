# Parley Developer: Architecture

Code organization and data flow paths for Parley's core operations.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Parsers and Writers](#parsers-and-writers)
- [Services and Managers](#services-and-managers)
  - [Conversation Simulator](#conversation-simulator)
  - [Text-to-Speech](#text-to-speech-v0180)
- [TreeView Models](#treeview-models)
  - [View Synchronization](#view-synchronization)
  - [TreeView Node Models](#treeview-node-models)
- [ViewModels and UI](#viewmodels-and-ui)
- [Data Flow: Write Path](#data-flow-write-path)
- [Data Flow: Read Path](#data-flow-read-path)
- [Data Flow: Delete Path](#data-flow-delete-path)
- [Data Flow: Paste Path](#data-flow-paste-path)
- [Data Flow: Scrap Restoration](#data-flow-scrap-restoration)
- [Data Flow: Undo/Redo](#data-flow-undoredo)
- [Plugin System](#plugin-system)
- [Flowchart System](#flowchart-system)
- [MainWindow Organization](#mainwindow-organization-v0191)
- [SettingsWindow Controllers](#settingswindow-controllers-v01105)
- [Usage Guidelines](#usage-guidelines)

---

## Architecture Overview

```mermaid
graph TB
    subgraph UI["UI Layer"]
        MW[MainWindow.axaml.cs]
        SW[SettingsWindow.axaml.cs]
        VM[MainViewModel.cs]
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

    MW --> VM
    VM --> DFS
    VM --> NOM
    VM --> DCS
    DFS --> DA
    DA --> DR
    DA --> DW
    NOM --> ONM
    NOM --> SM
    DCS --> POM
```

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
| **NodeOperationsManager** | Node add/delete/move operations |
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
| **UndoRedoService** | Manages undo/redo state history |
| **ScrapManager** | Manages deleted/scrapped nodes + restoration |
| **ReferenceManager** | Reference counting and pointer detachment |

### MainWindow Services

| Service | Purpose |
|---------|---------|
| **PropertyAutoSaveService** | Auto-save property changes |
| **ScriptParameterUIManager** | Parameter UI row management (v0.1.107: core only) |
| **ParameterValidationService** | Duplicate key validation, theme-aware error colors |
| **ParameterPersistenceService** | UI-to-model sync, auto-trim, parameter caching |
| **NodeCreationHelper** | Smart node creation with debouncing |
| **ResourceBrowserManager** | Sound/Creature browser dialogs |
| **KeyboardShortcutManager** | Data-driven keyboard shortcuts |
| **DebugAndLoggingHandler** | Log export, scrap operations |
| **WindowPersistenceManager** | Window/panel persistence |

### Plugin System

| Service | Purpose |
|---------|---------|
| **DialogContextService** | Singleton providing dialog state to plugins |
| **PluginGrpcServer** | gRPC server hosting plugin services |
| **PluginPanelManager** | Panel registration and lifecycle |
| **PluginUIService** | UI operations for plugins |

### Conversation Simulator

| Service | Purpose |
|---------|---------|
| **ConversationSimulatorViewModel** | Manages dialog walker state and coverage tracking |
| **ConversationManager** | Low-level dialog traversal logic |
| **CoverageTracker** | Persists visited node tracking per dialog file |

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
        alt AutoAdvance + single reply
            VM->>VM: SelectReply(0)
        end
    end
```

### Text-to-Speech (v0.1.80+)

| Service | Purpose |
|---------|---------|
| **ITtsService** | Platform-agnostic TTS interface |
| **WindowsTtsService** | Windows TTS via System.Speech.Synthesis |
| **EspeakTtsService** | Linux TTS via espeak-ng command |
| **MacOsSayTtsService** | macOS TTS via `say` command |
| **TtsServiceFactory** | Creates platform-appropriate TTS service |

```mermaid
graph TD
    F[TtsServiceFactory] --> |Windows| W[WindowsTtsService]
    F --> |macOS| M{say available?}
    M --> |Yes| S[MacOsSayTtsService]
    M --> |No| E1[EspeakTtsService]
    F --> |Linux| E2[EspeakTtsService]
    F --> |Other| N[NullTtsService]

    W --> I[ITtsService]
    S --> I
    E1 --> I
    E2 --> I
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
| **SettingsService** | Application settings persistence |
| **UnifiedLogger** | Session-based logging with path sanitization |
| **ThemeManager** | Theme loading and application |
| **GameResourceService** | NWN resource resolution |
| **ScriptService** | Script file lookup and caching |
| **SoundService** / **AudioService** | Sound playback |

### Sound Browser Services (v0.1.106+)

| Service | Purpose |
|---------|---------|
| **SoundScanner** | File system, HAK, and BIF archive scanning for WAV files |
| **SoundCache** | Thread-safe singleton for HAK/KEY/BIF caching |
| **SoundExtractor** | Temp extraction and validation of archived sounds |

```mermaid
graph TD
    SBW[SoundBrowserWindow] --> SS[SoundScanner]
    SBW --> SE[SoundExtractor]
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
- Events: `NodeAdded`, `NodeDeleted`, `NodeMoved`, `StructureChanged`
- MainWindow subscribes to refresh FlowView panels on changes
- Enables TreeView operations to notify FlowView without tight coupling

**TreeViewDragDropService** (v0.1.71+):
- Validates drop operations (type rules, descendant checks, link rejection)
- Calculates insert positions (Before/After/Into)
- Returns `DropValidationResult` with IsValid, ErrorMessage, InsertIndex
- Works with `NodeOperationsManager.MoveNodeToPosition()` for execution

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

**TreeViewValidation**:
- `CalculateUnreachableSiblings()` - Detects NPC entries unreachable due to prior unconditional sibling

---

## ViewModels and UI

**MainViewModel**: Core state coordinator
- Manages CurrentDialog, SelectedNode
- Coordinates services for operations
- Handles undo/redo state

**MainWindow.axaml.cs**: UI event handling
- Uses container classes for organized service access
- Keyboard shortcuts, menu actions, panel management

### MainWindow Organization (v0.1.91+)

MainWindow dependencies are organized into two container classes:

**MainWindowServices** (`Views/Helpers/MainWindowServices.cs`):
| Category | Services |
|----------|----------|
| Core | Audio, Creature |
| Plugin | Plugin, PluginPanel |
| Property | PropertyPopulator, PropertyAutoSave, ParameterUI, ScriptPreview |
| UI | NodeCreation, ResourceBrowser, KeyboardShortcuts |
| Window | DebugLogging, WindowPersistence, PluginSelectionSync |
| Other | DragDrop, Dialog |

**MainWindowControllers** (`Views/Helpers/MainWindowControllers.cs`):
| Controller | Purpose |
|------------|---------|
| Flowchart | Flowchart layout, export, sync |
| TreeView | TreeView UI interactions |
| ScriptBrowser | Script browser window management |
| ParameterBrowser | Parameter browser and declaration caching |
| Quest | Quest/journal UI |
| FileMenu | File operations |
| EditMenu | Edit operations |

Access pattern: `_services.Audio.Play()`, `_controllers.Flowchart.OpenFloatingFlowchart()`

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
    VM->>VM: RefreshTreeView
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

## Plugin System

```mermaid
sequenceDiagram
    participant Plugin as Python Plugin
    participant Client as ParleyClient
    participant Server as PluginGrpcServer
    participant DCS as DialogContextService
    participant PPM as PluginPanelManager

    Plugin->>Client: Connect (PARLEY_GRPC_PORT)
    Client->>Server: gRPC calls

    alt Register Panel
        Server->>PPM: RegisterPanel
        PPM->>PPM: Create PluginPanelWindow
    end

    alt Get Dialog Data
        Server->>DCS: GetDialogStructure
        DCS-->>Server: nodes[], links[]
        Server-->>Client: Protobuf response
    end

    alt Update Content
        Server->>PPM: UpdatePanelContent
        PPM->>PPM: WebView.LoadHtml
    end
```

**State Synchronization**:
- `DialogContextService` singleton decouples plugins from MainViewModel
- Provides: CurrentDialog, CurrentFileName, SelectedNodeId
- Plugins can subscribe to change events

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
- `FlowchartNode` - Node view model (id, type, text, speaker, conditions, actions)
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
- Child count indicators show hidden children (▼ N / ▶ N)

**FlowchartManager** (v0.1.73+):
- `Views/Helpers/FlowchartManager.cs` - Centralized flowchart UI management
- Layout modes: Floating, Side-by-Side, Tabbed
- PNG/SVG export functionality
- FlowView ↔ TreeView bidirectional sync
- Collapse/expand event handling from FlowView

**View Synchronization**:
- `DialogChangeEventBus` notifies FlowView of TreeView changes
- `FlowchartManager` subscribes and refreshes all FlowView panels (floating, embedded, tabbed)
- Selection sync: clicking TreeView node highlights in FlowView and vice versa

---

## SettingsWindow Controllers (v0.1.105+)

SettingsWindow code-behind is organized into section-specific controllers in `Views/Controllers/`:

| Controller | Lines | Responsibility |
|------------|-------|----------------|
| **ResourcePathsController** | 500 | Game paths, module paths, TLK settings |
| **ThemeSettingsController** | 197 | Theme selection, preview, easter eggs |
| **DictionarySettingsController** | 247 | Primary language, custom dictionaries |
| **PluginSettingsController** | 209 | Plugin list, enable/disable, safe mode |
| **UISettingsController** | 292 | Font, scrollbar, NPC coloring, spell check |
| **LoggingSettingsController** | 116 | Log level, retention, debug panel |
| **AutoSaveSettingsController** | 86 | Auto-save enabled state and interval |
| **ParameterCacheController** | 180 | Cache settings, stats, clear cache |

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
2. DO NOT add business logic to MainViewModel
3. Create new service/manager instead
4. Add logging to confirm code executes in right place
5. Run regression tests before committing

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

1. Check if handler class already exists
2. Consider creating handler instead of adding to MainWindow
3. MainViewModel should only coordinate state

---

## See Also

- [Parley-Developer-Testing](Parley-Developer-Testing) - Testing guide
- [Parley-Developer-Delete-Behavior](Parley-Developer-Delete-Behavior) - Delete operation details
- [Parley-Developer-CopyPaste](Parley-Developer-CopyPaste) - Clipboard operations
- [Parley-Developer-Scrap-System](Parley-Developer-Scrap-System) - Orphan and scrap handling

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2026-01-01*
