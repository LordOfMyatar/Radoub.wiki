# Quartermaster Developer Architecture

Technical documentation for Quartermaster (Creature Editor) development.

---

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Architecture Patterns](#architecture-patterns)
- [New Character Wizard](#new-character-wizard)
- [Level Up Wizard](#level-up-wizard)
- [3D Preview System](#3d-preview-system)
- [SpellsPanel Architecture](#spellspanel-architecture)
- [Item Resolution Order](#item-resolution-order)
- [Shared Dependencies](#shared-dependencies)
- [UI Layout](#ui-layout)
- [File Operations](#file-operations)
- [Testing](#testing)
- [Known Limitations](#known-limitations)
- [Development Checklist](#development-checklist)
- [Related Documentation](#related-documentation)

---

## Overview

Quartermaster is a creature and inventory editor for Neverwinter Nights. It edits UTC (creature blueprint) and BIC (player character) files.

**Status**: Alpha (active development)
**Current Version**: v0.2.18-alpha
**Dependencies**: Radoub.Formats, Radoub.UI, Radoub.TestUtilities

---

## Project Structure

```
Quartermaster/
├── CHANGELOG.md
├── CLAUDE.md (tool-specific guidance)
├── Quartermaster/
│   ├── App.axaml(.cs)
│   ├── Program.cs
│   ├── Controls/
│   │   └── ModelPreviewGLControl.cs      # OpenGL 3D model preview
│   ├── Views/
│   │   ├── MainWindow.axaml(.cs)         # Main window (9 partial files)
│   │   ├── MainWindow.CreatureBrowser.cs
│   │   ├── MainWindow.FileOps.cs
│   │   ├── MainWindow.FileValidation.cs
│   │   ├── MainWindow.Inventory.cs
│   │   ├── MainWindow.ItemPalette.cs
│   │   ├── MainWindow.ItemResolution.cs
│   │   ├── MainWindow.Lifecycle.cs
│   │   ├── MainWindow.MenuDialogs.cs
│   │   ├── PortraitBrowserWindow.axaml(.cs)
│   │   ├── SoundsetBrowserWindow.axaml(.cs)
│   │   ├── Helpers/
│   │   │   └── DialogHelper.cs
│   │   ├── Dialogs/
│   │   │   ├── SettingsWindow.axaml(.cs)  # Settings (2 partials)
│   │   │   ├── SettingsWindow.Paths.cs
│   │   │   ├── NewCharacterWizardWindow.axaml(.cs) # Wizard (9 partials)
│   │   │   ├── NewCharacterWizardWindow.Race.cs
│   │   │   ├── NewCharacterWizardWindow.Appearance.cs
│   │   │   ├── NewCharacterWizardWindow.ClassSelection.cs
│   │   │   ├── NewCharacterWizardWindow.Abilities.cs
│   │   │   ├── NewCharacterWizardWindow.Skills.cs
│   │   │   ├── NewCharacterWizardWindow.Feats.cs
│   │   │   ├── NewCharacterWizardWindow.EquipmentAndSummary.cs
│   │   │   ├── NewCharacterWizardWindow.BuildCreature.cs
│   │   │   ├── LevelUpWizardWindow.axaml(.cs)     # Wizard (6 partials)
│   │   │   ├── LevelUpWizardWindow.ClassSelection.cs
│   │   │   ├── LevelUpWizardWindow.FeatSelection.cs
│   │   │   ├── LevelUpWizardWindow.SkillAllocation.cs
│   │   │   ├── LevelUpWizardWindow.SpellSelection.cs
│   │   │   ├── LevelUpWizardWindow.SummaryAndApply.cs
│   │   │   ├── ClassBrowserWindow.axaml(.cs)
│   │   │   ├── ClassPickerWindow.axaml(.cs)
│   │   │   ├── ColorPickerWindow.axaml(.cs)
│   │   │   ├── FactionPickerWindow.axaml(.cs)
│   │   │   ├── PackagePickerWindow.axaml(.cs)
│   │   │   └── SpellPickerWindow.axaml(.cs)
│   │   └── Panels/
│   │       ├── BasePanelControl.cs         # Abstract base class
│   │       ├── ComboBoxHelper.cs           # Generic tag selection
│   │       ├── StatsPanel.axaml(.cs)       # Ability scores, combat, saves (4 partials)
│   │       ├── StatsPanel.Abilities.cs
│   │       ├── StatsPanel.Combat.cs
│   │       ├── StatsPanel.Saves.cs
│   │       ├── ClassesPanel.axaml(.cs)     # Class levels, alignment
│   │       ├── SkillsPanel.axaml(.cs)      # Skill ranks with progress bars
│   │       ├── FeatsPanel.axaml(.cs)       # Feat selection (5 partials)
│   │       ├── FeatsPanel.Display.cs
│   │       ├── FeatsPanel.Search.cs
│   │       ├── FeatsPanel.Selection.cs
│   │       ├── FeatsPanel.SpecialAbilities.cs
│   │       ├── SpellsPanel.axaml(.cs)      # Known/memorized spells (4 partials)
│   │       ├── SpellsPanel.DataLoading.cs
│   │       ├── SpellsPanel.EventHandlers.cs
│   │       ├── SpellsPanel.SummaryBuilders.cs
│   │       ├── InventoryPanel.axaml(.cs)   # Equipment/backpack/palette
│   │       ├── ScriptsPanel.axaml(.cs)     # Event scripts
│   │       ├── AdvancedPanel.axaml(.cs)    # Flags, behavior, variables
│   │       ├── AppearancePanel.axaml(.cs)  # 3D preview + colors (3 partials)
│   │       ├── AppearancePanel.DataLoading.cs
│   │       ├── AppearancePanel.EventHandlers.cs
│   │       ├── CharacterPanel.axaml(.cs)   # Name, portrait, soundset (3 partials)
│   │       ├── CharacterPanel.Dialogs.cs
│   │       ├── CharacterPanel.Soundset.cs
│   │       ├── QuickBarPanel.axaml(.cs)    # Quick access bar
│   │       └── PlaceholderPanel.axaml(.cs) # "Coming Soon" placeholder
│   ├── ViewModels/
│   │   ├── BindableBase.cs                 # INotifyPropertyChanged base
│   │   ├── RelayCommand.cs                 # ICommand implementation
│   │   ├── FeatListViewModel.cs
│   │   ├── SpellListViewModel.cs
│   │   ├── SpecialAbilityViewModel.cs
│   │   └── VariableViewModel.cs
│   └── Services/
│       ├── AbilityPointBuyService.cs       # D&D 3.5e point-buy allocation
│       ├── AppearanceService.cs            # Appearance/portrait/soundset data
│       ├── CharacterCreationService.cs     # NCW build logic (UI-independent)
│       ├── CharacterSheetService.cs        # Text/Markdown export
│       ├── ClassService.cs                 # NWN class data
│       ├── CommandLineService.cs           # CLI argument parsing
│       ├── CreatureDisplayService.cs       # Core lookups (partial)
│       ├── CreatureDisplayService.Combat.cs # Combat stats (partial)
│       ├── FeatCacheService.cs             # Feat data caching
│       ├── FeatService.cs                  # Feat lookup, prereqs, auto-assign
│       ├── ItemIconService.cs              # Item icon resolution
│       ├── LevelHistoryService.cs          # Level progression tracking
│       ├── LevelUpApplicationService.cs    # LUW apply logic (UI-independent)
│       ├── ModelService.cs                 # 3D model loading
│       ├── ModularPaletteCacheService.cs   # Multi-source item caching
│       ├── PaletteColorService.cs          # PLT color palette data
│       ├── QuartermasterScriptBrowserContext.cs
│       ├── SettingsService.cs              # User preferences
│       ├── SkillService.cs                 # Skill calculations
│       ├── SpellService.cs                 # Spell lookup, auto-assign
│       └── TextureService.cs               # PLT/TGA/DDS texture handling
└── Quartermaster.Tests/
    ├── TestCollections.cs
    ├── AbilityPointBuyServiceTests.cs
    ├── AppearanceAnalysisTests.cs
    ├── CharacterCreationServiceTests.cs
    ├── CharacterSheetServiceTests.cs
    ├── CommandLineServiceTests.cs
    ├── CreatureDisplayServiceTests.cs
    ├── FeatServiceTests.cs
    ├── LevelHistoryServiceTests.cs
    ├── LevelUpApplicationServiceTests.cs
    ├── RoundTripValidationTests.cs
    ├── SettingsServiceTests.cs
    ├── SkillServiceTests.cs
    └── SpellServiceTests.cs
```

---

## Architecture Patterns

[Table of Contents](#table-of-contents)

### Panel-Based UI

MainWindow uses sidebar navigation with content panels. Panels extend `BasePanelControl`:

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

### Partial Class Organization

Quartermaster uses C# partial classes extensively (~500 lines max per file).

| Class | Partials | Total Lines |
|-------|----------|-------------|
| **MainWindow** | 9 | ~3,392 |
| **NewCharacterWizardWindow** | 9 | ~3,572 |
| **LevelUpWizardWindow** | 6 | ~2,100 |
| **FeatsPanel** | 5 | ~1,109 |
| **SpellsPanel** | 4 | ~1,810 |
| **StatsPanel** | 4 | ~880 |
| **AppearancePanel** | 3 | ~921 |
| **CharacterPanel** | 3 | ~959 |
| **CreatureDisplayService** | 2 | ~927 |
| **SettingsWindow** | 2 | ~805 |

Naming convention: `ClassName.Concern.cs` (e.g., `MainWindow.FileOps.cs`)

### CreatureDisplayService

Central service for 2DA/TLK lookups. Delegates to focused services for specific domains.

```mermaid
flowchart TB
    CDS[CreatureDisplayService] --> SS[SkillService]
    CDS --> FS[FeatService]
    CDS --> AS[AppearanceService]
    CDS --> SPS[SpellService]
    CDS --> CS[ClassService]
    SS --> GDS[IGameDataService]
    FS --> GDS
    AS --> GDS
    SPS --> GDS
    CS --> GDS
    FS --> SS
```

**Core methods** (CreatureDisplayService):
| Method | Purpose |
|--------|---------|
| `GetRaceName(byte)` | Race name from racialtypes.2da |
| `GetClassName(int)` | Class name from classes.2da |
| `CalculateBaseAttackBonus()` | BAB from class levels |
| `GetRacialExtraFeatsAtFirstLevel()` | Bonus feats by race |
| `GetRacialExtraSkillPointsPerLevel()` | Bonus skill points by race |
| `GetRacialDefaultAppearance()` | Default appearance for race |
| `IsDivineCaster()` | Dynamic detection from 2DA |

**Focused services** (accessed via properties):

| Service | Key Methods |
|---------|-------------|
| `SkillService` | `GetSkillName()`, `IsClassSkill()`, `GetCombinedClassSkillIds()` |
| `FeatService` | `GetFeatName()`, `GetFeatCategory()`, `CheckFeatPrerequisites()`, `GetClassFeatsGrantedAtLevel()`, `GetLevelUpFeatCount()` |
| `ClassService` | Class data, levels, abilities |
| `AppearanceService` | `GetAppearanceName()`, `GetAllPortraits()`, `GetAllFactions()`, `GetPackagesForClass()` |
| `SpellService` | `GetSpellName()`, `GetSpellInfo()`, `IsCasterClass()` |
| `ItemIconService` | `GetItemIconPath()`, `ResolveIcon()` |
| `ModelService` | `GetModelPath()`, `FindModelResource()` |
| `TextureService` | `GetTexturePath()`, `LoadTexture()` (PLT → TGA → DDS fallback) |
| `PaletteColorService` | `GetColorByIndex()`, `GetPaletteColors()` |
| `CharacterSheetService` | `ExportAsText()`, `ExportAsMarkdown()` |
| `LevelHistoryService` | Level progression tracking (Readable/Binary/JsonCompressed encoding) |
| `AbilityPointBuyService` | `GetCostForScore()`, `GetIncreaseCost()`, point-buy costs |
| `CharacterCreationService` | `BuildCreature()` from `CharacterCreationInput` |
| `LevelUpApplicationService` | `ApplyLevelUp()` from `LevelUpInput` |

**Pattern**: All game data sourced from 2DA files — no hardcoded race, class, feat, or skill IDs. Dynamic `RowCount` iteration replaces fixed limits.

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

### Cross-Tool Shared Infrastructure (Radoub.UI)

| Component | Purpose |
|-----------|---------|
| `BaseToolSettingsService` | Shared settings handling |
| `FileOperationsHelper` | Recent files, open/save workflows |
| `IDocumentState` | Common document state pattern |
| `RecentFilesMenuHelper` | Cross-tool recent files menu |
| `WindowPositionHelper` | Window state persistence |

---

## New Character Wizard

[Table of Contents](#table-of-contents)

Feature-complete 10-step wizard for creating new UTC/BIC creatures.

### Wizard Steps

| Step | Concern | Description |
|------|---------|-------------|
| 1 | File Type | UTC/BIC selection with save location picker |
| 2 | Race & Sex | Searchable race list with racial info panel (modifiers, favored class, size) |
| 3 | Appearance | Searchable appearance list, phenotype, portrait browser, body parts, PLT colors |
| 4 | Class & Package | Class selection with detail panel, cleric domains, familiar selection |
| 5 | Abilities | Point-buy allocation with racial modifiers (pool from racialtypes.2da) |
| 6 | Feats | Available/selected lists with prereq checking, auto-assign from package |
| 7 | Alignment | 3x3 alignment grid with class restriction validation |
| 8 | Skills | Skill point allocation with class/cross-class costs |
| 9 | Spells | Spontaneous/divine/wizard spell selection with auto-assign |
| 10 | Equipment & Summary | Package equipment loading, name/tag/resref, faction |

### Key Design Decisions

- All game data from 2DA files (no hardcoded values)
- Package-based defaults for skills, feats, spells, equipment
- Custom factions from module's `repute.fac`
- Familiar support via `hen_familiar.2da`
- Equipment from `packeq*.2da` referenced by `packages.2da`
- Split into 9 partial files for maintainability

---

## Level Up Wizard

[Table of Contents](#table-of-contents)

5-step wizard for class level progression with auto-assign support. Split into 6 files (base + 5 step partials).

### Wizard Steps (Partials)

| Step | Partial File | Description |
|------|-------------|-------------|
| 1 | `LevelUpWizardWindow.ClassSelection.cs` | Class selection with prerequisite filtering |
| 2 | `LevelUpWizardWindow.FeatSelection.cs` | General + class bonus feat selection |
| 3 | `LevelUpWizardWindow.SkillAllocation.cs` | Skill point allocation |
| 4 | `LevelUpWizardWindow.SpellSelection.cs` | Spell selection for casters |
| 5 | `LevelUpWizardWindow.SummaryAndApply.cs` | Summary and apply via LevelUpApplicationService |

### Features

- Auto-assign buttons for skills, feats, and spells using package-based defaults
- Divine/auto-grant caster spell display (Ranger, Paladin, Cleric, Druid)
- Spell selection UI for spontaneous casters (Sorcerer/Bard)
- Spell selection UI for prepared casters (Wizard)
- Bonus feat restriction for Fighter/Wizard class bonus slots
- Auto-granted class feats (List=3) applied during level-up
- Repeatable feats handling (GAINMULTIPLE in feat.2da)
- Deep copy for cancel/undo safety (`UtcFile.DeepCopy()`)

### Service Extraction (v0.2.20+)

Wizard logic extracted into UI-independent services for testability:

| Service | Purpose |
|---------|---------|
| **AbilityPointBuyService** | D&D 3.5e point-buy algorithm, cost calculations |
| **CharacterCreationService** | Builds UtcFile/BicFile from NCW input (nested `CharacterCreationInput`) |
| **LevelUpApplicationService** | Applies level-up choices from LUW (nested `LevelUpInput`) |

Both input classes encapsulate all wizard step data, enabling offline testing without UI.

---

## 3D Preview System

[Table of Contents](#table-of-contents)

OpenGL-based creature appearance rendering via `ModelPreviewGLControl`.

### Rendering Pipeline

```
AppearancePanel → ModelService → TextureService → ModelPreviewGLControl
```

### Texture Fallback Chain

PLT → TGA → DDS → Human fallback bitmap

- BioWare proprietary DDS format conversion (20-byte → standard 128-byte header)
- Grayscale TGA support (type 3/11) for ghost creatures
- GPU texture cache cleared on color change

### Model Transform

- 30° FOV perspective projection (replaced orthographic)
- Pre-centered mesh vertices at geometric center
- System.Numerics row-vector → GLSL column-vector matrix convention
- Camera auto-framing via `CreateLookAt` based on model radius
- NaN vertex exclusion from bounds computation
- Skin meshes skip transform; trimeshes use full hierarchy

---

## SpellsPanel Architecture

[Table of Contents](#table-of-contents)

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

[Table of Contents](#table-of-contents)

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

---

## Shared Dependencies

[Table of Contents](#table-of-contents)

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
| `BaseToolSettingsService` | Shared settings base |
| `FileOperationsHelper` | Recent files, open/save workflows |
| `ThemeManager` / `BrushManager` | Theme and brush handling |

---

## UI Layout

[Table of Contents](#table-of-contents)

MainWindow sidebar navigation + content panel layout:

```
┌─────────────────────────────────────────────────────┐
│ Menu Bar                                             │
├─────────┬───────────────────────────────────────────┤
│ Sidebar │ Content Panel                              │
│         │                                            │
│ [Stats] │ ┌──────────────────────────────────────┐   │
│ [Class] │ │ Active Panel Content                 │   │
│ [Skills]│ │ (varies by selection)                 │   │
│ [Feats] │ │                                      │   │
│ [Spells]│ │                                      │   │
│ [Inv]   │ └──────────────────────────────────────┘   │
│ [Adv]   │                                            │
│ [Appear]│                                            │
│ [Script]│                                            │
├─────────┴───────────────────────────────────────────┤
│ Status Bar                                          │
└─────────────────────────────────────────────────────┘
```

Inventory panel uses a 3-column layout: Equipment Slots | Backpack (ItemListView) | Item Palette

---

## File Operations

[Table of Contents](#table-of-contents)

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

[Table of Contents](#table-of-contents)

### Unit Tests (Quartermaster.Tests)

```bash
dotnet test Quartermaster/Quartermaster.Tests
```

| Test Class | Tests | Coverage |
|------------|-------|----------|
| CommandLineServiceTests | - | Help flags, file flags, bare paths, case insensitivity |
| SettingsServiceTests | - | Singleton, property ranges, recent files, persistence |
| CreatureDisplayServiceTests | - | Race/class lookups, BAB calculation, saves, ability bonuses, hit points, multiclass |
| AppearanceAnalysisTests | - | 3D model diagnostics: model types, textures, transforms, problematic creatures |
| LevelHistoryServiceTests | - | Readable/Binary/JsonCompressed encoding round-trips, format detection |
| FeatServiceTests | 53 | Feat lookup, prereqs, auto-assign, category filtering |
| SkillServiceTests | 25 | Skill calculations, class/cross-class costs |
| SpellServiceTests | 26 | Spell lookup, caster type handling, auto-assign |
| CharacterSheetServiceTests | 38 | Text/Markdown export, multi-class formatting |
| AbilityPointBuyServiceTests | - | Point-buy costs, score validation |
| CharacterCreationServiceTests | - | NCW build logic, round-trip validation |
| LevelUpApplicationServiceTests | - | LUW apply logic, round-trip validation |
| RoundTripValidationTests | - | Character creation and level-up round-trips |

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

[Table of Contents](#table-of-contents)

| Feature | Status | Notes |
|---------|--------|-------|
| Class editing | View-only | Future epic |
| Drag-drop equipment ↔ backpack | Not implemented | Future |
| Item editing | View-only | Future epic |
| Levelup multiclass validation | Partial | Basic prereqs only |

---

## Development Checklist

When adding features:

- [ ] Add to appropriate partial class or create new partial
- [ ] Follow existing service singleton pattern
- [ ] All game data from 2DA — no hardcoded IDs
- [ ] Add unit tests for services/logic
- [ ] Update CHANGELOG (Quartermaster level)
- [ ] Use Radoub.UI components for inventory UI
- [ ] Use DynamicResource theme brushes — no hardcoded colors

---

## Commit Conventions

Use `[Quartermaster]` prefix (changes tracked in Quartermaster CHANGELOG):

```bash
[Quartermaster] feat: Add equipment drag-drop (#XXX)
[Quartermaster] fix: Correct BIC corruption on save (#XXX)
```

---

## Related Documentation

[Table of Contents](#table-of-contents)

- [Radoub.Formats](Radoub-Formats) - UTC, BIC, UTI parsers
- [Radoub.UI](Radoub-UI-Developer) - Shared inventory components
- [Radoub-Formats-UTC](Radoub-Formats-UTC) - UTC format details
- [Radoub-Formats-BIC](Radoub-Formats-BIC) - BIC format details
- [IGameDataService API Reference](IGameDataService-API-Reference) - Game data service API

---

*Page freshness: 2026-02-28*
