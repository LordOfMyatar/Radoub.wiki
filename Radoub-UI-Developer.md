# Radoub.UI

Shared Avalonia UI components for the Radoub toolset.

---

## Overview

Radoub.UI provides reusable UI controls and shared infrastructure for all Radoub tools. Built on Avalonia 11.x, the library offers inventory management, file browsing, theming, and cross-tool consistency.

**Status**: Stable
**Dependencies**: Radoub.Formats (for IGameDataService, UtiFile)

---

## Controls

| Control | Purpose |
|---------|---------|
| [ItemListView](#itemlistview) | DataGrid-based item display with sorting and selection |
| [ItemFilterPanel](#itemfilterpanel) | Text search and category filtering |
| [EquipmentSlotsPanel](#equipmentslotspanel) | Visual equipment slot layout |
| [FileBrowserPanelBase](#filebrowserpanelbase) | Collapsible file browser panel (base class) |
| [ScriptBrowserWindow](#scriptbrowserwindow) | Shared script discovery and assignment window |
| [StatusBarControl](#statusbarcontrol) | Shared status bar with progress indicator |
| [TokenTextBlock](#tokentextblock) | NWN color token rendering in text |
| [TokenInsertionWindow](#tokeninsertionwindow) | 2-tab token chooser (Standard Tokens + Custom/Colors) with quick slot config |

---

## ItemListView

DataGrid control for displaying item lists with sorting, selection, and drag support.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Items` | `ObservableCollection<ItemViewModel>?` | Items to display |
| `SelectedItems` | `ObservableCollection<ItemViewModel>` | Row-selected items |
| `CheckedItems` | `ObservableCollection<ItemViewModel>` | Checkbox-selected items |
| `ContextKey` | `string` | Key for column width persistence |
| `ColumnSettings` | `IColumnSettings?` | Column width storage provider |

### Events

| Event | Args | Description |
|-------|------|-------------|
| `SelectionChanged` | `SelectionChangedEventArgs` | Row selection changed |
| `CheckedItemsChanged` | `EventArgs` | Checkbox selection changed |
| `ItemOpenRequested` | `ItemViewModel` | User requests to open item |
| `ItemEditRequested` | `ItemViewModel` | User requests to edit item |
| `DragStarting` | `ItemDragEventArgs` | Drag operation started |

### Features

- **Multi-column display**: Name, ResRef, Tag, Type, Value, Properties
- **Sorting**: Click column headers to sort
- **Selection modes**:
  - Row selection (Extended mode: Ctrl+click, Shift+click)
  - Checkbox selection (Select All / Select None buttons)
- **Column persistence**: Widths saved via `IColumnSettings`
- **Context menu**: Open, Edit, Copy ResRef, Copy Tag
- **Drag source**: Initiate drag-drop operations

### Usage

```xml
<radoub:ItemListView
    Items="{Binding BackpackItems}"
    SelectedItems="{Binding SelectedItems}"
    ContextKey="Backpack"
    ColumnSettings="{Binding ColumnSettings}"
    SelectionChanged="OnItemSelectionChanged"
    ItemOpenRequested="OnItemOpen" />
```

---

## ItemFilterPanel

Collapsible filter panel for ItemListView. Provides text search, source filtering, and type filtering.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Items` | `ObservableCollection<ItemViewModel>?` | Source items to filter |
| `FilteredItems` | `ObservableCollection<ItemViewModel>` | Output: filtered items |
| `SearchText` | `string` | Text search query |
| `ShowStandard` | `bool` | Show base game items |
| `ShowCustom` | `bool` | Show module/HAK items |
| `ItemTypes` | `ObservableCollection<ItemTypeInfo>` | Available type filters |
| `SelectedItemType` | `ItemTypeInfo?` | Selected type filter |
| `GameDataService` | `IGameDataService?` | For loading types from baseitems.2da |
| `FilterSettings` | `IFilterSettings?` | State persistence |
| `ContextKey` | `string` | Key for filter persistence |

### Events

| Event | Description |
|-------|-------------|
| `FilterChanged` | Filter criteria changed |

### Filter Types

1. **Text Search**: Matches Name, Tag, or ResRef (case-insensitive)
2. **Source Filter**: Standard (base game) vs Custom (module/HAK)
3. **Type Filter**: Categories from baseitems.2da (Weapon, Armor, etc.)

### Behavior

- **Debounce**: 300ms delay before applying text filter (prevents lag during typing)
- **Persistence**: Filter state saved via `IFilterSettings` interface
- **Collapsible**: Panel collapses to save space when not filtering
- **Garbage filtering**: Blank/invalid label checks removed; delegates to `GarbageFilterService` via `ItemViewModelFactory` upstream

### Usage

Wire ItemFilterPanel output to ItemListView:

```xml
<radoub:ItemFilterPanel
    x:Name="FilterPanel"
    Items="{Binding AllItems}"
    GameDataService="{Binding GameDataService}"
    FilterSettings="{Binding FilterSettings}"
    ContextKey="Backpack" />

<radoub:ItemListView
    Items="{Binding #FilterPanel.FilteredItems}"
    ... />
```

---

## EquipmentSlotsPanel

Visual grid showing creature equipment slots with item icons and validation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Slots` | `ObservableCollection<EquipmentSlotViewModel>` | All equipment slots |
| `SelectedSlot` | `EquipmentSlotViewModel?` | Currently selected slot |
| `ShowNaturalSlots` | `bool` | Show creature-only natural slots |

### Events

| Event | Args | Description |
|-------|------|-------------|
| `SlotClicked` | `EquipmentSlotViewModel` | Slot clicked |
| `SlotDoubleClicked` | `EquipmentSlotViewModel` | Slot double-clicked |
| `DragStarting` | `EquipmentSlotDragEventArgs` | Drag from slot started |
| `ItemDropped` | `EquipmentSlotDropEventArgs` | Item dropped on slot |

### Slot Types

**Standard Slots** (14):
- Head, Chest, Boots, Belt, Cloak
- Left Hand, Right Hand, Arrows, Bullets, Bolts
- Creature Skin, Creature Left, Creature Right, Creature Bite

**Natural Slots** (4, creature-only):
- Claw Left, Claw Right, Skin, Bite

### Features

- **Tab switching**: Standard vs Natural slot views
- **Validation warnings**: Invalid equipment shows warning icons
- **Drag-drop**: Move items between slots and backpack
- **Tooltips**: Item names on hover

### Usage

```xml
<radoub:EquipmentSlotsPanel
    Slots="{Binding EquipmentSlots}"
    SelectedSlot="{Binding SelectedSlot}"
    ShowNaturalSlots="{Binding IsCreature}"
    SlotClicked="OnSlotClicked"
    ItemDropped="OnItemDropped" />
```

---

## StatusBarControl

Shared status bar control used by all 6 Radoub tools. Provides consistent layout: module indicator (far left), primary/secondary/tertiary text, file path (far right), and indeterminate progress bar.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `ModuleIndicator` | `string?` | Bold text on far left; auto-hides when null/empty (#1987) |
| `ModuleIndicatorForeground` | `IBrush?` | Foreground brush for module indicator (e.g., info when loaded, warning when not) (#1987) |
| `PrimaryText` | `string` | Left-aligned status text (default: "Ready") |
| `SecondaryText` | `string?` | After primary (e.g., item count) |
| `TertiaryText` | `string?` | Right-aligned (e.g., TLK status) |
| `FilePath` | `string?` | Far right, auto-trimmed |
| `ShowProgress` | `bool` | Indeterminate progress indicator |

### Usage

```xml
<radoub:StatusBarControl
    ModuleIndicator="{Binding ModuleName}"
    ModuleIndicatorForeground="{Binding ModuleIndicatorBrush}"
    PrimaryText="{Binding StatusText}"
    SecondaryText="{Binding ItemCount}"
    TertiaryText="{Binding TlkStatus}"
    FilePath="{Binding CurrentFilePath}"
    ShowProgress="{Binding IsLoading}" />
```

---

## ViewModels

### ItemViewModel

Wraps `UtiFile` with display-friendly properties.

```csharp
public class ItemViewModel : INotifyPropertyChanged
{
    public UtiFile Item { get; }
    public string Name { get; }
    public string ResRef { get; }
    public string Tag { get; }
    public string ItemType { get; }
    public int BaseItemValue { get; }
    public string PropertiesDisplay { get; }
    public bool IsSelected { get; set; }  // For checkbox binding
    public bool IsStandard { get; }  // Source tracking
    public bool IsCustom { get; }
}
```

### ItemViewModelFactory

Creates ItemViewModels with resolved names from 2DA/TLK.

```csharp
public class ItemViewModelFactory
{
    public ItemViewModelFactory(IGameDataService gameDataService) { ... }

    public ItemViewModel Create(
        UtiFile item,
        string resRef,
        bool isStandard = false);

    public ItemViewModel CreateFromResRef(
        string resRef,
        byte[]? data,
        bool isStandard = false);
}
```

**Name Resolution Order**:
1. LocalizedName from UTI (if present)
2. BaseItem name from baseitems.2da + TLK
3. ResRef as fallback

**Garbage filtering**: Delegates to `GarbageFilterService.Instance` (from Radoub.Formats) for label validation. No longer carries its own `IsGarbageLabel` / `IsValidTlkString` methods.

### EquipmentSlotViewModel

Represents a single equipment slot.

```csharp
public class EquipmentSlotViewModel : INotifyPropertyChanged
{
    public int SlotId { get; }
    public string SlotName { get; }
    public ItemViewModel? EquippedItem { get; set; }
    public bool IsEmpty => EquippedItem == null;
    public bool HasWarning { get; set; }
    public string? WarningMessage { get; set; }
}
```

---

## Services

### SharedPaletteCacheService

Cross-tool item palette cache with per-source granularity (BIF, Override, per-HAK). Cache files live under `~/Radoub/Cache/ItemPalette/` so multiple tools can read the same data without re-scanning.

Implements `IDisposable` (#2142) — disposes its `ReaderWriterLockSlim` on shutdown to release the kernel handle. Production owners must call `Dispose()` on window close: Quartermaster `MainWindow.OnWindowClosing`, Fence `MainWindow.OnWindowClosing`, Trebuchet `PaletteCacheWarmupService.Dispose`.

Build-lock sentinels (`{source}.json.building`) coordinate across tool processes — stale locks (dead PID or older than 5 minutes) are automatically taken over.

### ItemIconService

Provides item/portrait/spell/feat/skill/class icons from NWN game files. Decoded `ImageData` is converted to Avalonia `Bitmap` via SkiaSharp + PNG roundtrip.

Bitmap cache bounded with `LruCache<string, Bitmap?>` (capacity 2000) since #2142 — was an unbounded `ConcurrentDictionary` and could grow past the documented ~15-30 MB ceiling on large modules with many unique icons. Diagnostic accessors `CacheCount` and `CacheCapacity` expose state for memory triage.

### EventSubscriptions

Helper for tracking `(attach, detach)` pairs so panels can release inline-lambda subscriptions on `Unloaded`. Solves the closure-leak problem where `cb.IsCheckedChanged += (s,e) => ...` produces a delegate reference that cannot be retrieved for `-=`.

```csharp
var subs = new EventSubscriptions();
EventHandler<RoutedEventArgs> handler = (s, e) => DoThing();
subs.Track(
    attach: () => button.Click += handler,
    detach: () => button.Click -= handler);
// ...later, on Unloaded:
subs.DetachAll();
```

`Track(attach, detach)` runs `attach` immediately and stores `detach` for later. `DetachAll()` is idempotent — safe to call multiple times. See Quartermaster `AdvancedPanel.axaml.cs` for the canonical usage.

---

## Interfaces

### IColumnSettings

Implement to persist column widths between sessions.

```csharp
public interface IColumnSettings
{
    double? GetColumnWidth(string contextKey, string columnKey);
    void SetColumnWidth(string contextKey, string columnKey, double width);
    void Save();
}
```

### IFilterSettings

Implement to persist filter state between sessions.

```csharp
public interface IFilterSettings
{
    FilterState? GetFilterState(string contextKey);
    void SetFilterState(string contextKey, FilterState state);
    void Save();
}
```

---

## Integration Example

Complete example wiring ItemFilterPanel to ItemListView:

```csharp
// ViewModel
public class InventoryViewModel : ViewModelBase
{
    public ObservableCollection<ItemViewModel> AllItems { get; } = new();
    public IGameDataService GameDataService { get; }
    public IColumnSettings ColumnSettings => SettingsService.Instance;
    public IFilterSettings FilterSettings => SettingsService.Instance;

    private readonly ItemViewModelFactory _factory;

    public InventoryViewModel(IGameDataService gameDataService)
    {
        GameDataService = gameDataService;
        _factory = new ItemViewModelFactory(gameDataService);
    }

    public void LoadItems(IEnumerable<InventoryItem> items)
    {
        AllItems.Clear();
        foreach (var item in items)
        {
            var data = FindItemData(item.InventoryRes);
            var vm = _factory.CreateFromResRef(item.InventoryRes, data, isStandard: false);
            AllItems.Add(vm);
        }
    }
}
```

```xml
<!-- View -->
<DockPanel>
    <radoub:ItemFilterPanel
        x:Name="FilterPanel"
        DockPanel.Dock="Top"
        Items="{Binding AllItems}"
        GameDataService="{Binding GameDataService}"
        FilterSettings="{Binding FilterSettings}"
        ContextKey="Backpack" />

    <radoub:ItemListView
        Items="{Binding #FilterPanel.FilteredItems}"
        ColumnSettings="{Binding ColumnSettings}"
        ContextKey="Backpack"
        SelectionChanged="OnSelectionChanged" />
</DockPanel>
```

---

## FileBrowserPanelBase

Base reusable control for embedding collapsible file browser panels into tool main windows. Uses the Template Method pattern — derived classes override specific methods while the base handles common UI flow.

### Interface

`IFileBrowserPanel` standardizes the contract for all browser panels.

### Key Features

- Search filtering with watermark text
- ListBox with single-click select and double-click open (`Padding="4,2"` on item TextBlock)
- Count label showing file statistics (module + HAK totals)
- Collapse/expand with visual toggle (F4 shortcut)
- Context menu with delete support (disabled for HAK/vault entries)
- Async file loading with progress states

### Virtual Methods

| Method | Purpose |
|--------|---------|
| `LoadFilesFromModuleAsync()` | Base scans for files matching extension |
| `LoadAdditionalFilesAsync()` | Override for HAK/vault resources |
| `ApplyCustomFilters()` | Tool-specific filtering logic |
| `FormatCountLabel()` | Customizable count display |
| `SupportsCopyToModule()` | Return true to enable Copy-to-Module context menu |
| `SupportsTagNameRename()` | Return false for formats without Tag/LocName (Parley DLG) |
| `IsArchiveEntry()` | Which rows (BIF/HAK) qualify for Copy-to-Module |
| `ExtractArchiveBytesAsync()` | Pull raw bytes from BIF/HAK source |
| `ReadSourceMetadataAsync()` | Pre-fill Tag/Name fields in the copy dialog |
| `ApplyCopyCustomizationsAsync()` | Mutate GFF bytes with new ResRef/Tag/Name before write |

### Copy-to-Module Flow

Promoted from `StoreBrowserPanel` to the base in sprint #2065. Right-click any BIF/HAK entry to open `CopyToModuleDialog`, edit ResRef/Tag/Name (or ResRef-only for DLG), and write a new file into the module. Shared `ExtractFromHak` helper handles ERF extraction for all panels. `FileCopiedToModule` event fires on success — tools subscribe to update their status bars.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Panel (base)
    participant D as CopyToModuleDialog
    participant R as Tool Reader/Writer
    U->>P: Right-click BIF/HAK entry
    P->>P: ExtractArchiveBytesAsync()
    P->>R: ReadSourceMetadataAsync()
    R-->>P: (tag, name)
    P->>D: ShowAsync(currentResRef, tag, name)
    U->>D: Edit fields, click Copy
    D-->>P: CopyToModuleResult
    P->>R: ApplyCopyCustomizationsAsync()
    R-->>P: modified bytes
    P->>P: Write to moduleDir/{newResRef}{ext}
    P->>U: FileCopiedToModule event → status bar
    P->>P: RefreshAsync()
```

### Tool-Specific Implementations

| Panel | Tool | Extension | Copy-to-Module | Extra Features |
|-------|------|-----------|---------------|----------------|
| `DialogBrowserPanel` | Parley | `.dlg` | HAK → ResRef-only rename (DLG has no Tag/LocName) | HAK scanning with static cache |
| `StoreBrowserPanel` | Fence | `.utm` | BIF+HAK → ResRef/Tag/LocName via UtmReader/Writer | HAK scanning with static cache |
| `CreatureBrowserPanel` | Quartermaster | `.utc` | BIF+HAK → TemplateResRef/Tag/FirstName via UtcReader/Writer | BIC/UTC distinction, vault support (local/server/DM) |
| `ItemBrowserPanel` | Relique | `.uti` | HAK → TemplateResRef/Tag/LocalizedName via UtiReader/Writer (BIF scan tracked in #2106) | HAK scanning with static cache |

### CopyToModuleDialog

Shared Avalonia dialog in `Radoub.UI.Views`. Configurable via `showTagAndName` — Parley passes `false` to hide Tag/Name rows. Validation delegated to `CopyToModuleValidator` (pure logic, fully unit-tested): Aurora filename rules, 32-char Tag limit, duplicate-file detection against the module directory. Returns `CopyToModuleResult` record with `NewResRef`, `NewTag?`, `NewName?`.

---

## ScriptBrowserWindow

Shared script discovery and assignment window used by Parley, Fence, and other tools. Each tool provides context via `IScriptBrowserContext`.

### IScriptBrowserContext

| Property/Method | Purpose |
|-----------------|---------|
| `CurrentFileDirectory` | Primary script search location |
| `NeverwinterNightsPath` | Game installation path for HAK/BIF lookup |
| `ExternalEditorPath` | External script editor path |
| `GameResourcesAvailable` | Flag for built-in script availability |
| `ListBuiltInScripts()` | Returns BIF-based scripts |
| `FindBuiltInResource()` | Extracts resource from BIF |

### Supporting Services

- `HakScriptScanner` — LRU cached HAK scanning (max 64 entries, metadata-only for performance)
- `ScriptPreviewLoader` — Three-path priority: HAK extraction → filesystem → built-in game files

---

## TokenTextBlock

Renders NWN color tokens (`<c###>`) as colored inline text. Used by Parley and Manifest for token preview.

---

## TokenInsertionWindow

2-tab window for inserting NWN tokens into text fields (#1817).

**Tab 1 — Standard Tokens**: Name tokens (`<FirstName>`, `<LastName>`, `<FullName>`), Gender tokens (`<he/she>`, `<him/her>`, etc.), Character tokens (`<CUSTOM0>`–`<CUSTOM19>`).

**Tab 2 — Custom/Colors**: Color token builder for `<c###>` sequences.

**Quick Slots**: 3 configurable quick-access token slots. Persisted in `~/Radoub/quick-tokens.json` via `QuickTokenService`.

**Integration**: Opened via `TokenInsertionHelper.OpenTokenWindow()` or Ctrl+T shortcut.

### SpellCheckTextBox.ContextMenuExtras

`Action<ContextMenu>?` property on `SpellCheckTextBox` that allows tools to extend the right-click context menu. Used by `TokenContextMenu` to inject an "Insert Token" submenu with Name/Gender/Character sub-submenus, quick slots, and "All Tokens..." entry.

---

## Services

### ThemeManager

Centralized theme system supporting cross-tool consistency.

**Discovery order**:
1. Official themes (app-shipped)
2. Radoub shared themes (`~/.Radoub/Themes/`)

**Theme catalog caching** (#2006): `ThemeCatalogCache` uses a single consolidated cache at `~/Radoub/Themes/ThemeCatalog.json` (previously per-tool at `~/Radoub/{ToolName}/ThemeCatalog.json`). Invalidates when directory timestamps change.

**Theme manifest** (JSON):
- `base_theme`: Light or Dark
- `accessibility`: type (standard/colorblind/nightmare), condition (deuteranopia/protanopia/tritanopia)
- `colors`: 30+ semantic color properties (background, sidebar, accent, error, warning, success, etc.)
- `fonts`: primary, monospace, size, weight
- `spacing`: control padding, margins, tree indent

**Resource tiers**:
1. **Tier 1**: Avalonia SystemColor primitives — Fluent derives control-state brushes automatically
2. **Tier 1B**: SystemControl*Brush overrides — explicitly set because Fluent doesn't re-derive on same-variant swaps
3. **Tier 2**: Custom Theme* resources — `{DynamicResource ThemeXxx}` in AXAML, generated via reflection from ThemeColors

**Available themes**: Dark, Light, Fluent Light, VS Code Dark, Deuteranopia, Protanopia, Tritanopia, Sea Sick (8 total)

**Theme unification** (#2006):

Themes always come from Trebuchet via `RadoubSettings`. Per-tool theme overrides have been removed.

- `ThemeManager.ApplySharedTheme()` — reads `RadoubSettings.SharedThemeId` and applies it. Replaces the old `ApplyEffectiveTheme(themeId, useSharedTheme?)` API
- `ThemeManager.GetEffectiveThemeId()` removed (no longer needed)
- `ThemeManager.IsUsingSharedTheme` removed
- Tools call `ApplySharedTheme()` on window activation to pick up theme changes made in Trebuchet
- `BaseToolSettingsService` no longer exposes `FontSize`, `FontFamily`, `CurrentThemeId`, or `UseSharedTheme` — these are now in `RadoubSettings` as `SharedFontSize`, `SharedFontFamily`, `SharedThemeId`

**AboutWindow brush migration** (#2006): `AboutWindow` replaced `SystemControlForegroundBrush` / `SystemControlForegroundBaseHighBrush` references with `ThemeAccentBrush` / `ThemeBorderBrush` for better cross-theme consistency.

### BrushManager

Theme-aware semantic color service for accessibility:

```csharp
BrushManager.GetSuccessBrush(this)   // Green
BrushManager.GetWarningBrush(this)   // Orange
BrushManager.GetErrorBrush(this)     // Red
BrushManager.GetInfoBrush(this)      // Blue
BrushManager.GetDisabledBrush(this)  // Gray
```

Falls back to Material Design palette if theme doesn't define the semantic color.

**Timing**: Semantic colors (ThemeInfo, ThemeSuccess, etc.) are applied synchronously during `ApplyTheme()` via `ApplySemanticColors()`, before the deferred `Dispatcher.Post` that handles Fluent variant switching. This ensures BrushManager resolves correct theme colors during window construction (#1983).

### ItemResolutionService

Resolves item data from UTI files. Resolution chain: module directory → override → HAK → BIF archives. Caches results per-ResRef (case-insensitive).

Promoted from Fence to Radoub.UI (#2014) for cross-tool reuse (Fence, Trebuchet/Marlinspike, future placeable editor).

**Constructor**: `ItemResolutionService(IGameDataService?, ITlkService?, ItemViewModelFactory?)`
- `ItemViewModelFactory` optional — only needed for `PropertiesDisplay` (Fence-specific)

**Key methods**:
- `ResolveItem(resRef)` → `ResolvedItemData?` (display name, base item type, cost, etc.)
- `SetModuleDirectory(path)` — sets resolution root, clears cache
- `SetCurrentFilePath(path)` — sets module directory from file path, clears cache

### FileSessionLockService

Cross-tool file locking via JSON sidecar files. Prevents data corruption when the same file is opened in multiple tool instances.

**Lock file**: `{filename}.radoub.lock` — JSON with PID, ProcessName, ToolName, Timestamp, Machine.

**Static API**:

| Method | Returns | Purpose |
|--------|---------|---------|
| `AcquireLock(filePath, toolName)` | `LockResult` | Acquire lock; cleans stale locks automatically |
| `ReleaseLock(filePath)` | `void` | Release lock for one file |
| `ReleaseAllLocks()` | `void` | Release all locks (call on app exit) |
| `CheckLock(filePath)` | `LockInfo?` | Check if file is locked by another process |

**LockResult enum**: `Acquired`, `AlreadyOwned`, `LockedByOther`

**LockInfo properties**: `Pid`, `ToolName`, `ProcessName`, `Timestamp`, `Machine`

**Stale lock handling**: If the PID in the lock file is no longer running (or process name mismatches due to PID reuse), the lock is treated as stale and cleaned up automatically.

### DocumentState / IDocumentState

Tracks document dirty state and generates title bar text. Shared across all tools.

**Key properties**:

| Property | Type | Description |
|----------|------|-------------|
| `IsDirty` | `bool` | Document has unsaved changes |
| `IsLoading` | `bool` | Suppresses `MarkDirty` during file load |
| `IsReadOnly` | `bool` | Blocks `MarkDirty`; `GetTitle()` appends `[Read-Only]` |
| `CurrentFilePath` | `string?` | Current file path |

**Key methods**: `MarkDirty()`, `ForceDirty()`, `ClearDirty()`, `GetTitle(extraInfo?)`

**Event**: `DirtyStateChanged` — subscribe to update title bar.

**IsReadOnly** (new): When `true`, `MarkDirty` is blocked and `GetTitle()` shows `[Read-Only]` indicator. Intended for use with `FileSessionLockService` when a file is locked by another process.

### SafeModeService

Recovery from broken UI states (bad theme/font settings). Resets visual settings to defaults, with optional cache clearing (parameter_cache.json, PluginSettings.json, scrap.json). Activated before SettingsService initialization.

### EquipmentSlotValidator

Validates equipment placement against baseitems.2da restrictions.

```csharp
public class EquipmentSlotValidator
{
    public EquipmentSlotValidator(IGameDataService gameDataService) { ... }

    public ValidationResult ValidateEquipment(int slotId, UtiFile item);
}

public class ValidationResult
{
    public bool IsValid { get; }
    public string? WarningMessage { get; }
}
```

### ItemIconHelper

Resolves item icons from resources.

```csharp
public static class ItemIconHelper
{
    public static IImage? GetIcon(UtiFile item, IGameDataService gameDataService);
}
```

### SpellCheckService

Singleton spell-check service wrapping `Radoub.Dictionary` with theme-aware error indicators. Canonical location since #1987 — local copies in Parley and Manifest were deleted.

**Key features**:
- Custom dictionary at `~/Radoub/Dictionaries/custom.dic` (shared across all tools)
- Hot-swapping of dictionaries when settings change
- NWN token variables ignored during spell-check

### QuickTokenService

Reads/writes `~/Radoub/quick-tokens.json`. Manages 3 quick-access token slots shared across all tools. Each slot stores a token string and display label (#1817).

### TokenInsertionHelper

Pure insertion logic. `ComputeInsertion(text, caretIndex, token)` returns the new text and caret position. `OpenTokenWindow(ownerWindow, textBox)` launches `TokenInsertionWindow` and inserts the selected token at the caret (#1817).

### TokenContextMenu

Builds a right-click "Insert Token" submenu for any `SpellCheckTextBox`. Sub-submenus: Name (`<FirstName>`, `<LastName>`, etc.), Gender (`<he/she>`, `<him/her>`, etc.), Character (`<CUSTOM0>`–`<CUSTOM19>`). Also shows quick slot entries and "All Tokens..." to open `TokenInsertionWindow` (#1817).

### CommandLineParser

Shared CLI argument parser used by all tools. Handles common flags; tools add custom flags via `CustomFlagHandler` callback.

**Base options** (`CommandLineOptions`):
- `ShowHelp` — `--help`, `-h`, `-?`, `/?`
- `SafeMode` — `--safemode`, `-s`
- `FilePath` — `--file`, `-f`
- `ModuleName` — `--mod`, `-m` (module name for path resolution, #1781)

**`ResolveModuleName()`** (#1987): Shared helper extracted from per-tool duplicates. Resolves `--mod` to `RadoubSettings.CurrentModulePath` via `ProjectPathResolver`. Called by all 5 tool `CommandLineService` implementations after parsing.

**Extension pattern**: Tools inherit `CommandLineOptions` and add custom properties (e.g., `ParleyCommandLineOptions` adds `ExportScreenplay`, `OutputFile`).

### ProjectPathResolver

Resolves `--mod` module name + relative `--file` path to absolute file paths (#1781).

```csharp
// Resolve module name + relative file → absolute path
ProjectPathResolver.ResolveFilePath("LNS", "dialog.dlg", modulesDir);
// → ~/Documents/Neverwinter Nights/modules/LNS/dialog.dlg

// Resolve module name → module directory
ProjectPathResolver.ResolveModulePath("LNS", modulesDir);
// → ~/Documents/Neverwinter Nights/modules/LNS

// Absolute file paths returned as-is (--mod ignored)
ProjectPathResolver.ResolveFilePath("LNS", "/full/path/file.dlg");
// → /full/path/file.dlg
```

Falls back to `RadoubSettings.NeverwinterNightsPath` if `modulesDirectory` not provided.

---

## Converters

### BoolToErrorBrushConverter

Shared value converter for validation border feedback. Returns `BrushManager.GetErrorBrush()` when `true`, `Brushes.Transparent` when `false`. Theme-aware via BrushManager for colorblind accessibility.

**Singleton**: `BoolToErrorBrushConverter.Instance`

**Usage** (AXAML):
```xml
<Border BorderBrush="{Binding HasErrors, Converter={x:Static converters:BoolToErrorBrushConverter.Instance}}" />
```

Consolidated from duplicate implementations in Relique and Trebuchet.

---

## ModuleSearchService

Orchestrates multi-file search across module directories with progress reporting and cancellation. Used by Parley's Module Search (Ctrl+Shift+F) and planned for other tools.

### Architecture

```
Radoub.UI/Services/Search/
├── ModuleSearchService.cs        # Orchestration: discover files, search, aggregate
└── Models/
    ├── FileSearchResult.cs       # Per-file result (matches, tool ID, parse errors)
    ├── ModuleSearchResults.cs    # Aggregated results (totals, grouping)
    └── ScanProgress.cs           # Progress DTO (phase, current file, counts)
```

### Key Methods

| Method | Purpose |
|--------|---------|
| `ScanModuleAsync(path, criteria, progress, token)` | Full module scan with progress/cancellation |
| `SearchSingleFile(filePath, criteria)` | Single-file search |
| `DiscoverFiles(modulePath, fileTypeFilter)` | Enumerate GFF files by extension |

### Data Flow

```mermaid
sequenceDiagram
    participant Tool as Tool Window
    participant MSS as ModuleSearchService
    participant SPF as SearchProviderFactory
    participant GR as GffReader

    Tool->>MSS: ScanModuleAsync(path, criteria)
    MSS->>MSS: DiscoverFiles(fileTypeFilter)
    loop Each file (Task.Run)
        MSS->>GR: Read(filePath)
        MSS->>SPF: GetProvider(resourceType)
        SPF-->>MSS: IFileSearchProvider
        MSS->>MSS: Search → FileSearchResult
        MSS-->>Tool: IProgress<ScanProgress>
    end
    MSS-->>Tool: ModuleSearchResults
```

### Tool Dispatch

`ModuleSearchService` maps resource types to tool IDs for launching the correct editor from search results:

| Extension | Tool ID | Editor |
|-----------|---------|--------|
| `.dlg` | `parley` | Parley |
| `.utc` / `.bic` | `quartermaster` | Quartermaster |
| `.uti` | `relique` | Relique |
| `.utm` | `fence` | Fence |
| `.jrl` | `manifest` | Manifest |

### Models

**FileSearchResult**: Per-file envelope — `FilePath`, `Matches`, `ToolId`, `HadParseError`

**ModuleSearchResults**: Aggregate — `TotalMatches`, `FilesWithMatches`, `Duration`, `WasCancelled`. Methods: `GroupByExtension()`, `GroupByTool()`

**ScanProgress**: DTO — `Phase` ("Discovering files" / "Searching" / "Complete"), `CurrentFile`, `FilesScanned`, `TotalFiles`, `MatchesFound`

### BackupCleanupService

Deletes expired backup files based on `RadoubSettings.BackupRetentionDays` (1-90 days). Handles both batch replace backups (`~/Radoub/Backups/{Module}/{Timestamp}/`) and single-file replace backups (`~/Radoub/Backups/SearchReplace/`). Called at startup by all 6 tools. Location: `Services/BackupCleanupService.cs`.

```csharp
BackupCleanupService.CleanupExpiredBackups(retentionDays);
```

### BackupService

Shadow file backup before batch replace operations. Location: `Services/Search/BackupService.cs`.

**Backup path**: `~/Radoub/Backups/{Module}/{Timestamp}/`

| Method | Purpose |
|--------|---------|
| `BackupFilesAsync(files, modulePath)` | Create timestamped backup with SHA256 hashes |
| `RestoreBackupAsync(manifest)` | Restore files from backup after hash verification |

**Models**: `BackupManifest` (timestamp, module, entries), `BackupEntry` (source path, backup path, SHA256 hash).

### BatchReplaceService

Orchestrates preview, backup, execute, and changelog for multi-file replace. Location: `Services/Search/BatchReplaceService.cs`.

| Method | Purpose |
|--------|---------|
| `PreviewAsync(changes, criteria)` | Dry-run: groups changes by file, returns `BatchReplacePreview` |
| `ExecuteAsync(preview, modulePath)` | Backup → apply replacements → return `BatchReplaceResult` |

**Models**: `PendingChange` (file, match, replacement), `FileChangeGroup` (file path, changes), `BatchReplacePreview` (groups, total count), `BatchReplaceResult` (success, backup manifest, files modified).

### ToolDispatchService

Maps Aurora resource types to Radoub tool executables for "open in editor" from search results. Location: `Services/Search/ToolDispatchService.cs`.

| Extension | Tool |
|-----------|------|
| `.dlg` | Parley |
| `.utc` / `.bic` | Quartermaster |
| `.uti` | Relique |
| `.utm` | Fence |
| `.jrl` | Manifest |

| Method | Purpose |
|--------|---------|
| `GetToolForResource(extension)` | Returns `DispatchableToolInfo` (name, executable) |
| `LaunchTool(toolInfo, filePath)` | Launches tool with `--file` argument |

**Model**: `DispatchableToolInfo` — tool name, executable path, supported extensions.

---

## Testing

```bash
cd Radoub.UI
dotnet test
```

Tests cover:
- ItemViewModel property binding
- ItemViewModelFactory name resolution
- FilterState serialization
- EquipmentSlotValidator rules
- ThemeOverride serialization (#1533, updated #2006 — UseSharedTheme removed)
- CommandLineParser --mod/-m flag parsing (#1781)
- ProjectPathResolver path resolution (#1781)
- DocumentState IsReadOnly blocking and title bar indicator (#1888)
- FileSessionLockService acquire/release/stale lock cleanup (#1888)
- ModuleSearchService scan, progress, cancellation (#1841)
- BackupService backup/restore with SHA256 verification (#1857)
- BatchReplaceService preview/execute orchestration (#1857)
- ToolDispatchService resource-to-tool mapping (#1857)
- ThemeCatalogCache validity and timestamp matching (#1987)
- SpellCheckService singleton and dictionary operations (#1987)
- SharedPaletteCacheService disposal contract (#2142)
- ItemIconService LRU bounding and capacity (#2142)
- EventSubscriptions attach/detach tracking (#2142)

---

*Page freshness: 2026-04-26*
