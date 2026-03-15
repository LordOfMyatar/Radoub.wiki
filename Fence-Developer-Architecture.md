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
│   ├── Views/
│   │   ├── MainWindow.axaml(.cs) (core + store property change tracking)
│   │   ├── MainWindow.FileOps.cs (partial - file operations)
│   │   ├── MainWindow.ItemDetails.cs (partial - item detail panel)
│   │   ├── MainWindow.ItemPalette.cs (partial - item palette)
│   │   ├── MainWindow.LanguageMenu.cs (partial - TLK language selection)
│   │   ├── MainWindow.Scripts.cs (partial - script browser)
│   │   ├── MainWindow.StoreBrowser.cs (partial - store browser panel)
│   │   ├── MainWindow.StoreOperations.cs (partial - store editing)
│   │   ├── MainWindow.Variables.cs (partial - variable editing)
│   │   └── SettingsWindow.axaml(.cs)
│   ├── ViewModels/
│   │   ├── StoreItemViewModel.cs
│   │   ├── PaletteItemViewModel.cs
│   │   └── SelectableBaseItemTypeViewModel.cs
│   ├── Services/
│   │   ├── CommandLineService.cs
│   │   ├── SettingsService.cs
│   │   ├── BaseItemTypeService.cs
│   │   ├── ItemResolutionService.cs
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
        PIV[PaletteItemViewModel]
        BIV[SelectableBaseItemTypeViewModel]
    end

    subgraph Services["Service Layer"]
        IRS[ItemResolutionService]
        BIS[BaseItemTypeService]
        SS[SettingsService]
        CLS[CommandLineService]
        FSBC[FenceScriptBrowserContext]
    end

    subgraph SharedUI["Radoub.UI"]
        TM[ThemeManager]
        SBW[ScriptBrowserWindow]
        FBPB[FileBrowserPanelBase]
    end

    subgraph Formats["Radoub.Formats"]
        UR[UtmReader]
        UW[UtmWriter]
        UTIR[UtiReader]
        GDS[IGameDataService]
    end

    MW --> SIV
    MW --> PIV
    MW --> BIV
    MW --> IRS
    MW --> BIS
    MW --> SS
    MW --> SBP
    SBP --> FBPB
    SW --> SS
    FSBC --> SBW
    IRS --> GDS
    IRS --> UTIR
    BIS --> GDS
```

---

## Services

| Service | Purpose |
|---------|---------|
| **ItemResolutionService** | Resolves item data from ResRef, calculates prices (language-aware) |
| **BaseItemTypeService** | Loads base item types from baseitems.2da |
| **SettingsService** | Application settings persistence (singleton) |
| **CommandLineService** | Command-line argument parsing |
| **FenceScriptBrowserContext** | IScriptBrowserContext for shared ScriptBrowserWindow |

### ItemResolutionService

Resolves item data from ResRef strings with multi-stage fallback:

```csharp
var itemData = _itemResolutionService.ResolveItem(resRef, moduleDirectory);
// Returns: DisplayName, BaseItemType, BaseValue, SellPrice, BuyPrice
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

### BaseItemTypeService

Loads base item types from `baseitems.2da` for restriction checkboxes:

```csharp
var types = _baseItemTypeService.GetAllBaseItemTypes();
// Returns list of (Index, DisplayName) tuples
```

**Name Conversion**: Converts label names to display names:
- `BASE_ITEM_SHORTSWORD` → `Shortsword`
- `BASE_ITEM_ARROW` → `Arrow`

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

**Tracked Settings**:
- Window position, size, maximized state
- Panel widths (left/right)
- Font size and family
- Theme ID
- Log retention and level
- Recent files (up to 20)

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
| `SellPrice` | int | Calculated sell price |
| `BuyPrice` | int | Calculated buy price |

### PaletteItemViewModel

Represents an available item in the palette:

| Property | Type | Purpose |
|----------|------|---------|
| `ResRef` | string | Resource reference |
| `DisplayName` | string | Item display name |
| `BaseItemType` | string | Base item type |
| `BaseValue` | int | Base gold value |
| `IsStandard` | bool | Standard vs custom content |

### SelectableBaseItemTypeViewModel

Checkbox item for buy restrictions:

| Property | Type | Purpose |
|----------|------|---------|
| `BaseItemIndex` | int | Index in baseitems.2da |
| `DisplayName` | string | Type display name |
| `IsSelected` | bool | Checkbox state |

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
    MW->>UR: UtmReader.Read(filePath)
    UR-->>MW: UtmFile
    MW->>MW: _currentStore = utmFile
    MW->>MW: IsLoading = true
    MW->>MW: PopulateStoreProperties()
    loop For each inventory item
        MW->>IRS: ResolveItem(resRef)
        IRS-->>MW: ItemData
        MW->>MW: Create StoreItemViewModel
    end
    MW->>MW: Update DataGrid
    MW->>MW: IsLoading = false
    MW->>MW: UpdateRecentFiles(path)
```

---

## Data Flow: Populate Palette

```mermaid
sequenceDiagram
    participant MW as MainWindow
    participant GDS as IGameDataService
    participant IRS as ItemResolutionService

    MW->>GDS: GetResourcesByType(UTI)
    GDS-->>MW: List<ResourceEntry>
    loop For each resource
        MW->>IRS: ResolveItem(resRef)
        IRS-->>MW: ItemData
        MW->>MW: Create PaletteItemViewModel
    end
    MW->>MW: Update Palette DataGrid
```

---

## Shared Dependencies

### Radoub.Formats

| Component | Usage |
|-----------|-------|
| `UtmReader` / `UtmWriter` | Read/write store files |
| `UtiReader` | Read item files for resolution |
| `IGameDataService` | BIF/TLK/2DA lookups |
| `UnifiedLogger` | Session-based logging |

### Radoub.UI

| Component | Usage |
|-----------|-------|
| `ThemeManager` | Theme loading and switching |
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

    PopulateStoreProperties();
    PopulateInventoryGrid();
    UpdateRecentFiles(path);
}
```

### Saving Files

```csharp
public async Task SaveFileAsync()
{
    UpdateStoreFromUI();

    var data = UtmWriter.Write(_currentStore);
    await File.WriteAllBytesAsync(_currentFilePath, data);

    _hasUnsavedChanges = false;
}
```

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
| PaletteCacheServiceTests | Palette caching, invalidation |
| BaseItemTypeServiceWithGameDataTests | Base item type resolution from 2DA |
| ItemResolutionServiceWithGameDataTests | Item resolution with game data lookups |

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
- [x] StoreBrowserPanel (collapsible left panel with HAK support, F4 toggle)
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

*Page freshness: 2026-03-15*