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
**Current Version**: v0.2.46-alpha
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
│   │   ├── MeshSkipHeuristic.cs           # Texture-based tiny trimesh skip logic (#2057)
│   │   ├── ModelPreviewGLControl.cs      # OpenGL 3D model preview (render loop, mesh/texture)
│   │   ├── ModelViewController.cs       # Camera state, transforms, skinning (pure math)
│   │   └── OpenGLShaderManager.cs       # Shader compile/link/uniforms (GL lifecycle)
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
│   │   │   ├── NewCharacterWizardWindow.axaml(.cs) # Wizard (10 partials)
│   │   │   ├── NewCharacterWizardWindow.Race.cs
│   │   │   ├── NewCharacterWizardWindow.Identity.cs    # Name/portrait/voice/filename
│   │   │   ├── NewCharacterWizardWindow.Appearance.cs
│   │   │   ├── NewCharacterWizardWindow.ClassSelection.cs
│   │   │   ├── NewCharacterWizardWindow.Abilities.cs
│   │   │   ├── NewCharacterWizardWindow.Skills.cs
│   │   │   ├── NewCharacterWizardWindow.Feats.cs
│   │   │   ├── NewCharacterWizardWindow.Spells.cs
│   │   │   ├── NewCharacterWizardWindow.EquipmentAndSummary.cs
│   │   │   ├── NewCharacterWizardWindow.BuildCreature.cs
│   │   │   ├── LevelUpWizardWindow.axaml(.cs)     # Wizard (7 partials)
│   │   │   ├── LevelUpWizardWindow.ClassSelection.cs
│   │   │   ├── LevelUpWizardWindow.AbilityScore.cs    # Ability increase at 4/8/12/etc.
│   │   │   ├── LevelUpWizardWindow.FeatSelection.cs
│   │   │   ├── LevelUpWizardWindow.SkillAllocation.cs
│   │   │   ├── LevelUpWizardWindow.SpellSelection.cs
│   │   │   ├── LevelUpWizardWindow.SummaryAndApply.cs
│   │   │   ├── ClassBrowserWindow.axaml(.cs)
│   │   │   ├── ClassPickerWindow.axaml(.cs)
│   │   │   ├── ColorPickerWindow.axaml(.cs)
│   │   │   ├── FactionPickerWindow.axaml(.cs)
│   │   │   ├── FeatSubtypePickerWindow.axaml(.cs)  # MASTERFEAT subtype picker (#1734)
│   │   │   ├── PackagePickerWindow.axaml(.cs)      # With search/filter
│   │   │   └── SpellPickerWindow.axaml(.cs)        # UserType filtering
│   │   └── Panels/
│   │       ├── BasePanelControl.cs         # Abstract base class
│   │       ├── ComboBoxHelper.cs           # Generic tag selection
│   │       ├── StatsPanel.axaml(.cs)       # Ability scores, combat, saves (4 partials)
│   │       ├── StatsPanel.Abilities.cs
│   │       ├── StatsPanel.Combat.cs
│   │       ├── StatsPanel.Saves.cs
│   │       ├── ClassesPanel.axaml(.cs)     # Class levels, alignment (slider + NumericUpDown)
│   │       ├── SkillsPanel.axaml(.cs)      # Skill ranks with progress bars
│   │       ├── FeatsPanel.axaml(.cs)       # Feat selection (4 partials)
│   │       ├── FeatsPanel.Display.cs
│   │       ├── FeatsPanel.Search.cs
│   │       ├── FeatsPanel.Selection.cs
│   │       ├── SpellsPanel.axaml(.cs)      # Known/memorized spells (4 partials)
│   │       ├── SpellsPanel.DataLoading.cs
│   │       ├── SpellsPanel.EventHandlers.cs
│   │       ├── SpellsPanel.SummaryBuilders.cs
│   │       ├── InventoryPanel.axaml(.cs)   # Equipment/backpack/palette
│   │       ├── SpecialAbilitiesPanel.axaml(.cs) # Spell-like abilities (extracted from FeatsPanel)
│   │       ├── ScriptsPanel.axaml(.cs)     # Event scripts
│   │       ├── AdvancedPanel.axaml(.cs)    # Flags, behavior, variables
│   │       ├── AppearancePanel.axaml(.cs)  # 3D preview + colors (3 partials)
│   │       ├── AppearancePanel.DataLoading.cs
│   │       ├── AppearancePanel.EventHandlers.cs
│   │       ├── CharacterPanel.axaml(.cs)   # Name, file/metadata, portrait, soundset, token insertion (3 partials)
│   │       ├── CharacterPanel.Dialogs.cs
│   │       ├── CharacterPanel.Soundset.cs
│   │       ├── QuickBarPanel.axaml(.cs)    # Quick access bar
│   │       └── PlaceholderPanel.axaml(.cs) # "Coming Soon" placeholder
│   ├── Models/
│   │   └── WizardDisplayItems.cs           # Shared SkillDisplayItem, SpellDisplayItem for NCW/LUW
│   ├── ViewModels/
│   │   ├── BindableBase.cs                 # INotifyPropertyChanged base
│   │   ├── RelayCommand.cs                 # ICommand implementation
│   │   ├── FeatListViewModel.cs
│   │   ├── SpellListViewModel.cs
│   │   ├── SpecialAbilityViewModel.cs
│   │   └── VariableViewModel.cs            # HasError/ErrorMessage validation via BindableBase.SetProperty
│   └── Services/
│       ├── AbilityPointBuyService.cs       # D&D 3.5e point-buy allocation
│       ├── AppearanceFilterHelper.cs       # Static: appearance list filtering logic
│       ├── AppearanceService.cs            # Appearance/portrait/soundset data + source resolution
│       ├── CharacterCreationService.cs     # NCW build logic (UI-independent)
│       ├── CharacterSheetService.cs        # Text/Markdown export
│       ├── ClassService.cs                 # NWN class data + alignment validation
│       ├── CommandLineService.cs           # CLI argument parsing
│       ├── CreatureDisplayService.cs       # Core lookups (partial)
│       ├── CreatureDisplayService.Combat.cs # Combat stats: BAB, saves, APR (partial)
│       ├── DomainService.cs               # Cleric domain spells/feats from domains.2da
│       ├── FeatCacheService.cs             # Feat data caching
│       ├── FeatService.cs                  # Feat lookup, categories (partial)
│       ├── FeatService.Prerequisites.cs    # Feat prereq validation (partial)
│       ├── FeatService.LevelUp.cs          # Level-up feat granting/auto-assign (partial)
│       ├── FeatService.Subtypes.cs         # MASTERFEAT grouping + masterfeats.2da resolution (partial)
│       ├── ItemIconService.cs              # Item icon resolution
│       ├── LevelHistoryService.cs          # Level progression tracking
│       ├── LevelUpApplicationService.cs    # LUW apply logic (UI-independent)
│       ├── ModelService.cs                 # 3D model loading (hardened MDL parser)
│       ├── PaletteColorService.cs          # PLT color palette data
│       ├── QuartermasterScriptBrowserContext.cs
│       ├── ScriptTemplateService.cs        # Aurora Toolset script template INI import/export
│       ├── SettingsService.cs              # User preferences
│       ├── SkillDisplayHelper.cs           # Static: INamedItem/ISortableSkill, FilterByName<T>, SortForDisplay<T>, SortSelectedFeats
│       ├── SkillService.cs                 # Skill calculations
│       ├── SpellService.cs                 # Spell lookup, auto-assign, caster detection
│       ├── TextureService.cs               # PLT/TGA/DDS texture handling
│       └── ValidationLevel.cs             # Enum: None (CE) / Strict (LG) rule enforcement + ComboBox mapper
└── Quartermaster.Tests/
    ├── TestCollections.cs
    ├── AbilityPointBuyServiceTests.cs
    ├── AlignmentRestrictionTests.cs
    ├── AppearanceAnalysisTests.cs
    ├── AppearanceFilterTests.cs
    ├── AppearanceServiceTests.cs
    ├── CharacterCreationServiceTests.cs
    ├── CharacterSheetServiceTests.cs
    ├── ClassAlignmentValidationTests.cs
    ├── ClassDomainAndFamiliarTests.cs
    ├── CombatCalculationTests.cs
    ├── CommandLineServiceTests.cs
    ├── CreatureDisplayServiceTests.cs
    ├── DomainServiceTests.cs
    ├── FeatCacheServiceTests.cs
    ├── FeatServiceAdvancedTests.cs
    ├── FeatServiceTests.cs
    ├── LevelHistoryServiceTests.cs
    ├── LevelUpApplicationServiceTests.cs
    ├── LevelUpSkillDisplayTests.cs
    ├── WizardDisplayItemTests.cs
    ├── MetamagicTests.cs
    ├── ModelServiceBoneTransformTests.cs
    ├── ModelServiceSeamOverlapTests.cs
    ├── NcwHardeningTests.cs
    ├── PaletteColorServiceTests.cs
    ├── PrestigePrerequisiteTests.cs
    ├── RoundTripValidationTests.cs
    ├── ScriptBrowserContextTests.cs
    ├── ScriptTemplateServiceTests.cs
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

### Variable Validation (AdvancedPanel)

Real-time validation on local variables in `AdvancedPanel.axaml.cs`:

| Component | Purpose |
|-----------|---------|
| `VariableViewModel.HasError` | Per-variable error state (set via `BindableBase.SetProperty`) |
| `VariableViewModel.ErrorMessage` | Descriptive error text displayed below the variable row |
| `ValidateVariablesRealTime()` | Runs on every variable name/type change, flags duplicates with red border + error text |
| `HasDuplicateVariableErrors()` | Gate check — blocks save when duplicate variable names exist |

On save, empty-name variables are stripped before writing to file.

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

| Class | Partials | Notes |
|-------|----------|-------|
| **MainWindow** | 9 | Core + FileOps, CreatureBrowser, Inventory, ItemPalette, etc. |
| **NewCharacterWizardWindow** | 10 | Added Identity.cs, Spells.cs |
| **LevelUpWizardWindow** | 7 | Added AbilityScore.cs |
| **FeatService** | 4 | Split: core + Prerequisites + LevelUp + Subtypes |
| **FeatsPanel** | 4 | SpecialAbilities extracted to own panel |
| **SpellsPanel** | 4 | DataLoading, EventHandlers, SummaryBuilders |
| **StatsPanel** | 4 | Abilities, Combat, Saves |
| **AppearancePanel** | 3 | DataLoading, EventHandlers |
| **CharacterPanel** | 3 | Dialogs, Soundset |
| **CreatureDisplayService** | 2 | Core + Combat |
| **SettingsWindow** | 2 | Core + Paths |

Naming convention: `ClassName.Concern.cs` (e.g., `MainWindow.FileOps.cs`)

### CreatureDisplayService

Central service for 2DA/TLK lookups. Delegates to focused services for specific domains.

```mermaid
flowchart TB
    CDS[CreatureDisplayService] --> SS[SkillService]
    CDS --> FS[FeatService<br/>3 partials]
    CDS --> AS[AppearanceService]
    CDS --> SPS[SpellService]
    CDS --> CS[ClassService]
    CDS --> DS[DomainService]
    SS --> GDS[IGameDataService]
    FS --> GDS
    FS --> SS
    AS --> GDS
    SPS --> GDS
    CS --> GDS
    DS --> GDS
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
| `FeatService` (4 partials) | Core: `GetFeatName()`, `GetFeatCategory()`. Prerequisites: `CheckFeatPrerequisites()` with optional `FeatPrereqOverrides` for projected state (class levels, abilities, skills, total level), OR-required feats, BAB/spell/skill checks. LevelUp: `GetClassFeatsGrantedAtLevel()`, `GetLevelUpFeatCount()`, auto-assign. Subtypes: `GetMasterFeatId()`, `GetSubtypeFeatIds()`, `GroupFeatsByMaster()`, `GetMasterFeatName()` (resolves via `masterfeats.2da` STRREF → TLK) |
| `ClassService` | Class data, levels, abilities, alignment restriction validation (per-axis LC/GE logic) |
| `DomainService` | `GetDomainSpells()`, `GetDomainGrantedFeat()`, `GetDomainDescription()` from domains.2da |
| `AppearanceService` | `GetAppearanceName()`, `GetAllPortraits()`, `GetAllFactions()`, `GetPackagesForClass()`, `ResolveAppearanceSources()` (BIF/HAK/Override, prefix matching for part-based skeletons) |
| `SpellService` | `GetSpellName()`, `GetSpellInfo()`, `IsCasterClass()`, `IsArcaneCaster()`, `IsDivineCaster()` |
| `ItemIconService` | `GetItemIconPath()`, `ResolveIcon()` |
| `ModelService` | `GetModelPath()`, `FindModelResource()` (hardened: depth/recursion limits, cycle detection) |
| `TextureService` | `GetTexturePath()`, `LoadTexture()` (PLT → TGA → DDS fallback, BioWare DDS conversion) |
| `PaletteColorService` | `GetColorByIndex()`, `GetPaletteColors()` (cached) |
| `ScriptTemplateService` | `LoadTemplate()`, `SaveTemplate()` — Aurora Toolset INI format import/export |
| `CharacterSheetService` | `ExportAsText()`, `ExportAsMarkdown()` |
| `LevelHistoryService` | Level progression tracking (Readable/Binary/JsonCompressed encoding) |
| `AbilityPointBuyService` | `GetCostForScore()`, `GetIncreaseCost()`, point-buy costs |
| `CharacterCreationService` | `BuildCreature()` from `CharacterCreationInput` |
| `LevelUpApplicationService` | `ApplyLevelUp()` from `LevelUpInput` (CON retroactivity, ability increases at 4/8/12/.../40) |

**Pattern**: All game data sourced from 2DA files — no hardcoded race, class, feat, or skill IDs. Dynamic `RowCount` iteration replaces fixed limits.

**Static Helpers** (extracted for testability):

| Helper | Purpose |
|--------|---------|
| `AppearanceFilterHelper` | Pure filtering logic: text search, BIF/HAK/Override source, exclude patterns |
| `SkillDisplayHelper` | `INamedItem` + `ISortableSkill` interfaces; generic `FilterByName<T>`, `SortForDisplay<T>` (class → cross-class → unavailable), `SortSelectedFeats` (chosen above granted) |
| `ValidationLevel` | Enum controlling rule enforcement: None (Chaotic Evil) and Strict (Lawful Good). Warning/TN tier removed in #1882 — merged into None since both allowed everything. `ValidationLevelComboBoxMap` handles UI index ↔ enum mapping (Strict = 2 preserves settings compat) |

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
| `BaseToolSettingsService` | Shared settings handling (theme/font now from `RadoubSettings`, #2006) |
| `FileOperationsHelper` | Recent files, open/save workflows |
| `IDocumentState` | Common document state pattern (includes `IsReadOnly`) |
| `FileSessionLockService` | Cross-instance file locking |
| `RecentFilesMenuHelper` | Cross-tool recent files menu |
| `WindowPositionHelper` | Window state persistence |
| `FileBrowserPanelBase` Copy-to-Module | `CreatureBrowserPanel` inherits Copy-to-Module from the shared base (#2065) — right-click BIF/HAK creature opens dialog for TemplateResRef/Tag/FirstName edit; override `ApplyUtcCopyCustomizations` mutates UTC bytes. LastName preserved. |

---

## New Character Wizard

[Table of Contents](#table-of-contents)

Feature-complete 10-step wizard for creating new UTC/BIC creatures.

### Wizard Steps

| Step | Concern | Partial | Description |
|------|---------|---------|-------------|
| 1 | File Type | (base) | UTC/BIC selection with save location picker |
| 2 | Race & Sex | Race.cs | Searchable race list with racial info panel (modifiers, favored class, size) |
| 3 | Identity | Identity.cs | Name, portrait, voice set, age, description, filename (16-char Aurora limit) |
| 4 | Appearance | Appearance.cs | Searchable appearance list with BIF/HAK/Override source filter, phenotype, body parts, PLT colors |
| 5 | Class & Package | ClassSelection.cs | Class selection with detail panel, cleric domains, familiar selection |
| 6 | Abilities | Abilities.cs | Point-buy allocation with racial modifiers (pool from racialtypes.2da) |
| 7 | Feats | Feats.cs | Available/selected lists with prereq checking, auto-assign from package |
| 8 | Alignment | (base) | 3x3 alignment grid with class restriction validation (per-axis LC/GE logic) |
| 9 | Skills | Skills.cs | Skill point allocation with class/cross-class costs |
| 10 | Spells | Spells.cs | Spontaneous/divine/wizard spell selection with auto-assign |
| 11 | Equipment & Summary | EquipmentAndSummary.cs | Package equipment loading, name/tag/resref, faction |

### Key Design Decisions

- All game data from 2DA files (no hardcoded values)
- Package-based defaults for skills, feats, spells, equipment
- Custom factions from module's `repute.fac`
- Familiar support via `hen_familiar.2da`
- Equipment from `packeq*.2da` referenced by `packages.2da`
- Split into 10 partial files for maintainability
- ValidationLevel enum controls rule enforcement (None/Strict; Warning/TN removed in #1882)
- Feat prereq checking delegated to `FeatService.CheckFeatPrerequisites()` with `FeatPrereqOverrides` for projected wizard state (abilities + racial mods, skill allocations, level 1)
- Step 7 groups candidate feats via `FeatService.GroupFeatsByMaster()` so MASTERFEAT variants collapse to single "X (choose type)" rows that open `FeatSubtypePickerWindow` on add (#1734)

---

## Level Up Wizard

[Table of Contents](#table-of-contents)

6-step wizard for class level progression with auto-assign support. Split into 7 files (base + 6 step partials).

### Wizard Steps (Partials)

| Step | Partial File | Description |
|------|-------------|-------------|
| 1 | `LevelUpWizardWindow.ClassSelection.cs` | Class selection with prerequisite filtering |
| 2 | `LevelUpWizardWindow.AbilityScore.cs` | Ability increase at levels 4/8/12/16/20/24/28/32/36/40 (CON shows retroactive HP) |
| 3 | `LevelUpWizardWindow.FeatSelection.cs` | General + class bonus feat selection |
| 4 | `LevelUpWizardWindow.SkillAllocation.cs` | Skill point allocation with SkillDisplayHelper |
| 5 | `LevelUpWizardWindow.SpellSelection.cs` | Spell selection for casters (arcane/divine detection) |
| 6 | `LevelUpWizardWindow.SummaryAndApply.cs` | Summary and apply via LevelUpApplicationService |

### Features

- Auto-assign buttons for skills, feats, and spells using package-based defaults
- Ability score increases at milestone levels with CON retroactive HP recalculation
- Divine/auto-grant caster spell display (Ranger, Paladin, Cleric, Druid)
- Spell selection UI for spontaneous casters (Sorcerer/Bard)
- Spell selection UI for prepared casters (Wizard)
- Arcane/divine caster detection via 2DA columns (ArcSpellLvlMod, MemorizesSpells)
- Bonus feat restriction for Fighter/Wizard class bonus slots
- Auto-granted class feats (List=3) applied during level-up
- Repeatable feats handling (GAINMULTIPLE in feat.2da)
- ValidationLevel enforcement (None/Strict; Warning/TN removed in #1882)
- Deep copy for cancel/undo safety (`UtcFile.DeepCopy()`)
- Consolidated mode projects class levels, total level, and BAB via `FeatPrereqOverrides` so feat prereqs evaluate post-level-up state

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

OpenGL-based creature appearance rendering split across three classes:

- **ModelPreviewGLControl** — Avalonia `OpenGlControlBase` subclass: render loop, mesh buffer assembly, texture upload
- **ModelViewController** — Pure math: camera state (rotation/zoom), world transforms, skinning transforms. No GL dependency, fully testable.
- **OpenGLShaderManager** — GL lifecycle: shader compilation, linking, uniform setters. Owns shader program handle.

### Rendering Pipeline

```
AppearancePanel → ModelService → TextureService → ModelPreviewGLControl
                                                    ├── ModelViewController (transforms)
                                                    └── OpenGLShaderManager (shaders/uniforms)
```

### Texture Fallback Chain

PLT → TGA → DDS → Human fallback bitmap

- BioWare proprietary DDS format conversion (20-byte → standard 128-byte header)
- Grayscale TGA support (type 3/11) for ghost creatures
- GPU texture cache cleared on color change
- `LoadTexturePreferBIF()` for creature models — Override → BIF (skip HAK), falls back to full resolution for CEP-only textures

### Texture Orientation and Channel Handling

UV coordinates are passed raw to the shader (no V-flip), matching nwnexplorer behavior.

| Format | Orientation Fix | Channel Fix |
|--------|----------------|-------------|
| TGA | Flip vertically (top-down → OpenGL bottom-up) | None (TgaReader outputs RGBA) |
| PLT | Flip vertically (top-down → OpenGL bottom-up) | None (PltReader outputs RGBA) |
| DDS (BioWare) | None (Pfim output is OpenGL-native) | R↔B swap (BioWare stores BGR 5:6:5 endpoints) |
| DDS (standard) | None (Pfim output is OpenGL-native) | None (Pfim outputs RGBA) |

### Lighting

Two-sided Lambertian lighting using `abs(dot(normal, lightDir))`. Ensures thin single-layer surfaces (bat wings, dragon membranes) are lit from both sides.

### Mesh Filtering

- Meshes with `Render=false` are skipped (146/486 standalone models have hidden meshes)
- Meshes with 0 vertices or 0 faces are skipped
- NaN vertices excluded from rendering and bounds computation
- **Skin mesh heuristic** (#1676, #2057): In models with skin meshes, tiny trimeshes (<30 verts) are skipped only if their bitmap matches a skin mesh bitmap (bone visualization overlays). Trimeshes with unique bitmaps are kept — they're real geometry (tails, manes, fangs). Logic extracted to `MeshSkipHeuristic.ShouldSkipTrimesh()` static helper for testability. Edge case: if real geometry shares a skin's bitmap, it will still be filtered (#2029).

### Preview State Overlay

`ModelPreviewGLControl` exposes a `PreviewState` enum and `PreviewStateChanged` event. `AppearancePanel` subscribes and shows/hides a warning overlay in the upper-right corner of the 3D preview area.

| State | Condition | Overlay |
|-------|-----------|---------|
| None | No model loaded (null) | Hidden |
| Complete | Meshes rendered, no emitter nodes | Hidden |
| Incomplete | Meshes rendered + emitter nodes present | *"Preview incomplete"* |
| NotAvailable | 0 renderable meshes (emitter-only model) | *"Preview not available"* |

### Model Mesh Info (#1873)

`ModelPreviewGLControl` exposes a `ModelMeshInfo` record (`TotalMeshes`, `SkinMeshCount`, `HiddenMeshCount`, `SkippedTrimeshCount`) and `MeshInfoChanged` event. Mesh counts are collected during the existing `UpdateMeshBuffers()` iteration — no separate analysis pass. `SkippedTrimeshCount` tracks only texture-filtered trimeshes (separate from Render=false and empty mesh skips).

`AppearancePanel` subscribes and shows a status line below the 3D preview when meshes are hidden or filtered. Shows both filtered trimesh count and hidden mesh count when applicable. Uses `BrushManager.GetInfoBrush()` and `FontSizeSmall` dynamic resource.

### Appearance List

Display format: `[ID] Name (resref)` — e.g., `[2] Bat (c_a_bat)`. Resref sourced from `AppearanceInfo.Race` field. Right-click context menu with Copy Appearance Info / Name / ResRef / ID. Search via `AppearanceFilterHelper.MatchesTextSearch` matches Name, Label, and Race fields.

State is determined at the end of `UpdateMeshBuffersCore()` on the render thread and marshaled to the UI thread via `Dispatcher.UIThread.Post()`. Emitter detection uses `MdlModel.HasEmitterNodes()`.

### Model Transform

- 30° FOV perspective projection (replaced orthographic)
- All meshes (skin + trimesh) use full hierarchy world transform
- Pre-centered mesh vertices at geometric center
- System.Numerics row-vector → GLSL column-vector matrix convention
- Camera auto-framing via `CreateLookAt` based on model radius

### Part-Based Body Parts

Part-based creatures (humans, elves, dwarves) are composed from individual body part models. `LoadPartBasedCreatureModel()` loads 20 parts:

Head, Neck, Chest (torso), Robe, Pelvis, Belt, Shoulders (L/R), Biceps (L/R), Forearms (L/R), Hands (L/R), Thighs (L/R), Shins (L/R), Feet (L/R).

Each part model name follows pattern: `{prefix}_{partType}{number:D3}` (e.g., `pmh0_chest036`).

**Armor overrides**: Equipped chest armor's `ArmorPart_*` fields override creature body part numbers. Robe is armor-only (no creature body part) — loaded from `ArmorPart_Robe` when >0. Robe attaches to `torso_g` bone.

**Known limitation**: Robe models are designed to replace torso/pelvis/upper legs as a single mesh, but current implementation loads robe additively alongside other parts. See #1989.

### Model Source Logging

`ModelService` logs which BIF/HAK file each model was loaded from via `FindResourceWithSource`. Helps identify when CEP overrides affect base game creatures.

### Module Directory Resource Resolution

`GameResourceResolver` searches Module Directory → Override → HAK → BIF. The module directory is set via `ConfigureModuleHaks()`, which all module-aware tools call. This allows `ModelService.LoadEquippedArmor()` to find module-local custom armor UTIs without per-tool workarounds.

`FindBaseResource()` intentionally skips module directory — returns Override or BIF only. Previously used by `LoadModelPreferBIF()` to protect base game skeletons from HAK overrides. As of #1676, all model loading uses standard resolution (`LoadModel()` via `FindResourceWithSource`) — the MDL parser handles both binary and ASCII CEP HAK models correctly.

### Module Switch Detection

`MainWindow.FileOps.LoadFile()` tracks `_lastLoadedModuleDir`. When a file is loaded from a different module directory, it calls `ConfigureModuleHaks()` to update HAK resolution and clears model/texture caches via `AppearancePanel.ClearResourceCaches()`. After module switch detection, `UpdateModuleIndicator()` refreshes the status bar module display. Prevents stale CEP HAK resources from persisting across module switches.

`GameDataService.ConfigureModuleHaks()` always calls `UpdateHakPaths()` and clears caches, even when no module paths are provided. This ensures a clean state when switching away from a module with HAKs to one without. The early-return path (invalid directory) explicitly clears the module directory to prevent stale references.

### Appearance List Diagnostics

Each appearance list entry shows `[ID] Name` format with a tooltip containing model name (RACE column), model type (Static/Part-Based), and 2DA LABEL. Selection events log display text alongside appearance ID.

`AppearanceService.GetAllAppearances()` logs wraith/spectre 2DA rows at INFO level for model name mapping diagnostics. This was added after discovering CEP `appearance.2da` maps some entries to incorrect models (e.g., "Hooded One" labels pointing to skeleton-only models).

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

### UI Sizing

Memorize column width: 80px. Memorize buttons: 24x24px.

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
| `BaseToolSettingsService` | Shared settings base (theme/font properties removed in #2006 — now in `RadoubSettings`) |
| `FileOperationsHelper` | Recent files, open/save workflows |
| `ThemeManager` / `BrushManager` | Theme and brush handling; MainWindow subscribes to `ThemeManager.ThemeApplied` to refresh module indicator on theme change. Calls `ApplySharedTheme()` on window activation to pick up Trebuchet theme changes (#2006) |
| `TokenContextMenu` / `TokenInsertionHelper` | NWN color/name token insertion via right-click context menu and Ctrl+T. Wired to CharacterPanel text fields (FirstName, LastName, Biography) and AdvancedPanel Comment field via `SpellCheckTextBox.ContextMenuExtras` (#1817, #1697) |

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

### Panel Layout Standards

All content panels follow the SkillsPanel reference layout. Two panel families exist:

**List panels** (SkillsPanel, FeatsPanel, SpellsPanel): sidebar summary + header + scrollable item list

**Form panels** (StatsPanel, ClassesPanel, CharacterPanel, AdvancedPanel, ScriptsPanel): scrollable bordered sections with label/value grids

| Element | Value | Notes |
|---------|-------|-------|
| Outer Border padding | `20` | All panels |
| Scrollable content right margin | `Margin="0,0,15,0"` | Accommodates vertical scrollbar |
| List row padding | `Padding="10,6,25,6"` | 6px vertical, 25px right for scrollbar |
| List header padding | `Padding="10,8,25,8"` | Matches row scrollbar space |
| Row separator | `BorderThickness="0,0,0,1"` | `SystemControlForegroundBaseLowBrush` |
| Section border (forms) | `Padding="15"`, `CornerRadius="4"`, `BorderThickness="1"` | Between-section `Spacing="20"` |
| No MaxHeight on sidebars | Grid layout constrains naturally | — |
| Fonts/colors | All `DynamicResource` | No hardcoded values |

**ListBox panels** (Feats, Spells) require `ItemContainerTheme` to zero out default ListBoxItem padding:

```xml
<ListBox.ItemContainerTheme>
    <ControlTheme TargetType="ListBoxItem" BasedOn="{StaticResource {x:Type ListBoxItem}}">
        <Setter Property="Padding" Value="0"/>
        <Setter Property="Margin" Value="0"/>
        <Setter Property="MinHeight" Value="0"/>
    </ControlTheme>
</ListBox.ItemContainerTheme>
```

**SharedSizeGroup pattern** (StatsPanel): When multiple independent Grid elements need aligned columns, use `Grid.IsSharedSizeScope="True"` on the parent StackPanel and `SharedSizeGroup` on each `ColumnDefinition`. Use `Auto` width with `MinWidth` floors for font-size scaling.

### Default Sort Orders

| Panel | Default Sort |
|-------|-------------|
| SkillsPanel | Class Skills First (index 2) |
| FeatsPanel | Chosen first, then alphabetical |
| SpellsPanel | Known first, then alphabetical |

---

## File Operations

[Table of Contents](#table-of-contents)

### File Locking

`FileSessionLockService` prevents concurrent edits to the same file across Quartermaster instances.

| Location | Method | Purpose |
|----------|--------|---------|
| `MainWindow.FileOps.cs` | `FileSessionLockService.AcquireLock()` | Called during `LoadFile()` — acquires lock or enters read-only mode |
| `MainWindow.Lifecycle.cs` | `ReleaseAllLocks()` | Called in `OnWindowClosing` — releases all held locks |

When a lock cannot be acquired, `DocumentState.IsReadOnly` is set to `true`. Save is blocked in read-only mode. Lock contention is logged at WARN level.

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

| Test Class | Coverage |
|------------|----------|
| CommandLineServiceTests | Help flags, file flags, bare paths, case insensitivity |
| SettingsServiceTests | Singleton, property ranges, recent files, persistence |
| CreatureDisplayServiceTests | Race/class lookups, BAB, saves, ability bonuses, HP, multiclass |
| CombatCalculationTests | BAB progression, saves, APR, equipment bonuses (~110 tests) |
| AppearanceAnalysisTests | 3D model diagnostics: model types, textures, transforms |
| AppearanceServiceTests | All 21 AppearanceService methods (~85 tests) |
| AppearanceFilterTests | Text/source/exclude pattern filtering |
| AlignmentRestrictionTests | Alignment validation logic |
| ClassAlignmentValidationTests | Per-axis LC/GE class restrictions (~24 tests) |
| ClassDomainAndFamiliarTests | Domain and familiar selection (~22 tests) |
| DomainServiceTests | Domain spell and feat lookups |
| LevelHistoryServiceTests | Readable/Binary/JsonCompressed encoding round-trips |
| FeatServiceTests | Feat lookup, prereqs, auto-assign, category filtering (~53 tests) |
| FeatServiceAdvancedTests | OR-required feats, epic feats, spell level reqs (~66 tests) |
| FeatServicePrereqOverrideTests | Projected state overrides: class levels, total level, skills, abilities, spell access (~12 tests) |
| FeatCacheServiceTests | In-memory caching, lazy init, clear (~20 tests) |
| PrestigePrerequisiteTests | BAB, feat, skill, FEATOR, ARCSPELL prereqs (~28 tests) |
| SkillServiceTests | Skill calculations, class/cross-class costs (~25 tests) |
| LevelUpSkillDisplayTests | SkillDisplayHelper: FilterByName, indicators, colors (~18 tests) |
| WizardDisplayItemTests | Shared display item computed properties (~15 tests) |
| SpellServiceTests | Spell lookup, caster type handling, auto-assign (~26 tests) |
| MetamagicTests | Metamagic feats, variant spells, flag storage (~34 tests) |
| CharacterSheetServiceTests | Text/Markdown export, multi-class formatting (~38 tests) |
| AbilityPointBuyServiceTests | Point-buy costs, score validation |
| CharacterCreationServiceTests | NCW build logic, round-trip validation |
| LevelUpApplicationServiceTests | LUW apply logic, CON retroactivity, round-trip validation |
| NcwHardeningTests | Invalid feats, voice set req, point-buy variance |
| PaletteColorServiceTests | Color utilities (~24 tests) |
| ModelServiceBoneTransformTests | SRT transforms, seam overlap detection |
| ModelServiceSeamOverlapTests | Vertex overlap at joints |
| ScriptBrowserContextTests | Path resolution, module dirs |
| ScriptTemplateServiceTests | INI parsing, save, round-trip (~13 tests) |
| RoundTripValidationTests | Character creation and level-up round-trips |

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

*Page freshness: 2026-04-18*
