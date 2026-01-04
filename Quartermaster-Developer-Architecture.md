# Quartermaster Developer Architecture

Technical documentation for Quartermaster (Creature Editor) development.

---

## Overview

Quartermaster is a creature and inventory editor for Neverwinter Nights. It edits UTC (creature blueprint) and BIC (player character) files.

**Status**: Alpha (active development)
**Current Version**: 0.1.24
**Dependencies**: Radoub.Formats, Radoub.UI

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
│   │   │   ├── FactionPickerWindow.axaml(.cs)
│   │   │   └── PackagePickerWindow.axaml(.cs)
│   │   ├── Panels/
│   │   │   ├── CharacterPanel.axaml(.cs)
│   │   │   ├── ClassesPanel.axaml(.cs)
│   │   │   ├── StatsPanel.axaml(.cs)
│   │   │   ├── FeatsPanel.axaml(.cs)
│   │   │   ├── SkillsPanel.axaml(.cs)
│   │   │   ├── SpellsPanel.axaml(.cs)
│   │   │   ├── AppearancePanel.axaml(.cs)
│   │   │   └── InventoryPanel.axaml(.cs)
│   │   └── Helpers/
│   │       └── DialogHelper.cs
│   └── Services/
│       ├── CommandLineService.cs
│       ├── SettingsService.cs
│       ├── ThemeManager.cs
│       └── CreatureDisplayService.cs  # 2DA/TLK lookups
└── Quartermaster.Tests/
    └── ...
```

---

## Architecture Patterns

### Panel-Based UI

MainWindow uses a tab-based panel architecture. Each panel is a UserControl with:
- `SetDisplayService()` - Receives CreatureDisplayService for 2DA/TLK lookups
- `LoadCreature()` - Populates from UtcFile
- `ClearPanel()` - Resets to empty state
- Events for dirty tracking (e.g., `CharacterChanged`, `AlignmentChanged`)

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

Central service for 2DA/TLK lookups. Avoids hardcoding game data.

| Method | Purpose |
|--------|---------|
| `GetRaceName(byte)` | Race name from racialtypes.2da |
| `GetAllRaces()` | All races for dropdowns |
| `GetClassName(int)` | Class name from classes.2da |
| `GetPackageName(byte)` | Package name from packages.2da |
| `GetAllPackages()` | All packages for picker |
| `GetFeatName(int)` | Feat name from feat.2da |
| `GetSkillName(int)` | Skill name from skills.2da |
| `GetSpellName(int)` | Spell name from spells.2da |
| `GetSpellInfo(int)` | Spell details (level, school, class availability) |
| `IsCasterClass(int)` | Check if class has spellcasting |
| `IsSpontaneousCaster(int)` | Check if class is spontaneous (Sorcerer/Bard) |
| `GetSpellSlots(int, int)` | Spell slots per level for class/level |

**Pattern**: Always load from 2DA first, fall back to hardcoded only if 2DA unavailable.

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
| CommandLineServiceTests | 9 | Argument parsing |
| SettingsServiceTests | 12 | Property constraints, defaults |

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

*Page freshness: 2026-01-03*
