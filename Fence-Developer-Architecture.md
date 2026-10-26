# Fence Developer Architecture

Technical documentation for Fence (Merchant/Store Editor) development.

---

## Overview

Fence is a merchant/store editor for Neverwinter Nights. It edits UTM (Store Blueprint) files.

**Status**: Alpha (active development)
**Current Version**: 0.1.19-alpha
**Dependencies**: Radoub.Formats, Radoub.UI

---

## Project Structure

```
Fence/
├── CHANGELOG.md
├── CLAUDE.md (tool-specific guidance)
├── Fence/
│   ├── App.axaml(.cs)
│   ├── Program.cs
│   ├── Commands/ (undo command classes, #2255)
│   │   ├── AddStoreItemsCommand.cs / RemoveStoreItemsCommand.cs
│   │   ├── SetInfiniteCommand.cs / SetResRefCommand.cs
│   │   ├── AddVariableCommand.cs / RemoveVariablesCommand.cs
│   │   └── BuyRestrictionsSnapshot.cs (BuyMode enum + whole-state snapshot)
│   ├── Controls/
│   │   └── StoreItemExtrasPanel.axaml(.cs) (Fence-only companion to shared ItemDetailsPanel)
│   ├── Converters/
│   │   ├── InfiniteToSymbolConverter.cs
│   │   ├── InfiniteDisplayConverter.cs (bool → "Yes ∞" / "No")
│   │   └── StorePanelNameConverter.cs (panel id → display name via StorePanels.GetPanelName)
│   ├── Views/
│   │   ├── MainWindow.axaml(.cs) (core + store property change tracking)
│   │   ├── MainWindow.FileOps.cs (partial - file operations)
│   │   ├── MainWindow.ItemDetails.cs (partial - selection routing + details column visibility)
│   │   ├── MainWindow.ItemPalette.cs (partial - item palette)
│   │   ├── MainWindow.LanguageMenu.cs (partial - TLK language selection)
│   │   ├── MainWindow.Scripts.cs (partial - script browser)
│   │   ├── MainWindow.StoreBrowser.cs (partial - store browser panel)
│   │   ├── MainWindow.StoreOperations.cs (partial - store editing)
│   │   ├── MainWindow.Undo.cs (partial - undo/redo wiring, #2255)
│   │   ├── MainWindow.Variables.cs (partial - variable editing)
│   │   └── SettingsWindow.axaml(.cs)
│   ├── ViewModels/
│   │   ├── StoreItemViewModel.cs
│   │   ├── SelectableBaseItemTypeViewModel.cs
│   │   └── VariableViewModel.cs
│   ├── Services/
│   │   ├── CommandLineService.cs
│   │   ├── SettingsService.cs
│   │   ├── ItemResolutionService.cs (includes ResolvedItemData with SourceLocation)
│   │   └── FenceScriptBrowserContext.cs
│   └── Themes/
│       ├── dark.json
│       ├── light.json
│       ├── fluent-light.json
│       ├── deuteranopia.json
│       ├── protanopia.json
│       └── sea-sick.json
├── Fence.Tests/
└── NonPublic/
```

---

## Architecture

```mermaid
graph TB
    subgraph UI["UI Layer"]
        MW[MainWindow.axaml.cs]
        SW[SettingsWindow.axaml.cs]
        SBP[StoreBrowserPanel]
    end

    subgraph ViewModels["ViewModel Layer"]
        SIV[StoreItemViewModel]
        IVM[ItemViewModel<br/>from Radoub.UI]
        BIV[SelectableBaseItemTypeViewModel]
        VVM[VariableViewModel]
    end

    subgraph Services["Service Layer"]
        IRS[ItemResolutionService]
        IVMF[ItemViewModelFactory]
        SS[SettingsService]
        CLS[CommandLineService]
        FSBC[FenceScriptBrowserContext]
        FSLS[FileSessionLockService]
    end

    subgraph SharedUI["Radoub.UI"]
        TM[ThemeManager]
        IFP[ItemFilterPanel]
        SBW[ScriptBrowserWindow]
        FBPB[FileBrowserPanelBase]
        SPC[SharedPaletteCacheService]
        IIS[ItemIconService]
    end

    subgraph Formats["Radoub.Formats"]
        UR[UtmReader]
        UW[UtmWriter]
        UTIR[UtiReader]
        GDS[IGameDataService]
        BIS[BaseItemTypeService]
    end

    MW --> SIV
    MW --> IVM
    MW --> BIV
    MW --> VVM
    MW --> IRS
    MW --> BIS
    MW --> IVMF
    MW --> IFP
    MW --> IIS
    MW --> FSLS
    MW --> SBP
    SBP --> FBPB
    SW --> SS
    FSBC --> SBW
    IRS --> GDS
    IRS --> UTIR
    BIS --> GDS
    IVMF --> GDS
    MW --> SPC
```

---

## Services

| Service | Purpose |
|---------|---------|
| **ItemResolutionService** | Resolves item data from ResRef with SourceLocation and PropertiesDisplay, calculates prices (language-aware) |
| **ItemViewModelFactory** | From Radoub.UI — resolves display names, properties, equipable slots for palette items |
| **BaseItemTypeService** | Loads base item types from baseitems.2da (from Radoub.Formats since #1987) |
| **SettingsService** | Application settings persistence (singleton) |
| **CommandLineService** | Command-line argument parsing |
| **FenceScriptBrowserContext** | IScriptBrowserContext for shared ScriptBrowserWindow |
| **FileSessionLockService** | File locking to prevent concurrent edits across tool instances |

### ItemResolutionService

Resolves item data from ResRef strings with multi-stage fallback:

```csharp
var itemData = _itemResolutionService.ResolveItem(resRef);
// Returns: DisplayName, BaseItemType, BaseValue, SellPrice, BuyPrice, PropertiesDisplay, SourceLocation
```

**Resolution Order**:

```mermaid
flowchart TB
    Request[Resolve Item ResRef] --> Module
    Module{Module Directory} -->|Found| Load[Load UTI]
    Module -->|Not Found| Override
    Override{Override Folder} -->|Found| Load
    Override -->|Not Found| HAK
    HAK{HAK Files} -->|Found| Load
    HAK -->|Not Found| BIF
    BIF{BIF via KEY} -->|Found| Load
    BIF -->|Not Found| Placeholder[Return Placeholder]
    Load --> Extract[Extract Item Data]
    Extract --> Cache[Cache Result]
```

**Name Resolution Priority**:
1. LocalizedName embedded string
2. TLK lookup via StrRef
3. ResRef as fallback

**Price Calculation**:
```csharp
SellPrice = BaseValue * (1 + MarkUp / 100.0)
BuyPrice = BaseValue * (1 - MarkDown / 100.0)
```

### BaseItemTypeService (Radoub.Formats)

Shared service in `Radoub.Formats.Services` since #1987 (previously local copies in Fence and Relique). Loads base item types from `baseitems.2da` with unified `BaseItemTypeInfo` model supporting both Fence (StorePanel) and Relique (ModelType, Stacking, Charges) needs.

```csharp
var service = new BaseItemTypeService(gameDataService);
var types = service.GetBaseItemTypes();
// Returns List<BaseItemTypeInfo> with Index, DisplayName, Label, StorePanel, ModelType, etc.
```

**Name Conversion**: Converts label names to display names via TLK resolution, with `TlkHelper.FormatBaseItemLabel()` fallback.

**Display name filtering**: Filters garbage/placeholder labels via `GarbageFilterService`.

**Store panel mapping**: `GetStorePanelForBaseItem()` and `GetUtmStorePanel()` convert 2DA StorePanel values to UTM panel constants.

**Fallback**: Returns hardcoded list if 2DA unavailable.

### SettingsService

Singleton service persisting to `~/Radoub/Fence/FenceSettings.json`:

```csharp
// Access singleton
var settings = SettingsService.Instance;

// Properties with validation
settings.FontSize = 14;        // Clamped 8-24
settings.ThemeId = "dark";
settings.LeftPanelWidth = 300; // Clamped 50-2000
```

**Edit Settings File...**: Menu item (Edit > Edit Settings File...) opens `radoub_settings.json` in the default text editor. Present in all 6 tools.

**Tracked Settings**:
- Window position, size, maximized state
- Panel widths (left/right)
- Log retention and level
- Recent files (up to 20)

**Theme/font** (#2006): Font size, font family, and theme ID are no longer stored in per-tool settings. These are read from `RadoubSettings.SharedFontSize`, `SharedFontFamily`, and `SharedThemeId` (managed by Trebuchet). Fence re-reads `RadoubSettings.json` on window activation to pick up changes.

### CommandLineService

Static service for command-line argument parsing:

```csharp
var options = CommandLineService.Parse(args);
if (options.HelpRequested) { /* show help */ }
if (options.FilePath != null) { /* open file */ }
if (options.SafeMode) { /* use safe mode */ }
```

**Supported Arguments**:
- `--help`, `-h`, `-?` - Show help
- `--safemode` - Start in safe mode (light theme, system fonts)
- `--file <path>`, `-f <path>` - Open file
- Bare paths - Treated as file if exists

### FileSessionLockService

Prevents concurrent edits of the same UTM file across multiple Fence (or other Radoub tool) instances:

- `AcquireLock(filePath)` called in `LoadFile()` — acquires an exclusive lock
- `ReleaseLock(filePath)` called on File → New and File → Close
- `ReleaseAllLocks()` called on application exit
- Lock conflicts logged at WARN level
- When a lock cannot be acquired, the file opens in **read-only mode** (`DocumentState.IsReadOnly = true`) and save is blocked

---

## ViewModels

### StoreItemViewModel

Represents an item in the store inventory:

| Property | Type | Purpose |
|----------|------|---------|
| `ResRef` | string | Resource reference |
| `Tag` | string | Script tag |
| `DisplayName` | string | Resolved display name |
| `Infinite` | bool | Infinite stock flag |
| `PanelId` | int | Panel (category) ID |
| `BaseItemType` | string | Base item type name |
| `BaseItemIndex` | int | Index into baseitems.2da |
| `SellPrice` | int | Calculated sell price |
| `BuyPrice` | int | Calculated buy price |
| `IconBitmap` | Bitmap? | Item icon for grid display |
| `SourceLocation` | string | Source file name (e.g., "templates.bif") |

### ItemViewModel (from Radoub.UI)

Palette items use the shared `ItemViewModel` from Radoub.UI (same as Quartermaster). Key properties used by Fence:

| Property | Type | Purpose |
|----------|------|---------|
| `ResRef` | string | Resource reference (init-only) |
| `Name` | string | Resolved display name |
| `BaseItemName` | string | Base item type name |
| `BaseItem` | int | Index into baseitems.2da (init-only) |
| `Value` | uint | Base gold value (init-only) |
| `PropertiesDisplay` | string | Resolved property strings for search |
| `Source` | GameResourceSource | Bif/Override/Hak/Module |
| `SourceLocation` | string | Source file name (e.g., "cep2_add_wpn.hak") |
| `IconBitmap` | Bitmap? | Lazy-loaded item icon |
| `EquipableSlotFlags` | int | Bitmask for slot filter |

### Item Details Panel (#1996)

Fence's right-hand details column is composed of two stacked controls:

| Control | DataContext | Purpose |
|---------|-------------|---------|
| `Radoub.UI.Controls.ItemDetailsPanel` | `ItemViewModel` | Shared cross-tool detail view (icon, name, type, ResRef, tag, value, source, properties) |
| `MerchantEditor.Controls.StoreItemExtrasPanel` | `StoreItemExtrasViewModel` (or null) | Fence-only fields (sell price, buy price, infinite, store panel) — IsVisible binds to non-null DataContext |

`MainWindow.ItemDetails.cs` retains the selection routing (reciprocal-clear between `StoreInventoryGrid` and `ItemPaletteGrid`) and the details-column visibility toggle. Field rendering is fully data-driven through bindings — no imperative `*.Text = ...` updates remain.

When a store item is selected, `ShowStoreItemDetails` builds an `ItemViewModel` from `StoreItemViewModel` (resolving `PropertiesDisplay` via `ItemResolutionService.ResolveItem`) for the shared panel, and wraps the store item in a `StoreItemExtrasViewModel` for the merchant-only panel via `SetStoreItemExtras`. Selecting a palette item assigns `ItemDetailsView.DataContext = item` and `SetStoreItemExtras(null)` so the merchant-only block hides itself.

### StoreItemExtrasViewModel (#2153)

`StoreItemExtrasViewModel` is a read-only projection of the selected `StoreItemViewModel`'s store-listing fields (`SellPrice`, `BuyPrice`, `Infinite`, `PanelId`). It replaced the previous arrangement where `StoreItemExtrasPanel` bound directly to the grid-row `StoreItemViewModel` — the dedicated VM keeps the panel's DataContext separate from the inventory grid's concern.

The VM forwards the source's `PropertyChanged` for the four projected properties, so the panel updates live when the source changes (e.g. the context-menu Infinite toggle). `SetStoreItemExtras` calls `Detach()` on the outgoing VM before swapping DataContext so the old VM stops tracking its source. Sell/Buy remain computed values owned by the source (markup/markdown pipeline unchanged); the VM only exposes them — this was a plumbing-only refactor, not a behavior change.

### SelectableBaseItemTypeViewModel

Checkbox item for buy restrictions:

| Property | Type | Purpose |
|----------|------|---------|
| `BaseItemIndex` | int | Index in baseitems.2da |
| `DisplayName` | string | Type display name |
| `IsSelected` | bool | Checkbox state |

### VariableViewModel

Represents a local variable with real-time validation:

| Property | Type | Purpose |
|----------|------|---------|
| `Name` | string | Variable name |
| `Type` | int | Variable type (int, float, string, etc.) |
| `Value` | string | Variable value |
| `HasError` | bool | True when validation fails |
| `ErrorMessage` | string | Validation error description |

**Validation rules** (driven by `MainWindow.Variables.cs`):

| Condition | Behavior |
|-----------|----------|
| Empty name | Red border + error text (real-time) |
| Duplicate name | Red border + error text (real-time); save blocked |
| Empty name on save | Variable stripped silently |

- `ValidateVariablesRealTime()` — runs on every name change, updates `HasError`/`ErrorMessage`
- `ValidateVariablesForSave()` — runs before write; blocks save if duplicates exist, strips empty-name entries

---

## UI Layout

MainWindow three-panel layout:

```
┌─────────────────────────────────────────────────────────────────┐
│ Status Bar (top)                                                │
├─────────────────────────────────────────────────────────────────┤
│ Menu Bar                                                        │
├─────┬───────────────────────────────────────────────────────────┤
│ Store│ ┌─────────────────────────┐ ┌─────────────────────────┐ │
│ Brow-│ │ Store Properties        │ │ Item Palette            │ │
│ │ ┌─────────────────────────┐ │ │ ┌─────────────────────────┐ │ │
│ │ │ Name: [____________]    │ │ │ │ [Search Box]            │ │ │
│ │ │ Tag:  [____________]    │ │ │ ├─────────────────────────┤ │ │
│ │ │ MarkUp:    [___]%       │ │ │ │ Item DataGrid           │ │ │
│ │ │ MarkDown:  [___]%       │ │ │ │  - ResRef               │ │ │
│ │ │ IdentifyPrice: [___]    │ │ │ │  - Name                 │ │ │
│ │ │ BlackMarket:   [ ]      │ │ │ │  - Type                 │ │ │
│ │ └─────────────────────────┘ │ │ │  - Value                │ │ │
│ │                             │ │ └─────────────────────────┘ │ │
│ │ Store Inventory             │ │                             │ │
│ │ ┌─────────────────────────┐ │ │ [Type Filter Dropdown]      │ │
│ │ │ Item DataGrid           │ │ │ [ ] Standard Content        │ │
│ │ │  - ResRef               │ │ │ [ ] Custom Content          │ │
│ │ │  - Tag                  │ │ │                             │ │
│ │ │  - Name                 │ │ │ Will Only Buy:              │ │
│ │ │  - Panel                │ │ │ ┌─────────────────────────┐ │ │
│ │ │  - Sell $               │ │ │ │ [ ] Shortsword          │ │ │
│ │ │  - Buy $                │ │ │ │ [ ] Longsword           │ │ │
│ │ │  - Infinite             │ │ │ │ [ ] ...                 │ │ │
│ │ └─────────────────────────┘ │ │ └─────────────────────────┘ │ │
│ └─────────────────────────────┘ └─────────────────────────────┘ │
├─────────────────────────────────────────────────────────────────┤
│ Status Bar                                                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## Data Flow: Open UTM

```mermaid
sequenceDiagram
    participant User
    participant MW as MainWindow
    participant UR as UtmReader
    participant IRS as ItemResolutionService

    User->>MW: File → Open
    MW->>MW: OpenFilePickerAsync
    MW->>MW: IsLoading = true
    MW->>UR: UtmReader.Read(filePath)
    UR-->>MW: UtmFile
    MW->>MW: _currentStore = utmFile
    MW->>MW: PopulateStoreProperties()
    loop For each inventory item
        MW->>IRS: ResolveItem(resRef)
        IRS-->>MW: ItemData
        MW->>MW: Create StoreItemViewModel
    end
    MW->>MW: Update DataGrid
    MW->>MW: IsLoading = false (in finally)
    MW->>MW: UpdateRecentFiles(path)
```

**Load-flow ordering (#2256)**: `IsLoading = true` is set *before* `UtmReader.Read` so subscribers reacting to the `_currentStore` change are already guarded. Inventory population runs via `LoadInventoryAndFinalizeAsync`, which clears `IsLoading` and calls `ClearDirty` in a `finally` block — a fault during item resolution can no longer leave the editor permanently stuck in the loading state.

---

## Data Flow: Populate Palette

Uses load-all-then-filter strategy with shared cross-tool cache (matching Quartermaster):

```mermaid
sequenceDiagram
    participant MW as MainWindow
    participant SPC as SharedPaletteCacheService
    participant IVMF as ItemViewModelFactory
    participant IFP as ItemFilterPanel

    MW->>SPC: GetAggregatedCache(activeHakPaths)
    SPC-->>MW: List<SharedPaletteCacheItem>
    alt Cache miss (cold path)
        MW->>MW: Task.WhenAll(BuildCache, ScanHaks)
        Note over MW: Cache build + HAK scan run in parallel<br/>Re-aggregates after both complete
    end
    MW->>MW: LoadAllPaletteItemsAsync()
    loop For each cached item
        MW->>MW: Create ItemViewModel (init properties + SourceLocation)
        MW->>IVMF: PopulateEquipableSlots(vm, baseItemType)
    end
    MW->>IFP: Items = PaletteItems
    MW->>IFP: ApplyFilter()
    IFP-->>MW: FilteredItems (bound to DataGrid)
    Note over MW: Background HAK scan may discover new items<br/>→ reloads palette when complete
```

**Cache**: Shared at `~/Radoub/Cache/ItemPalette/` across QM and Fence. Version 3 includes `PropertiesDisplay` and `SourceLocation`.

**Read-through pattern (#2144)**: `MainWindow.ItemPalette` does not keep a local `_cachedPaletteData` mirror — every consumption site calls `GetFilteredPaletteData()`, which delegates to `SharedPaletteCacheService.GetAggregatedCache(_activeHakPaths)` and applies the `ExcludedBaseItemTypes` filter (creature weapons 69–73, special marker 255). Single source of truth; safe under upstream `InvalidateAggregatedCache()` calls. QM follows the same pattern minus the filter.

**Filtering**: `ItemFilterPanel` provides text search (name/tag/resref), type filter, slot filter, property search, and source checkboxes. `ShowCustom` defaults to true in Fence to include module items.

---

## Shared Dependencies

### Radoub.Formats

| Component | Usage |
|-----------|-------|
| `UtmReader` / `UtmWriter` | Read/write store files |
| `UtiReader` | Read item files for resolution |
| `UtmSearchProvider` | Search/replace store fields + inventory ResRefs/names (Marlinspike + SearchBar) |
| `IGameDataService` | BIF/TLK/2DA lookups |
| `BaseItemTypeService` | Base item types from baseitems.2da (#1987, moved from local) |
| `UnifiedLogger` | Session-based logging |

### Radoub.UI

| Component | Usage |
|-----------|-------|
| `ItemViewModel` | Shared palette item ViewModel (replaces custom PaletteItemViewModel) |
| `ItemViewModelFactory` | Resolves display names, properties, equipable slots |
| `ItemFilterPanel` | Shared filter control (text, type, slot, property search) |
| `StoreBrowserPanel` | File browser with Module/HAK/BIF checkboxes, archive loading, Copy-to-Module (inherits dialog + flow from shared `FileBrowserPanelBase` in #2065; overrides `ApplyCopyCustomizationsAsync` to mutate UTM ResRef/Tag/LocName). Sprint 3 of #2186 added Name/Tag sort + search via `IndexMetadataAsync` override, `RefreshEntryFromDiskAsync` save-flow seam (implements `IBrowserRowRefresher`), and `BuildPaletteItemFromUtm` helper. Eager HAK/BIF cache populator writes UTM Tag/LocName to `SharedPaletteCacheService` on first scan. |
| `SharedPaletteCacheService` (UTM) | MainWindow instantiates a second `SharedPaletteCacheService` pointing at `~/Radoub/Cache/StorePalette/` so the UTM palette cache is isolated from the existing UTI ItemPalette cache. Cache populated by `StoreBrowserPanel.ScanHakForStores` + `LoadBifStoresAsync` on first scan; consumed by `IndexMetadataAsync` for instant Tag/DisplayLabel hydration on subsequent panel loads. |
| `SharedPaletteCacheService` | Cross-tool item palette cache |
| `ItemIconService` | Item icon loading from game data |
| `StatusBarControl` | Shared status bar with ModuleIndicator (#1987) |
| `ThemeManager` | Theme loading via `ApplySharedTheme()`; re-applies on window activation (#2006) |
| `SafeModeService` | Visual reset functionality |
| `EasterEggService` | Special theme effects |
| `RadoubSettings` | Shared game path configuration |

---

## Theme System

8 selectable themes with runtime switching:

| Theme | File | Accessibility |
|-------|------|---------------|
| Dark | dark.json | Standard |
| Light | light.json | Standard |
| Fluent Light | fluent-light.json | Standard |
| Deuteranopia | deuteranopia.json | Color blindness |
| Protanopia | protanopia.json | Color blindness |
| Sea Sick | sea-sick.json | Easter egg |

**SafeMode**: Resets to light theme + system fonts for troubleshooting.

---

## Document State and Dirty Tracking

Fence uses a `DocumentState` service to track unsaved changes. Store property fields (TextBoxes, CheckBoxes, ComboBox) are wired to `MarkDirty()` via `WireUpStorePropertyTracking()` in MainWindow initialization.

**IsLoading guard**: During `PopulateStoreProperties()` and `ClearStoreProperties()`, `_documentState.IsLoading` is set to `true` to suppress false dirty flags from programmatic field population.

**Tracked controls**:

| Type | Controls |
|------|----------|
| TextBox | StoreName, StoreTag, SellMarkup, BuyMarkdown, IdentifyPrice, OnOpenStore, OnStoreClosed, MaxBuyPrice, StoreGold, BlackMarketMarkdown, Comment |
| CheckBox | BlackMarket, MaxBuyPrice, LimitedGold |
| ComboBox | StoreCategory |

Flow: `UI Change → MarkDirty() → Title bar asterisk + save prompt on close`

**Title bar binding**: `_documentState.DirtyStateChanged += OnDocumentDirtyStateChanged` wires the title-bar asterisk update. The handler is a named method (not a lambda) so `OnWindowClosing` can unsubscribe it by reference (#2034 round 3).

---

## Undo/Redo (#2255, epic #2231)

Fence is a blueprint editor → **document/whole-field undo**: Ctrl+Z always undoes at the document level (no TextBox-focus guard), and each field edit becomes one undo step. Built on the shared `Radoub.UI.Undo` types (`UndoRedoManager`, `RecordedFieldEditCommand<T>`, `RelayUndoableCommand`, `IUndoableCommand`). Wiring lives in `MainWindow.Undo.cs`; per-collection command classes live in `Fence/Commands/`.

**Source-of-truth note**: Unlike Relique (VM-bound), Fence's store-property controls are NOT bound to a ViewModel — the control's own value is the live state, and the UTM model is rebuilt from the UI at save (`UpdateStoreFromUI`). So field/flag undo setters drive the control directly; inventory and variable commands operate on the single UI `ObservableCollection`, with no parallel model list to keep aligned during editing.

**Coverage**:

| Edit | Mechanism |
|------|-----------|
| Text fields (name, tag, prices, scripts, comment) | `WireFieldUndo` — snapshot on GotFocus, record `RecordedFieldEditCommand<string>` on LostFocus/Enter |
| Flags (BlackMarket, MaxBuyPrice, LimitedGold) | `WireFlagUndo` — baseline tracked on the control; `_suppressFlagUndo` re-entrancy guard |
| Script browse/clear (programmatic Text set) | `RecordProgrammaticFieldEdit` (commits any focused edit first) |
| Inventory add/remove (incl. double-tap) | `AddStoreItemsCommand` / `RemoveStoreItemsCommand` (batch = one step; remove restores positions) |
| Infinite toggle (cell, set/clear, set-all) | `SetInfiniteCommand` (captures each item's prior value) |
| Inline ResRef grid edit | `SetResRefCommand` via DataGrid `PreparingCellForEdit` / `CellEditEnding` |
| Variables add/remove | `AddVariableCommand` / `RemoveVariablesCommand` |
| Buy restrictions (mode + checkboxes) | whole-state `BuyRestrictionsSnapshot` wrapped in `RelayUndoableCommand`; bulk ops suppress per-checkbox recording via `_suppressBuyRestrictionsUndo` |

**Lifecycle**: `_undo.StateChanged` refreshes the Edit-menu Undo/Redo enablement + hint text and marks the document dirty. History is cleared per document (`_undo.Clear()` on new/open/close). Ctrl+Z/Y are dispatched from `OnWindowKeyDown` and commit any pending focused field edit before undoing. The buy-restrictions baseline is reset after load via `ResetBuyRestrictionsBaseline()`.

---

## Window Lifecycle and Event Cleanup

Fence's `MainWindow.OnWindowClosing` is the single shutdown chokepoint. It runs once per window (gated by `_isClosing`) and performs cleanup in this order:

1. **Save state**: `ClearDirty`, release file locks, save window/panel positions
2. **Unwire window-lifetime event handlers** (#2034 round 3):
   - `StoreInventoryGrid.DoubleTapped`, `ItemPaletteGrid.DoubleTapped`
   - `StoreItems.CollectionChanged`
   - `_documentState.DirtyStateChanged`
3. **Cancel and dispose**:
   - `_windowCts` (cancels in-flight `InitializeAndLoadAsync`, etc.)
   - `_tlkService.Dispose()` (unsubscribes from settings events)
   - `_sharedCacheService` (kernel-handle cleanup via `IDisposable`)
   - `_storePaletteCache` (the second `SharedPaletteCacheService` for the UTM palette — previously leaked on close, fixed in #2255)

**Pattern discipline**: All event subscriptions on objects with longer-than-window lifetime (singletons, shared services, `_documentState`) MUST use named methods so `OnWindowClosing` can `-=` them. Inline lambdas capture `this` and prevent the window from being garbage-collected.

---

## File Operations

### Opening Files

```csharp
public async Task OpenFileAsync(string path)
{
    if (!await CheckUnsavedChangesAsync()) return;

    _currentStore = UtmReader.Read(path);
    _currentFilePath = path;
    _moduleDirectory = Path.GetDirectoryName(path)!;

    // Acquire file lock — opens read-only if lock fails
    FileSessionLockService.AcquireLock(path);

    PopulateStoreProperties();
    PopulateInventoryGrid();
    UpdateRecentFiles(path);
}
```

**File locking**: On open, `FileSessionLockService.AcquireLock()` attempts an exclusive lock. If another instance holds the lock, the file opens in read-only mode (`DocumentState.IsReadOnly = true`) with a WARN log. Locks are released on File → New, File → Close, and application exit (`ReleaseAllLocks()`).

### Saving Files

```csharp
public async Task SaveFileAsync()
{
    // Blocked if read-only (file locked by another instance)
    if (_documentState.IsReadOnly) return;

    // Variable validation — blocks on duplicates, strips empty names
    if (!ValidateVariablesForSave()) return;

    UpdateStoreFromUI();

    var data = UtmWriter.Write(_currentStore);
    await File.WriteAllBytesAsync(_currentFilePath, data);

    _hasUnsavedChanges = false;
}
```

**Atomic save (#2256)**: the real save path writes to a sibling temp file (`path + ".tmp"`, same volume) then swaps it into place via the shared `Radoub.Formats.Common.AtomicFile.Replace(temp, path, path + ".bak")`. The helper performs a single `File.Move(overwrite:true)` — atomic on the same volume on Windows (MoveFileEx) and Unix (rename(2)) — so the original is never missing mid-save. The previous Delete-then-Move sequence opened a window where the file could be lost if the move failed. A `.bak` of the prior contents is written before the swap.

**Modal/non-modal**: informational windows are non-modal (`Show()`). Resource-selection pickers (`StoreBrowserWindow` open) and destructive-action confirms (delete) are correctly modal — see Fence `CLAUDE.md` carve-out.

**Save-on-close race (#2255)**: Save As is extracted to `Task<bool> SaveAsAsync()` (returns true only if a file was written). The close-path save callback `await`s it instead of firing the old `async void OnSaveAsClick`, so the close decision no longer races the file picker — previously the callback returned `!IsDirty` before the picker had even opened, reporting a phantom "saved". `OnSaveClick`'s new-file redirect also awaits `SaveAsAsync`.

### New File and Browser Sync (#2307)

`OnNewClick` calls `UpdateStoreBrowserCurrentFile(null)` after clearing the store, which sets `StoreBrowserPanel.CurrentFilePath = null` → `HighlightCurrentFile()` deselects the grid row. Without this the browser kept the previously-loaded file's row selected, so the panel and the new unsaved in-memory document drifted out of sync.

---

## Testing

### Unit Tests (Fence.Tests)

```bash
dotnet test Fence/Fence.Tests
```

| Test Class | Coverage |
|------------|----------|
| CommandLineServiceTests | Help flags, file flags, bare paths, case insensitivity |
| SettingsServiceTests | Singleton, persistence, property validation, recent files |
| BaseItemTypeServiceWithGameDataTests | Base item type resolution from 2DA |
| ItemResolutionServiceWithGameDataTests | Item resolution with game data lookups (includes SourceLocation) |
| SelectableBaseItemTypeViewModelTests | IsSelected binding, PropertyChanged, select-all/clear-all |
| StoreItemViewModelTests | Infinite flag, ResRef, all property change notifications |

---

## Development Phases

### Phase 1 (Complete)

- [x] Project scaffold with Avalonia UI
- [x] UTM file loading and display
- [x] Store properties editing
- [x] Inventory display in DataGrid
- [x] Item palette from BIF archives
- [x] Item name resolution
- [x] Settings window (non-modal)
- [x] WillOnlyBuy/WillNotBuy checkboxes
- [x] Price calculation
- [x] Command-line support
- [x] Theme system (8 themes)

### Phase 2 (Complete)

- [x] Create new store (File → New)
- [x] Add/remove items between palette and store
- [x] Search/filter for both grids
- [x] Type filter dropdown
- [x] Standard/Custom content checkboxes
- [x] Double-click transfer
- [x] Script fields (OnOpenStore, OnStoreClosed) via shared ScriptBrowserWindow
- [x] Variables panel (local variable editing via VarTableHelper)
- [x] Comment field (multi-line developer notes)
- [x] StoreBrowserPanel (collapsible left panel with Module/HAK/BIF checkboxes, F4 toggle, archive loading, Copy to Module)
- [x] Status bar moved to top with themed styling
- [x] TLK language support (View menu language selection)
- [x] File delete from browser panel
- [x] Performance optimization (DataGrid refresh, atomic file writes)

---

## Development Checklist

When adding features:

- [ ] Follow existing service singleton pattern
- [ ] Use non-modal dialogs (`.Show()` not `.ShowDialog()`)
- [ ] Add to appropriate ViewModel if data-bound
- [ ] Update CHANGELOG for user-facing changes
- [ ] Use IGameDataService for item/2DA lookups

---

## Commit Conventions

Use `[Fence]` prefix (changes tracked in Fence CHANGELOG):

```bash
[Fence] feat: Add item transfer between palette and inventory (#XXX)
[Fence] fix: Correct price calculation for stacked items (#XXX)
```

---

## Related Documentation

- [Radoub.Formats](Radoub-Formats) - UTM, UTI parsers
- [Radoub.UI](Radoub-UI-Developer) - Shared UI components
- [Quartermaster-Developer-Architecture](Quartermaster-Developer-Architecture) - Similar tool architecture

---

*Page freshness: 2026-07-20* <!-- updated by PR #2656 (#2655 sprint; #2515/#2516): SaveAsAsync now uses shared Radoub.UI SaveBlueprintWindow (Extensions [utm], Context FenceScriptBrowserContext) instead of SaveFilePickerAsync — module-default location, Browse override, overwrite-confirm; SaveFile unchanged (atomic write, ResRef-from-filename, BrowserSaveNotifier refresh all still tool-side). #2516: OnNewClick + OnOpenClick now gate on new ConfirmDiscardAsync → PromptSaveChangesAsync (3-button Save/Don't Save/Cancel modal, mirrors Reliquary/Relique) BEFORE tearing down _currentStore, so New/Open no longer silently discard unsaved edits; guard is the first statement in OnNewClick (before the NewBlueprintWindow) and sits before LoadFile in OnOpenClick. Decision logic extracted to pure Services/DiscardDecision.cs (SavePromptResult/DiscardAction enums + Evaluate) with 5 unit tests; the Save branch returns !_isDirty because SaveFile is void and clears dirty only on a successful atomic write. Dedup of the now-triplicated prompt tracked #2657. | prior: PR #2512 (#2422 palette-category combo migrated onto shared Radoub.UI PaletteCategoryComboBinder — deleted Fence _storeCategories index-map + FindIndex select + index-based save read-back; PopulateCategoryDropdownFromList/PopulateStoreProperties/UpdateStoreFromUI now call Populate/SelectById/GetSelectedId; PaletteID save uses selected category Id not dropdown index. #2418 New Store flow: new NewStoreWindow modal (Name/Tag/ResRef + sync-all-three checkbox, BlueprintNamingService-sanitized, select-all on focus) replaces hardcoded "New Store"/new_store; OnNewClick now async — shows dialog, builds store, saves immediately, drops to file + selects F4 row via BrowserSaveNotifier.NotifyOrAddAsync (upgraded from NotifyAsync which no-op'd on new files). Empty-Tag validation gap fixed (Create was enabled but no-op'd). Pre-existing gap #2516 (New lacks discard-confirm). Save was still OS picker at that time — resolved by #2515 (shared SaveBlueprintWindow, see below)) + PR #2504 (#2383 sprint close-out, #2255 final part): Undo/Redo wired across all editable fields per epic #2231 — document/whole-field undo via shared UndoRedoManager + RecordedFieldEditCommand/RelayUndoableCommand; Fence/Commands/ adds AddStoreItemsCommand, RemoveStoreItemsCommand, SetInfiniteCommand, SetResRefCommand, Add/RemoveVariablesCommand, BuyRestrictionsSnapshot; MainWindow.Undo.cs wiring; disabled Edit-menu stubs replaced. Prior PR #2410 (#2383): #2153 StoreItemExtrasViewModel projection; #2255 SaveAsAsync awaited + _storePaletteCache disposed; #2307 OnNewClick deselects browser row. Prior PR #2330 (#2293 shared VariablesPanel) -->