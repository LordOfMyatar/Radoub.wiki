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
| [ItemDetailsPanel](#itemdetailspanel) | Read-only item detail view (icon, name, type, ResRef, tag, value, source, properties) |
| [EquipmentSlotsPanel](#equipmentslotspanel) | Visual equipment slot layout |
| [ModelPreviewGLControl](#modelpreviewglcontrol) | OpenGL 3D model renderer for creatures, items, placeables (#2156) |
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

## ItemDetailsPanel

Read-only item detail view extracted from Quartermaster's `InventoryPanel.axaml` (#1996, PR #2151) and adopted by Fence and Quartermaster. Bound via `DataContext` to an `ItemViewModel` — null DataContext shows the "Select an item to view details" placeholder; non-null DataContext renders icon, name, base item type, ResRef, tag, value, source, and properties.

### Visibility Pattern

The placeholder and detail blocks toggle on `DataContext` null via `ObjectConverters.IsNull` / `IsNotNull` against `$parent[UserControl].DataContext` — no code-behind required. To clear the panel, set `DataContext = null`.

### Required ItemViewModel Fields

| Field | Used For | Empty/Null Behavior |
|-------|----------|--------------------|
| `IconBitmap` | Icon image | Empty image (callers should pre-resolve with placeholder) |
| `Name` | Display name | Empty (no fallback) |
| `BaseItemName` | Base item type label | Empty (no fallback) |
| `ResRef` | ResRef row | "—" via `StringOrEmDashConverter` |
| `Tag` | Tag row | "—" via `StringOrEmDashConverter` |
| `Value` | Value row (gp) | `0 gp` |
| `SourceLocation` / `Source` | Source row | Falls back to `Source.ToString()` via `ItemViewModelSourceDisplayConverter` |
| `PropertiesDisplay` / `PropertyCount` | Properties row | "N properties" or "None" via `ItemViewModelPropertiesDisplayConverter` |

### Converters

Three converters in `Radoub.UI/Converters/` ship with the control:

| Converter | Purpose |
|-----------|---------|
| `ItemViewModelSourceDisplayConverter` | Returns `SourceLocation` if non-empty, else `Source.ToString()` |
| `ItemViewModelPropertiesDisplayConverter` | Returns `PropertiesDisplay`, else "N properties", else "None" |
| `StringOrEmDashConverter` | Returns "—" for empty strings |

### Companion Controls

For tool-specific extras that don't belong on the shared panel, place a companion `UserControl` directly below `ItemDetailsPanel` in a `StackPanel` and bind its `DataContext` independently. Fence does this with `MerchantEditor.Controls.StoreItemExtrasPanel` (sell/buy price, infinite, store panel) — see Fence dev-architecture.

### Usage

```xml
<radoub:ItemDetailsPanel x:Name="ItemDetailsView"
                         AutomationProperties.AutomationId="ItemDetailsView"/>
```

```csharp
// Show item
ItemDetailsView.DataContext = itemViewModel;

// Clear
ItemDetailsView.DataContext = null;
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

## ModelPreviewGLControl

OpenGL renderer for NWN MDL models. Promoted from Quartermaster to `Radoub.UI` in PR #2156 (#1908 prep) so creatures, items, placeables, doors, tiles, and VFX can all render through one path. Inherits from Avalonia's `OpenGlControlBase` — GL lifecycle (init, render, deinit) is driven by Avalonia's compositor, not by host code.

### Companion types

All co-located in `Radoub.UI`:

| Type | Location | Purpose |
|------|----------|---------|
| `ModelPreviewGLControl` | `Radoub.UI.Controls` | Avalonia `OpenGlControlBase` subclass; main render loop, mesh upload, view matrix, debug mode |
| `OpenGLShaderManager` | `Radoub.UI.Controls` | GLSL program compile/link/bind, uniform location cache |
| `MeshSkipHeuristic` | `Radoub.UI.Controls` | Static helper — skip tiny bone-visualisation trimeshes (#2057) |
| `SmoothGroupNormals` | `Radoub.UI.Controls` | Per-corner normal computation using NWN smoothgroup semantics (#2026) |
| `VertexWelder` | `Radoub.UI.Controls` | Post-corner-expansion deduplication of `(position, normal, uv)` triples |
| `ModelViewController` | `Radoub.UI.Services` | Pure-math camera/orbit/zoom-at-cursor + animation-pose evaluation; no GL dependency |
| `TextureService` | `Radoub.UI.Services` | PLT/TGA/DDS texture loading, palette layered texture rendering, LRU caches (palette 128, rendered 64) |

### Memory hardening (preserved across the move)

- LRU caches in `TextureService` (palette 128, rendered 64) — sized to bound the worst-case to ~32 MB + ~256 MB
- `_shaderManager?.Cleanup()` called in `OpenGlDeinit` — host's `Unloaded` chain wraps it
- TRACE-level MDL parser logs (#2142 — was DEBUG, demoted to fix startup slowdown from ~165k log lines per session)
- `TextureService.PreferBifTextures` setter clears the cache (#1867 fix preserved)

### Ownership pattern (no DI container)

There is no DI container in this repo. `TextureService` is constructed per-MainWindow alongside `IGameDataService` (`new` in `App.axaml.cs` or `MainWindow.Lifecycle.cs`). The renderer reads it from its containing panel via `SetTextureService(...)`. PR #2156 did **not** introduce a singleton — Quartermaster keeps its construction site, and Relique (PR3) will construct its own instance the same way.

### Tech debt

- `ModelPreviewGLControl.cs` is 1542 lines — tracked in **#2127** for partial-class split (`Input.cs`, `Animation.cs`, `Textures.cs`, core). Independent cleanup, not blocking renderer reuse.

### Usage (host pattern)

```xml
<radoub:ModelPreviewGLControl x:Name="ModelPreviewGL"/>
```

```csharp
// In host's MainWindow lifecycle:
var textureService = new Radoub.UI.Services.TextureService(_gameDataService);
ModelPreviewGL.SetTextureService(textureService);

// Load a model (TextureService is already wired):
ModelPreviewGL.SetModel(mdlModel);
```

See `Quartermaster/Quartermaster/Views/Panels/AppearancePanel.axaml.cs` for the canonical wrapper pattern.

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

### TextureService

Promoted from Quartermaster in PR #2156. Loads PLT/TGA/DDS textures, renders palette layered textures (PLT) with character colors. LRU-bounded for memory safety:

- `_paletteCache` (capacity 128, ~32 MB ceiling) — raw `PaletteData` per ResRef
- `_renderedTextureCache` (capacity 64, ~256 MB ceiling) — RGBA bytes keyed by ResRef + color indices

`PreferBifTextures` setter invalidates both caches (#1867). Constructed per-MainWindow with `IGameDataService`. Co-located with `ModelPreviewGLControl` so any tool that wants 3D preview gets the same texture pipeline.

### ModelViewController

Pure-math camera + animation pose evaluator. No GL dependency, fully unit-testable. Owns orbit/zoom-at-cursor/pan state and computes per-node poses from MDL animations. Promoted from Quartermaster in PR #2156.

### MdlPartComposer

Generic skeleton+parts → composite `MdlModel` composer. Promoted from Quartermaster `ModelService.LoadPartBasedCreatureModel` in PR #2160 (PR3a of #1908). Two entry points:

```csharp
// Armor / creature body — meshes re-parented onto skeleton bones for animation pose lookup
public MdlModel? Compose(
    string skeletonResRef,
    IReadOnlyList<(string PartType, string ResRef)> parts,
    bool adjustSeams = true);

// Composite weapons — meshes aggregated under a synthetic root, no skeleton
public MdlModel? ComposeFlat(
    IReadOnlyList<string> partResRefs,
    string compositeName = "composite");
```

Constructor takes `IGameDataService` (for resource existence checks), a `Func<string, bool, MdlModel?> modelLoader` (so callers can share a model cache — QM passes its existing `ModelService.LoadModel`), and an optional `Func<string, string> boneNameForPart` (defaults to `MdlPartBoneMap.GetBoneNameForPart`).

**Behavior preserved verbatim from the QM extraction:**
- Mesh re-parenting under skeleton bones so animation pose lookup walks the parent chain (#2124)
- Body-part bitmap-field override (the stale-bitmap workaround for body-part MDL files)
- Head/neck/chest seam-overlap nudge with `MinSeamOverlap = 0.10f` world units (#1557)
- Composite bounds aggregation across all attached meshes via `UpdateCompositeBounds`

**Callers:**
- Quartermaster `ModelService.LoadPartBasedCreatureModel` (creature body — race/gender/phenotype prefix + armor overrides + human fallback resolved before the composer call)
- Relique 3D item preview (PR3b, #2157, in flight) — armor uses `Compose("pmh0", parts)` on a default mannequin; composite weapons use `ComposeFlat([b, m, t])`

**Tests:** `Radoub.UI.Tests/Services/MdlPartComposerTests.cs` (10 new tests), `MdlPartComposerBoneTransformTests.cs` (9 tests, migrated from QM), `MdlPartComposerSeamOverlapTests.cs` (6 tests, migrated from QM), `MdlPartNamingTests.cs` (7 tests, migrated from QM).

### MdlPartBoneMap

Static `GetBoneNameForPart(partType)` table that maps the 19 NWN body part types to their `_g`-suffixed skeleton bone names. Examples:

| Part type | Bone name |
|---|---|
| `head` | `head_g` |
| `neck` | `neck_g` |
| `chest` | `torso_g` |
| `robe` | `torso_g` |
| `pelvis` | `pelvis_g` |
| `belt` | `belt_g` |
| `shol` / `shor` | `lshoulder_g` / `rshoulder_g` |
| `bicepl` / `bicepr` | `lbicep_g` / `rbicep_g` |
| `forel` / `forer` | `lforearm_g` / `rforearm_g` |
| `handl` / `handr` | `lhand_g` / `rhand_g` |
| `legl` / `legr` | `lthigh_g` / `rthigh_g` |
| `shinl` / `shinr` | `lshin_g` / `rshin_g` |
| `footl` / `footr` | `lfoot_g` / `rfoot_g` |
| (unknown) | `{partType}_g` (fallback) |

Extracted from QM `ModelService.GetBoneNameForPart` in PR #2160. Pure switch expression; no state.

### MdlPartNaming

Static `BuildBodyPartName(prefix, partType, n)` → `{prefix}_{partType}{n:D3}`. The pure-string formatter for body-part MDL ResRefs (e.g., `pmh0_chest005`). Extracted from QM in PR #2160 alongside the composer.

### ItemModelResolver

Pure logic mapping a `UtiFile` to the MDL ResRefs needed to render its 3D preview. Shipped in PR #2157 (#1908 PR3b). Returned `ItemModelResolution` record:

```csharp
public sealed record ItemModelResolution(
    IReadOnlyList<string> MdlResRefs,
    bool HasArmorParts,        // ModelType == 3
    bool HasColorFields,       // ModelType is 1 or 3
    bool HasModel);
```

Naming conventions follow Aurora Item Format Section 4.1:

| ModelType | Pattern | Source on UTI |
|---|---|---|
| 0 Simple | `{ItemClass}_{NNN}` | `ModelPart1` |
| 1 Layered | `{ItemClass}_{NNN}` | `ModelPart1` |
| 2 Composite | `{ItemClass}_{b\|m\|t}_{NNN}` | `ModelPart1/2/3` (bottom/middle/top) |
| 3 Armor | `{mannequin}_{bodypart}{NNN}` | `ArmorParts` dict (default mannequin = `pmh0`) |

Each candidate ResRef is checked for existence via `IGameDataService.FindResource`; missing files are dropped from the returned list silently. For `ModelType=3` (armor), partial-armor rendering is preserved — if some but not all parts exist, the surviving parts are returned with `HasModel=true`.

**Callers**: Relique `ItemPreviewController` (consumes both the resolver and `MdlPartComposer` to drive the live 3D preview).

**Tests**: `Radoub.UI.Tests/Services/ItemModelResolverTests.cs` — 13 tests covering all 4 ModelTypes, partial-availability, missing MDL files, out-of-range BaseItem, null UTI, empty `ArmorParts` dict.

### PaletteColorService

Loads NWN palette TGA files for color swatch UI (used by the `ColorPickerWindow` and inline swatches in QM and Relique). Cached per-resref.

**Layer-2 palette correctness fix** (PR #2157 #1908): per Aurora item format spec § 2.1.2.4, every "2" color slot reads from the **same** palette file as its matching "1" slot:

| Slot | Palette file |
|---|---|
| Cloth1, Cloth2 | `pal_cloth01.tga` |
| Leather1, Leather2 | `pal_leath01.tga` |
| Metal1, Metal2 | `pal_armor01.tga` |
| Tattoo1, Tattoo2 | `pal_tattoo01.tga` |

There is no `pal_*02.tga` in NWN. The "1"/"2" suffix on color *fields* refers to which PLT layer pixel uses the looked-up color, not to a separate palette file. The matching mapping in `Radoub.Formats.Plt.PltLayers.GetPaletteResRef` was fixed in the same PR. `GetPalette` now logs DEBUG entries on TGA load failure (was silently returning null + gray fallback).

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

### Host App.axaml Requirement

Because `FileBrowserPanelBase` uses an Avalonia `DataGrid` (since #2198), every tool that embeds the panel **must** include the Avalonia DataGrid Fluent theme in its `App.axaml` `<Application.Styles>` block:

```xml
<StyleInclude Source="avares://Avalonia.Controls.DataGrid/Themes/Fluent.xaml"/>
```

Without this `StyleInclude`, the DataGrid measures to zero and the panel renders blank (no headers, no rows) even when `_filteredEntries` is fully populated. This regression was caught in Parley by #2210 (App.axaml was the only tool's App.axaml missing the include after #2198 landed).

For new tools, also add a matching font Style so DataGrid text follows the global font setting:

```xml
<Style Selector="DataGrid">
    <Setter Property="FontSize" Value="{DynamicResource GlobalFontSize}"/>
    <Setter Property="FontFamily" Value="{DynamicResource GlobalFontFamily}"/>
</Style>
```

Tool coverage (as of 2026-05-24): Parley ✅ (since #2210), Fence ✅, Relique ✅, Quartermaster ✅, Trebuchet ✅. Manifest does not currently embed a DataGrid, so the include is not required there yet — add it when/if Manifest adopts the file browser panel.

### Key Features

- Search filtering with sort-mode-aware watermark text (#2198)
- **DataGrid** with 4 sortable columns: ResRef, Name, Tag, Source (#2198 — was ListBox before)
- Click column header to sort by that field; module-first tier preserved by intercepting the `Sorting` event and cancelling DataGrid's built-in sort
- Single-click select, double-click open
- Right-click selects the row under the pointer before the context menu opens (#2106) — `ContextRequested` walks the visual tree to the `DataGridRow` and selects its `DataContext`. Without this, context-menu Opening handlers see `SelectedItem == null` and Copy-to-Module hides itself
- Count label showing file statistics (module + HAK totals)
- Collapse/expand with visual toggle (F4 shortcut)
- Context menu with delete support (disabled for HAK/vault entries)
- Async file loading with progress states
- Background metadata indexing populates Tag/DisplayLabel via `IndexMetadataAsync` hook (#2198)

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
| `IndexMetadataAsync(entries, ct)` | Populate `FileBrowserEntry.DisplayLabel` + `Tag` in background (#2198) |
| `RefreshEntryMetadataAsync(entry)` | Re-read metadata for one entry after save (#2198, host wire-up #2199) |
| `FindEntryByFilePath(filePath)` | Locate a row by full file path (case-insensitive) for save-flow refresh (#2199) |
| `SupportedSortModes` | Restrict sort modes; default all three. `DialogBrowserPanel` returns `[ResRef]` (#2198) |

### Sort + Search by Name/Tag (#2198, epic #2186)

Originally requested by Toblerone on Discord (2026-05-22) to help find resources in modules with inconsistent ResRef naming.

**`BrowserSortMode` enum**: `ResRef | Name | Tag`. Controls which `FileBrowserEntry` field the search box queries and which DataGrid column drives sort order.

**`FileBrowserEntry` additions**:

| Field | Purpose | Source |
|-------|---------|--------|
| `DisplayLabel` | Localized name (e.g., UTI.LocalizedName.GetDefault()) | Populated by `IndexMetadataAsync` |
| `Tag` | Script tag (e.g., UTI.Tag) | Populated by `IndexMetadataAsync` |
| `MetadataLoaded` | True once indexing attempted | Prevents redundant re-indexing |

**`BrowserSortLogic.FilterAndSort(entries, searchText, mode, [direction])`** — pure-logic test seam in `Radoub.UI.Controls`. Returns the filtered+sorted list. Module-first tier always preserved (`OrderBy(IsFromHak)` precedes the active sort key). Null `DisplayLabel`/`Tag` values sort to bottom of their tier in Name/Tag modes regardless of direction. The 4-arg overload takes a `BrowserSortDirection` (Ascending/Descending); the 3-arg overload defaults to Ascending for back-compat. 20 unit tests in `BrowserSortLogicTests.cs`.

**Direction toggle (#2200)**: column-header re-click flips direction; switching columns resets to Ascending (`SortMode` setter resets `_sortDirection`). Avalonia `DataGridColumn` doesn't expose a settable `SortDirection` (WPF-only API), so `SyncColumnSortIndicators` is a no-op stub — the visible row order reflects state correctly but the arrow indicator stays where the DataGrid bookkeeping places it.

**Indexing flow**:

```mermaid
sequenceDiagram
    participant U as User
    participant P as Panel
    participant L as LoadFilesAsync
    participant I as IndexMetadataAsync
    participant F as ApplyFilter

    U->>P: Set ModulePath
    P->>P: CancelIndexing (cancel prior CTS)
    P->>L: Load entries (ResRef only, fast)
    L-->>P: _allEntries
    P->>F: Apply current filter, render rows
    P->>I: KickoffIndexing (new CTS, Task.Run)
    Note over I: Background — yields every 50 entries
    I-->>P: Populates DisplayLabel + Tag on each entry
    I->>F: ApplyFilter on UI thread when done
    F-->>U: Rows re-render with fresh Name/Tag
```

**Cancellation**: `_indexingCts` is recreated on every `ModulePath` change. The token is honored between entries and inside any tool-specific batched I/O. `KickoffIndexing` is also called after `MergeAdditionalEntries` (HAK/BIF toggle), so newly added entries get indexed without re-running the whole pass.

**Watermark**: SearchBox watermark switches by active sort mode ("Search by resref...", "Search by name...", "Search by tag...").

**Hidden columns**: `SupportedSortModes` controls column visibility. Parley `DialogBrowserPanel` returns `[ResRef]` and the Name + Tag columns are hidden — DLG has no Tag/LocName equivalents.

### Save-Flow Row Refresh (#2199)

After a host tool (Relique etc.) saves a file, the corresponding browser row should reflect new Tag/Name without a full reindex. Wire-up uses two seams in `Radoub.UI.Controls`:

| Component | Purpose |
|-----------|---------|
| `IBrowserRowRefresher` | Interface — host-tool-facing hook (`Task RefreshRowAsync(string filePath)`) |
| `BrowserSaveNotifier.NotifyAsync(refresher, filePath)` | Null-safe static helper. Returns `Task.CompletedTask` on null refresher or null/empty path |
| `FileBrowserPanelBase.FindEntryByFilePath(filePath)` | Locate row by full path (case-insensitive); skips HAK/BIF rows (null `FilePath`) |
| `ItemBrowserPanel.RefreshEntryFromDiskAsync(entry)` | Pure-static disk-read helper — parses UTI bytes, updates `entry.Tag` + `entry.DisplayLabel` |
| `ItemBrowserPanel.RefreshRowAsync(filePath)` | `IBrowserRowRefresher` implementation — composes `FindEntryByFilePath` + `RefreshEntryFromDiskAsync` |

**Host wire-up** (Relique pattern):

```csharp
// In SaveCurrentFileAsync, after a successful write:
_ = BrowserSaveNotifier.NotifyAsync(ItemBrowserPanel, _currentFilePath);
```

Fire-and-forget — save flow does not block on UI refresh. `BrowserSaveNotifier` swallows null/empty inputs so failed saves and pre-init calls are safe.

**Regression guard**: the seam is named, single-purpose, and grep-able. `BrowserSaveNotifierTests` exercises the contract with a fake `IBrowserRowRefresher` so future refactors that drop the call site have a test surface to fail against. End-to-end `NotifyAsync_DrivesRefreshThroughFakeRefresher_FullPath` writes a UTI, rewrites it, calls `NotifyAsync`, asserts the entry reflects the new bytes.

**Per-tool implementation status**:

| Tool | Implements `IBrowserRowRefresher`? | Wired into save flow? |
|------|-----------------------------------|-----------------------|
| Relique `ItemBrowserPanel` | Yes (#2199) | Yes (`SaveCurrentFileAsync`) |
| Fence `StoreBrowserPanel` | Yes (#2200) | Yes (`SaveFile`) |
| Quartermaster `CreatureBrowserPanel` | Yes (#2201) | Yes (`SaveFile`) |
| Parley `DialogBrowserPanel` | N/A — DLG has no Tag/LocName | — |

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
| `CreatureBrowserPanel` | Quartermaster | `.utc` (+ `.bic`) | BIF+HAK → TemplateResRef/Tag/FirstName via UtcReader/Writer | BIC/UTC distinction, vault support (local/server/DM); **`IndexMetadataAsync` override** (#2201) populates Tag + FirstName/LastName via a GFF-direct read helper that accepts both UTC and BIC file types (UtcReader/BicReader would otherwise reject the wrong header) with an optional `PaletteCache : ISharedPaletteCacheService` cache-hit shortcut for warmed BIF/HAK entries. Module + vault rows always GFF-read; ServerVault rows skip the cache (disambiguated `entry.Name = "{resref} ({playerName})"` does not match a ResRef-keyed cache and there is no shared-cache benefit for per-user vault BICs). |
| `ItemBrowserPanel` | Relique | `.uti` | BIF+HAK → TemplateResRef/Tag/LocalizedName via UtiReader/Writer (#2106) | Module/HAK/Base Game checkboxes; HAK scanning with static cache; BIF scanning via `IGameDataService.ListResources(ResourceTypes.Uti).Where(Source==Bif)`; static `IsItemArchiveEntry` and `ExtractItemArchiveBytes` exposed publicly so consumer tools can route archive previews into a read-only editor (Relique uses these for the `🔒 Read-Only` preview path); **`IndexMetadataAsync` override** populates Tag + LocalizedName via existing `ReadSourceMetadataAsync` (#2198) with an optional `PaletteCache : ISharedPaletteCacheService` cache-hit shortcut for warmed BIF/HAK entries |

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
- BrowserSortLogic sort + filter across all 3 modes, null handling, module-first tier preservation (#2198), + ASC/DESC direction with module-first + null-last preserved both directions (#2200) — 20 tests
- StoreBrowserPanel TryFillFromCache (5 tests), RefreshEntryFromDiskAsync (4 tests), BuildPaletteItemFromUtm (3 tests) — Fence Sprint 3 adoption (#2200) — 12 tests
- ItemBrowserPanel.TryFillFromCache cache hit/miss/case-insensitive/null fields (#2198) — 5 tests
- FileBrowserPanelBase.FindEntryByFilePath exact/case-insensitive/null/HAK-skip paths (#2199) — 6 tests
- ItemBrowserPanel.RefreshEntryFromDiskAsync happy-path round-trip + null FilePath / missing file / corrupt UTI no-ops (#2199) — 4 tests
- BrowserSaveNotifier null-safe contract + end-to-end refresh via fake refresher (#2199) — 5 tests

---

*Page freshness: 2026-05-24* <!-- updated by PR #2160 + PR #2157 + PR #2165 + PR #2204 + PR #2208 + PR #2209 + PR #2213 + PR #2214 -->

