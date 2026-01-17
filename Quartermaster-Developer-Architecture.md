# Quartermaster Developer Architecture

Technical documentation for Quartermaster (Creature Editor) development.

---

## Overview

Quartermaster is a creature and inventory editor for Neverwinter Nights. It edits UTC (creature blueprint) and BIC (player character) files.

**Status**: Alpha (active development)
**Current Version**: 0.1.36
**Dependencies**: Radoub.Formats, Radoub.UI, Radoub.TestUtilities

---

## Project Structure

```
Quartermaster/
├── CHANGELOG.md
├── CLAUDE.md (tool-specific guidance)
├── Quartermaster/
│   ├── App.axaml(.cs)
│   ├── Views/
│   │   ├── MainWindow.axaml(.cs)
│   │   ├── Dialogs/
│   │   │   ├── ClassPickerWindow.axaml(.cs)
│   │   │   ├── ColorPickerWindow.axaml(.cs)
│   │   │   ├── FactionPickerWindow.axaml(.cs)
│   │   │   ├── PackagePickerWindow.axaml(.cs)
│   │   │   └── SettingsWindow.axaml(.cs)
│   │   ├── Panels/
│   │   │   ├── BasePanelControl.cs         # Abstract base class
│   │   │   ├── ComboBoxHelper.cs           # Generic tag selection
│   │   │   ├── StatsPanel.axaml(.cs)       # Read-only stats display
│   │   │   ├── ClassesPanel.axaml(.cs)     # Editable class/race/alignment
│   │   │   ├── SkillsPanel.axaml(.cs)      # Editable skill ranks
│   │   │   ├── FeatsPanel.axaml(.cs)       # Editable feat selection
│   │   │   ├── SpellsPanel.axaml(.cs)      # Editable spells (partials)
│   │   │   ├── ScriptsPanel.axaml(.cs)     # Event scripts editing
│   │   │   ├── AdvancedPanel.axaml(.cs)    # Flags, behavior, blueprint
│   │   │   ├── AppearancePanel.axaml(.cs)  # Appearance (partials)
│   │   │   ├── InventoryPanel.axaml(.cs)   # Equipment/backpack
│   │   │   └── PlaceholderPanel.axaml(.cs) # "Coming Soon" placeholder
│   │   └── Helpers/
│   │       └── DialogHelper.cs
│   ├── ViewModels/
│   │   └── BindableBase.cs                 # INotifyPropertyChanged base
│   └── Services/
│       ├── CommandLineService.cs
│       ├── SettingsService.cs
│       ├── CharacterSheetService.cs        # Text/Markdown export
│       ├── CreatureDisplayService.cs       # Core lookups + delegation
│       ├── SkillService.cs                 # Skill data
│       ├── FeatService.cs                  # Feat data
│       ├── AppearanceService.cs            # Appearance/portrait data
│       ├── SpellService.cs                 # Spell data
│       ├── ItemIconService.cs              # Item icon resolution
│       ├── ModelService.cs                 # 3D model lookups
│       ├── TextureService.cs               # Texture file handling
│       ├── PaletteColorService.cs          # Color palette data
│       └── QuartermasterScriptBrowserContext.cs
└── Quartermaster.Tests/
    ├── TestCollections.cs
    ├── CommandLineServiceTests.cs
    ├── SettingsServiceTests.cs
    └── CreatureDisplayServiceTests.cs
```

---

## Architecture Patterns

### Panel-Based UI

MainWindow uses a tab-based panel architecture. Panels extend `BasePanelControl`:

**BasePanelControl** provides:
- `CurrentCreature` - Reference to loaded UtcFile
- `IsLoading` - Prevents event handlers during data binding
- `LoadCreature()` - Abstract, populates from UtcFile
- `ClearPanel()` - Abstract, resets to empty state
- `DeferLoadingReset()` - Defers clearing IsLoading via Dispatcher
- `SetText()`, `SetCheckBox()`, `SetTextBox()` - Null-safe helpers

**ComboBoxHelper** provides generic tag selection:
- `SelectByTag<T>()` - Finds item by Tag, adds if not found
- `GetSelectedTag<T>()` - Gets selected item's Tag value

Events for dirty tracking (e.g., `CharacterChanged`, `AlignmentChanged`)

```mermaid
flowchart LR
    MW[MainWindow] --> CP[CharacterPanel]
    MW --> CLP[ClassesPanel]
    MW --> SP[StatsPanel]
    MW --> FP[FeatsPanel]
    CP --> CDS[CreatureDisplayService]
    CLP --> CDS
    SP --> CDS
    FP --> CDS
    CDS --> GDS[IGameDataService]
```

### CreatureDisplayService

Central service for 2DA/TLK lookups. Delegates to focused services for specific domains.

```mermaid
flowchart TB
    CDS[CreatureDisplayService] --> SS[SkillService]
    CDS --> FS[FeatService]
    CDS --> AS[AppearanceService]
    CDS --> SPS[SpellService]
    SS --> GDS[IGameDataService]
    FS --> GDS
    AS --> GDS
    SPS --> GDS
    FS --> SS
```

**Core methods** (CreatureDisplayService):
| Method | Purpose |
|--------|---------|
| `GetRaceName(byte)` | Race name from racialtypes.2da |
| `GetClassName(int)` | Class name from classes.2da |
| `CalculateBaseAttackBonus()` | BAB from class levels |

**Focused services** (accessed via `Skills`, `Feats`, `Appearances`, `Spells` properties):

| Service | Key Methods |
|---------|-------------|
| `SkillService` | `GetSkillName()`, `IsClassSkill()`, `GetCombinedClassSkillIds()` |
| `FeatService` | `GetFeatName()`, `GetFeatCategory()`, `CheckFeatPrerequisites()` |
| `AppearanceService` | `GetAppearanceName()`, `GetAllPortraits()`, `GetAllFactions()` |
| `SpellService` | `GetSpellName()`, `GetSpellInfo()`, `IsCasterClass()` |
| `ItemIconService` | `GetItemIconPath()`, `ResolveIcon()` |
| `ModelService` | `GetModelPath()`, `FindModelResource()` |
| `TextureService` | `GetTexturePath()`, `LoadTexture()` |
| `PaletteColorService` | `GetColorByIndex()`, `GetPaletteColors()` |
| `CharacterSheetService` | `ExportAsText()`, `ExportAsMarkdown()` |

**Pattern**: 2DA lookup first, hardcoded fallback only if unavailable. Backward-compatible delegation methods preserved on CreatureDisplayService.

### CharacterSheetService

Exports creature data as formatted text or Markdown character sheets:

```csharp
var sheetService = new CharacterSheetService(_displayService);

// Export as plain text
string textSheet = sheetService.ExportAsText(creature);

// Export as Markdown
string mdSheet = sheetService.ExportAsMarkdown(creature);
```

**Output includes**: Name, race, classes, ability scores, skills, feats, spells, equipment summary.

### ColorPickerWindow

PLT (Palette Layer Texture) color selection for creature appearance:

```csharp
var picker = new ColorPickerWindow(
    _paletteService.GetPaletteColors(),
    currentColorIndex);
await picker.ShowDialog(parentWindow);

if (picker.Confirmed)
{
    creature.Skin_Neck = picker.SelectedColorIndex;
}
```

**Features**:
- Grid of available colors from PLT palette
- Preview of selected color
- Used for skin, hair, tattoo colors

### Picker Dialog Pattern

For complex selections, use modal picker windows (e.g., `PackagePickerWindow`, `FactionPickerWindow`):

```csharp
var packages = _displayService.GetAllPackages();
var picker = new PackagePickerWindow(packages, _currentCreature.StartingPackage);
await picker.ShowDialog(parentWindow);

if (picker.Confirmed && picker.SelectedPackageId.HasValue)
{
    _currentCreature.StartingPackage = picker.SelectedPackageId.Value;
    PackageChanged?.Invoke(this, EventArgs.Empty);
}
```

### Service Singleton Pattern

Settings and theme services use lazy singleton:

```csharp
public class SettingsService : INotifyPropertyChanged
{
    private static readonly Lazy<SettingsService> _instance =
        new(() => new SettingsService());

    public static SettingsService Instance => _instance.Value;

    private SettingsService() { Load(); }
}
```

---

## SpellsPanel Architecture

SpellsPanel displays and edits creature spell lists (KnownSpells, MemorizedSpells).

### Data Flow

```mermaid
flowchart LR
    UC[UtcFile.ClassList] --> SP[SpellsPanel]
    SP --> KS[_knownSpellIds HashSet]
    SP --> MS[_memorizedSpellIds HashSet]
    SP --> VM[SpellListViewModel]
    VM --> UI[CheckBoxes]
    UI -->|toggle| Handler[OnSpellKnownChanged]
    Handler --> UC
```

### Key Components

| Component | Purpose |
|-----------|---------|
| `_knownSpellIds` | HashSet tracking known spell IDs for current class |
| `_memorizedSpellIds` | HashSet tracking memorized spell IDs |
| `_isSpontaneousCaster` | Flag to disable Memorized column for Sorcerer/Bard |
| `SpellListViewModel` | Per-spell row with Known/Memorized checkboxes |

### Caster Type Handling

```csharp
// Check classes.2da MemorizesSpells column
_isSpontaneousCaster = _displayService.IsSpontaneousCaster(classEntry.Class);

// Spontaneous casters (Sorcerer/Bard): Memorized column disabled
// Prepared casters (Wizard/Cleric): Both columns enabled
```

### Checkbox Logic

| Checkbox | Enabled When |
|----------|--------------|
| Known (K) | Spell available to class (not blocked) |
| Memorized (M) | Known=true AND not spontaneous caster |

When Known unchecked → automatically unchecks Memorized and removes from both lists.

---

## Item Resolution Order

When loading creature inventory, items are resolved in this order:

```mermaid
flowchart TB
    Request[Find Item UTI] --> Module
    Module{Module Directory} -->|Found| Return[Load UTI]
    Module -->|Not Found| Override
    Override{Override Folder} -->|Found| Return
    Override -->|Not Found| HAK
    HAK{HAK Files} -->|Found| Return
    HAK -->|Not Found| BIF
    BIF{BIF via KEY} -->|Found| Return
    BIF -->|Not Found| Placeholder[Create Placeholder]
```

**Implementation** (MainWindow.Inventory.cs):

```csharp
private ItemViewModel CreateItemViewModel(InventoryItem item)
{
    // 1. Try module directory
    var localPath = Path.Combine(_moduleDirectory, item.InventoryRes + ".uti");
    if (File.Exists(localPath))
        return LoadFromFile(localPath);

    // 2-4. Try GameDataService (Override → HAK → BIF)
    var data = _gameDataService.FindResource(item.InventoryRes, ResourceTypes.Uti);
    if (data != null)
        return LoadFromData(data);

    // 5. Placeholder
    return CreatePlaceholder(item.InventoryRes);
}
```

---

## Shared Dependencies

### Radoub.Formats

| Component | Usage |
|-----------|-------|
| `UtcReader` / `UtcWriter` | Read/write creature files (incl. spell lists) |
| `BicReader` / `BicWriter` | Read/write player character files (incl. spell lists) |
| `UtiReader` / `UtiWriter` | Read/write item files |
| `GameDataService` | BIF/TLK/2DA lookups |
| `EquipmentSlots` | Slot ID constants |

### Radoub.UI

| Component | Usage |
|-----------|-------|
| `ItemListView` | Backpack DataGrid |
| `EquipmentSlotsPanel` | Equipment slot display |
| `ItemFilterPanel` | Backpack filtering |
| `ItemViewModelFactory` | Create ItemViewModels with resolved names |

---

## UI Layout

MainWindow 3-panel layout:

```
┌─────────────────────────────────────────────────────┐
│ Menu Bar                                             │
├─────────────────────────────────────────────────────┤
│ ┌─────────────┐ ┌─────────────────┐ ┌─────────────┐ │
│ │ Equipment   │ │ Backpack        │ │ Palette     │ │
│ │ Slots       │ │ (ItemListView)  │ │ (Future)    │ │
│ │             │ │                 │ │             │ │
│ │ [Head]      │ │ [Filter Panel]  │ │ [Categories]│ │
│ │ [Chest]     │ │ ┌─────────────┐ │ │ [Items]     │ │
│ │ [Boots]     │ │ │ Item Grid   │ │ │             │ │
│ │ ...         │ │ │             │ │ │             │ │
│ │             │ │ └─────────────┘ │ │             │ │
│ └─────────────┘ └─────────────────┘ └─────────────┘ │
├─────────────────────────────────────────────────────┤
│ Status Bar                                          │
└─────────────────────────────────────────────────────┘
```

---

## File Operations (MainWindow.FileOps.cs)

### Opening Files

```csharp
public async Task OpenFileAsync(string path)
{
    if (!await CheckUnsavedChangesAsync()) return;

    var extension = Path.GetExtension(path).ToLower();
    _currentCreature = extension switch
    {
        ".utc" => UtcReader.Read(path),
        ".bic" => BicReader.Read(path),
        _ => throw new NotSupportedException($"Unknown format: {extension}")
    };

    _currentFilePath = path;
    _moduleDirectory = Path.GetDirectoryName(path)!;
    PopulateFromCreature();
    UpdateRecentFiles(path);
}
```

### Saving Files

```csharp
public async Task SaveFileAsync()
{
    UpdateCreatureFromUI();

    var data = _currentCreature is BicFile bic
        ? BicWriter.Write(bic)
        : UtcWriter.Write(_currentCreature);

    await File.WriteAllBytesAsync(_currentFilePath, data);
    _hasUnsavedChanges = false;
}
```

---

## Testing

### Unit Tests (Quartermaster.Tests)

```bash
dotnet test Quartermaster/Quartermaster.Tests
```

| Test Class | Tests | Coverage |
|------------|-------|----------|
| CommandLineServiceTests | 9 | Help flags, file flags, bare paths, case insensitivity |
| SettingsServiceTests | 8 | Singleton, property ranges, recent files, persistence |
| CreatureDisplayServiceTests | 4 | Race/class lookups, BAB calculation, saves, fallbacks |

**Testing Notes**:
- `TestCollections.cs` disables test parallelization to avoid singleton conflicts
- Tests use `MockGameDataService` from `Radoub.TestUtilities` for reproducible data
- Environment variable `QUARTERMASTER_TEST_ROOT` overrides settings directory

### Integration Tests (Radoub.IntegrationTests)

```bash
dotnet test Radoub.IntegrationTests --filter "Category=Smoke&FullyQualifiedName~Quartermaster"
```

| Test | Purpose |
|------|---------|
| Launch_ShowsMainWindow | App starts without crash |
| OpenFile_DisplaysCreature | File loading works |
| Exit_Closes | Clean shutdown |

---

## Known Limitations

Current alpha limitations:

| Feature | Status | Issue |
|---------|--------|-------|
| Equipment slot display | Partial | Visual population incomplete |
| Item palette | Not implemented | #580 |
| Item editing | View-only | Future epic |
| Drag-drop equipment ↔ backpack | Not implemented | #580 |
| Class editing | View-only | Future epic |
| Levelup wizard | Not implemented | Future epic |

---

## Development Checklist

When adding features:

- [ ] Add to appropriate partial class or create new partial
- [ ] Follow existing service singleton pattern
- [ ] Add unit tests for services/logic
- [ ] Update CHANGELOG (Radoub level)
- [ ] Use Radoub.UI components for inventory UI

---

## Commit Conventions

Use `[Quartermaster]` prefix (changes tracked in Quartermaster CHANGELOG):

```bash
[Quartermaster] feat: Add equipment drag-drop (#XXX)
[Quartermaster] fix: Correct BIC corruption on save (#XXX)
```

---

## Related Documentation

- [Radoub.Formats](Radoub-Formats) - UTC, BIC, UTI parsers
- [Radoub.UI](Radoub-UI-Developer) - Shared inventory components
- [Radoub-Formats-UTC](Radoub-Formats-UTC) - UTC format details
- [Radoub-Formats-BIC](Radoub-Formats-BIC) - BIC format details

---

*Page freshness: 2026-01-17*
