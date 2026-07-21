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
│   ├── Views/                            # (renderer + texture pipeline moved to Radoub.UI in #2156)
│   │   ├── MainWindow.axaml(.cs)         # Main window (9 partial files)
│   │   ├── MainWindow.CreatureBrowser.cs
│   │   ├── MainWindow.FileOps.cs
│   │   ├── MainWindow.FileValidation.cs
│   │   ├── MainWindow.Inventory.cs
│   │   ├── MainWindow.ItemPalette.cs
│   │   ├── MainWindow.ItemResolution.cs
│   │   ├── MainWindow.Lifecycle.cs
│   │   ├── MainWindow.MenuDialogs.cs
│   │   ├── SoundsetBrowserWindow.axaml(.cs)   # PortraitBrowserWindow moved to Radoub.UI (#2291)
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
│       ├── ModelService.cs                 # Creature appearance + armor lookup; delegates part composition to Radoub.UI.MdlPartComposer (#2159)
│       ├── PaletteColorService.cs          # PLT color palette data
│       ├── QuartermasterPortraitBrowserContext.cs  # IPortraitBrowserContext impl for shared Radoub.UI window (#2291)
│       ├── QuartermasterScriptBrowserContext.cs
│       ├── ScriptTemplateService.cs        # Aurora Toolset script template INI import/export
│       ├── SettingsService.cs              # User preferences
│       ├── SkillDisplayHelper.cs           # Static: INamedItem/ISortableSkill, FilterByName<T>, SortForDisplay<T>, SortSelectedFeats
│       ├── SkillService.cs                 # Skill calculations
│       ├── SpellService.cs                 # Spell lookup, auto-assign, caster detection
│       └── ValidationLevel.cs             # Enum: None (CE) / Strict (LG) rule enforcement + ComboBox mapper
│
│       (TextureService.cs moved to Radoub.UI/Services/ in #2156)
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

### Panel Memory Lifecycle (#2034 round 1+2)

Panels that wire event handlers — especially inline lambdas that capture `this` and `CurrentCreature` — leak the entire panel + creature graph because the delegate references are unreachable for `-=` removal. Two panels currently use the cleanup pattern:

| Panel | Cleanup target | Trigger |
|-------|----------------|---------|
| `AppearancePanel` | ~40 method-group event handlers (#2129) | `Unloaded` → `UnwireEvents()` |
| `AdvancedPanel` | 11 named-method handlers + 7 flag-checkbox lambdas (#2142) | `Unloaded` → `_subs.DetachAll()` + `ClearVariables()` |

**Lambda capture problem (`AdvancedPanel.WireUpFlagCheckboxes`)**: each `IsCheckedChanged += (s, e) => ...` creates an anonymous closure capturing `this`. The delegate cannot be retrieved for `-=`. Solution: extract the handler as a named local function, store the `(attach, detach)` pair via the `EventSubscriptions` helper from `Radoub.UI.Services`, and call `_subs.DetachAll()` on `Unloaded`.

**Verification**: `Unloaded` only fires on tree detach (app shutdown) — sidebar visibility toggling does **not** trigger it (probe-confirmed in 2026-04-26 session). The cleanup pattern is one-shot per panel instance.

```mermaid
sequenceDiagram
    participant CTOR as InitializeComponent
    participant SUBS as EventSubscriptions
    participant CTRL as Control (CheckBox/ComboBox/Button)
    participant UL as Unloaded handler
    CTOR->>SUBS: Track(attach, detach)
    SUBS->>CTRL: attach() — runs immediately
    Note over SUBS: stores detach action
    Note over CTOR,UL: panel runs normally...
    UL->>SUBS: DetachAll()
    SUBS->>CTRL: detach() for each tracked subscription
```

### Panel Data Loading on Startup (#2058)

`MainWindow.InitializePanels()` calls `SetDisplayService(displayService)` on every panel. Three panels previously did synchronous 2DA scans inside that method, blocking the UI thread for ~13s combined on cold start (spike: `NonPublic/Quartermaster/Research/spike-startup-hang.md`). The pattern is now: kick off the 2DA work on a background thread, marshal back to the UI thread to populate combos, and re-apply any pending creature selection once the lists arrive.

| Panel | Background work | UI-thread reclaimed |
|-------|-----------------|---------------------|
| `CharacterPanel` | `GetAllRaces` + `GetAllPortraits` + `GetAllSoundSets` | ~11.3s |
| `AppearancePanel` | `GetAllAppearances` + `GetAllPhenotypes` + `GetAllTails` + `GetAllWings` | ~940ms |
| `AdvancedPanel` | `GetCreaturePaletteCategories` (reads creaturepal.itp) | ~720ms |

```mermaid
sequenceDiagram
    participant MW as MainWindow.InitializePanels
    participant P as Panel.SetDisplayService
    participant BG as Task.Run thread
    participant DS as CreatureDisplayService
    participant UI as Dispatcher.UIThread
    MW->>P: SetDisplayService(displayService)
    P->>BG: Task.Run(() => GetAll*())
    BG->>DS: scan 2DAs (off UI thread)
    DS-->>BG: lists
    BG->>UI: InvokeAsync(populate combos)
    Note over UI: combos appear; if a creature already loaded,<br/>re-apply Select* helpers
```

**Race-condition handling.** `LoadCreature` may fire before the background fetch completes. The `Select*` helpers for the 2DA-backed combos (`SelectRace`, `SelectPortrait`, `SelectSoundSet`, `SelectAppearance`) have a "not found in list, add it" fallback that adds a single-item entry; when the full lists arrive the combos are cleared, repopulated, and the helpers re-run against `_currentCreature`. The **palette category** combo is the exception (#2421): `AdvancedPanel` and `NewCharacterWizardWindow` now drive it through the shared `Radoub.UI.Utils.PaletteCategoryComboBinder` (`Populate` / `SelectById` / `GetSelectedId`), which selects index 0 if the PaletteID is absent rather than injecting a synthetic row — palette categories are a closed set. The background re-select after populate calls `SelectById(CurrentCreature.PaletteID)`. The creature-specific empty-data fallback is `Custom` (id 1), passed to `Populate` (the binder's item-oriented `DefaultFallback` would be wrong for creatures).

**What stays on the UI thread.** Hardcoded numeric loops are trivial and remain synchronous: `AppearancePanel.LoadBodyPartDataExceptTailWings` (0..20 body-part combos), `AdvancedPanel.LoadBehaviorData` (perception / walk-rate / decay / body-bag combos with hardcoded entries).

### Appearance list DataGrid (#2587, #2027, #2028)

The appearance list is a sortable `DataGrid` (Row# / Name / Model / Maker), bound to an
`ObservableCollection<AppearanceRow>` (`AppearancePanel.DataLoading.cs`), replacing the former
single-line `ListBox`. `AppearanceRow` is a view model distinct from `AppearanceInfo`; it carries
a computed `Tooltip` (Type Part-Based/Static + raw 2DA Label) preserving what the old per-item
ListBox tooltip surfaced.

**Gotcha — select by item, not index.** The grid sets `CanUserSortColumns="True"`, so the view
order diverges from the backing-collection order after a header sort. All selection paths
(`RefreshFilteredAppearanceList` restore, `TrySelectAppearanceRow`, the synthetic-fallback row)
must assign `SelectedItem = row`, never `SelectedIndex = i` — an index would select the wrong
visual row and, because `OnAppearanceSelectionChanged` writes `_currentCreature.AppearanceType`,
silently change the creature's appearance.

The investigation behind #2587 confirmed the resolver/filter never dropped CEP rows (all labeled
`appearance.2da` rows surface at default settings); the work was purely discoverability.

### AppearanceService GetAll-list caching (#2058)

`AppearanceService` caches `GetAllPortraits` and `GetAllSoundSets` results behind a lock. Cache hit returns the same `List<>` reference; first call populates from `portraits.2da` / `soundset.2da`. `InvalidateCaches()` clears both snapshots and is the hook for HAK reconfigure / language switch (callers wired separately as that surface stabilises).

| Method | Cached? | Invalidation |
|--------|---------|--------------|
| `GetAllPortraits()` | Yes | `InvalidateCaches()` |
| `GetAllSoundSets()` | Yes | `InvalidateCaches()` |
| `GetAllAppearances()` | No (yet) | n/a — open follow-up |
| `GetAllRaces()` (on `CreatureDisplayService`) | No (yet) | n/a — open follow-up |

The first two were the dominant offenders in the spike (portraits.2da has ~2000 rows after CEP/HAK additions; soundset.2da does TLK lookup per row). Caching `GetAllAppearances` and `GetAllRaces` is a safe future extension if panel-switch latency surfaces again.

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
| `ModelService` | `LoadCreatureModel()`, `LoadModel()`, `GetArmorColors()`, `LoadEquippedArmor()`, `BuildModelPrefix()`. Creature-specific only — part-mesh composition delegated to `Radoub.UI.Services.MdlPartComposer` (#2159, PR3a). `LoadPartBasedCreatureModel` is a thin adapter that resolves armor overrides + human fallback (`pmh0`/`pfh0`) at name-construction time, then calls `_composer.Compose(basePrefix, parts, supermodels)`. **Wings/tail (#1485):** resolves the wing/tail MDL from `AppearanceService.GetWingModel/GetTailModel` (the `MODEL` column) + `GetWingTailScale` (`appearance.2da` WING_TAIL_SCALE, default 1.0) and passes them as supermodel attachments (P-models only). `IsRealAttachment(resRef, "tail"/"wings")` + static `HasConnectorNode` filter the dropdown lists to real attachments — mounts/horses reused in `tailmodel.2da` lack the top-level `tail` node. Model caches are `ConcurrentDictionary` because the list filter runs on the background population thread; `SetModelService` must be called before `SetDisplayService` so the filter is wired before population kicks off. |
| `TextureService` | **Moved to `Radoub.UI.Services` in #2156.** `GetTexturePath()`, `LoadTexture()` (PLT → TGA → DDS fallback, BioWare DDS conversion). Palette and rendered-texture caches are `LruCache<K,V>` (capacities 128 / 64) to bound session memory (#2034). QM still constructs its own per-MainWindow instance. |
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
| `AppearanceFilterHelper` | Pure filtering logic: text search (incl. exact 2DA row-number match for all-digit queries, #2027), BIF/HAK/Override source, exclude patterns. `ParseMaker(label, modelRef)` extracts the CEP author from the label's trailing parentheses, skipping the model-resref group and the synthetic `(Dynamic)` prefix (#2028). |
| `SkillDisplayHelper` | `INamedItem` + `ISortableSkill` interfaces; generic `FilterByName<T>`, `SortForDisplay<T>` (class → cross-class → unavailable), `SortSelectedFeats` (chosen above granted) |
| `ValidationLevel` | Enum controlling rule enforcement: None (Chaotic Evil) and Strict (Lawful Good). Warning/TN tier removed in #1882 — merged into None since both allowed everything. `ValidationLevelComboBoxMap` handles UI index ↔ enum mapping (Strict = 2 preserves settings compat) |

### Hygiene & Game-Data Sourcing (#2252, #2251)

Two sweeps from the 2026-05-25 codebase review hardened concurrency and removed hardcoded fallback tables that were masking missing 2DA/TLK data.

#### Concurrency + lifecycle

| Concern | Fix |
|---------|-----|
| `FeatCacheService` race | `Dictionary<,>` → `ConcurrentDictionary<,>`. UI thread `TryGetFeat` ran concurrently with background `BuildCacheAsync` — non-concurrent Dictionary is undefined behavior under concurrent reader+writer. `_allFeatIds` whole-list-replace (volatile reference). |
| Startup cache race | `InitializeCachesAsync` is now `await`ed before `HandleStartupFileAsync`. Cold launches with high-level characters previously hit the slow direct-2DA path per feat and froze the UI. Item palette load stays fire-and-forget — it does not gate startup-file panel population. |
| `OnWindowClosing` re-entrancy | `_isClosingConfirmed` flag short-circuits the trailing `Close()` re-fire after `HandleClosingAsync` set `e.Cancel=true`. Dispose chain runs exactly once. |
| `_creaturePaletteCache` leak | Disposed in `OnWindowClosing` (was IDisposable, only `_sharedCacheService` was disposed). |
| Language switch race | `_languageSwitchInFlight` Interlocked guard. Second click during an in-flight switch is ignored (DEBUG log). Feat cache rebuild sequenced before palette reload. |

#### Path safety

`Quartermaster.Services.PathSafety.IsPathWithinDirectory(candidate, directory)` is the canonical containment check used by the rename flow. Resolves both paths and suffixes `Path.DirectorySeparatorChar` before prefix comparison so a sibling directory sharing the same name prefix (`C:\mod` vs `C:\modfiles`) cannot pass. Replaces a raw `StartsWith` that accepted `C:\modfiles\evil.utc` against a `C:\mod` guard.

#### Bare-catch hygiene

Four bare `catch {}` blocks narrowed to `IOException`/`InvalidDataException` (corrupt/locked resources) or `Exception` + DEBUG log (storage-provider lookups). `MainWindow.ItemPalette.HasModuleWithHaks`, `MainWindow.FileOps.SaveFileAs`, `NewCharacterWizardWindow.FileType`, `SettingsWindow.UpdateCurrentModuleDisplay`.

#### Process launch

`LaunchTrebuchetSettings` switched from `Arguments = "--settings"` to `ProcessStartInfo.ArgumentList.Add("--settings")` per repo CLAUDE.md (no string-concat argument parsing).

#### Game-data sourcing (`Services.GameDataWarnOnce`)

Hardcoded per-id fallback tables in 8 services / panels masked missing data with stock-NWN English values — wrong/blank for CEP/PRC custom content and non-English TLK files. The new `GameDataWarnOnce.Warn(key, message)` helper logs one WARN per `key` per process (ConcurrentDictionary-backed dedup) so missing data surfaces without spamming the log.

| Site | Old | New |
|------|-----|-----|
| `CreatureDisplayService.GetRaceName` | 7-race English switch | `Race {id}` + WARN-once |
| `CreatureDisplayService.GetClassSkillPointBase` | 22-class table | engine default 2 + WARN-once |
| `ClassService.EstimateBab` | 11-class progression switch | 3/4 estimate + WARN-once. `AttackBonusTable` 2DA stays authoritative. |
| `SkillService.GetSkillName` / `GetSkillKeyAbility` | stock-28 last-ditch tables | kept (acceptable last-ditch per #2251 review) + WARN-once per id |
| `FeatService.LookupFeatName` | 12-feat last-ditch table | kept + WARN-once per id |
| `AppearanceService.GetAllPhenotypes` | synthetic Normal+Large when 2DA empty | kept + WARN-once |
| `CharacterCreationService.GetDefaultAppearanceForRace` + `NewCharacterWizardWindow` copy | Human=6 last-ditch | kept + WARN-once |
| `ClassesPanel.GetClassFeatures` | English flavor-text switch | reads `classes.2da` `Description` column via TLK strref; blank + WARN-once when missing |
| `SpellService.GetSpellInfo` (#2480) | Cleric/Druid/Paladin/Ranger hardcoded to class IDs 2/3/6/7 | `ResolveClassIdByLabel("Cleric"/…)` for all 7 caster columns (Bard/Sorcerer/Wizard already did this in #1747); no literal class IDs remain |
| `AppearanceService.GetSizeAcModifier` (#2479) | size→AC switch (1=>2…7=>-8) | reads `creaturesize.2da` `ACATTACKMOD` by SIZECATEGORY row index; stock switch kept as WARN-once fallback. Fixes Gargantuan/Colossal at CEP rows 22/23. |
| `CreatureDisplayService.GetRaceSizeCategory` (#2479) | size→name switch (1..5, default Medium) | reads `creaturesize.2da` `LABEL` (title-cased) by row index; stock switch kept as WARN-once fallback |
| `CreatureDisplayService.GetAllRaces` / `GetPlayerRaces` / `GetAllClasses` (#2479) | `for i<256` + `count>N && i>50` early-break | iterate real `Get2DA(name).RowCount` (races capped at 256 for byte IDs); no early-break, so CEP races / PRC prestige classes past row 50 are no longer dropped |

`MockGameDataService` (Radoub.TestUtilities) gained `SkillPointBase` column on the classes table and `cls_atk_1/2/3` 2DA tables (40-row BAB progressions) so prestige-prerequisite and BAB tests verify against authoritative data instead of the removed hardcoded estimate.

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
| `FileBrowserPanelBase` Name/Tag sort + search | Sprint 4 of epic #2186 (#2201, PR #2213). `MainWindow.axaml.cs` holds an `ISharedPaletteCacheService` pointing at `~/Radoub/Cache/CreaturePalette/` (per-resource subdirectory, isolated from `ItemPalette` + `StorePalette`). `InitializePanels` wires the cache + `_gameDataService` onto the panel. After a successful `SaveFile()`, `BrowserSaveNotifier.NotifyAsync(creatureBrowserPanel, _currentFilePath)` fires fire-and-forget so the saved row's `Tag` / `DisplayLabel` refresh in place without a full reindex. `CreatureBrowserPanel.IndexMetadataAsync` uses a GFF-direct read helper that handles both UTC and BIC file types (`UtcReader.Read` / `BicReader.Read` would reject the wrong header) — BIC vault rows hydrate alongside UTC blueprints. Module + vault rows always GFF-read; ServerVault rows skip the cache (disambiguated `entry.Name = "{resref} ({playerName})"` would not match a ResRef-keyed cache). |
| `Radoub.UI.Controls.ItemDetailsPanel` | InventoryPanel right-hand details column (#1996, PR #2151) — extracted from QM and adopted by Fence; bound via `DataContext = ItemViewModel`. `UpdateItemDetails(ItemViewModel?)` resolves cache-loaded items via `ItemResolver` and eagerly loads placeholder icon from `avares://Radoub.UI/{IconPath}` when `IconBitmap` is null (the shared panel binds `IconBitmap` directly with no path-based fallback). |
| `Radoub.UI.Controls.ModelPreviewGLControl` + helpers | OpenGL renderer + `OpenGLShaderManager`, `MeshSkipHeuristic`, `SmoothGroupNormals`, `VertexWelder`, `ModelViewController`, `TextureService` — all promoted from QM in PR #2156 (#1908 prep). `AppearancePanel` is now a thin Quartermaster-specific wrapper around the shared renderer; `SetTextureService` / `SetModelService` plumbing unchanged. Memory hardening from #2034 preserved verbatim across the move. |
| `Radoub.UI.Services.MdlPartComposer` + `MdlPartBoneMap` + `MdlPartNaming` | Generic skeleton+parts → composite `MdlModel` composer extracted from QM `LoadPartBasedCreatureModel` in PR #2160 (PR3a of #1908). Two entry points: `Compose(skeletonResRef, parts, adjustSeams)` for armor / creature body (mesh re-parenting under skeleton bones, body-part bitmap-field override, head/neck/chest seam-overlap nudge for #1557, composite bounds aggregation), and `ComposeFlat(partResRefs)` for skeleton-less composite weapons. `MdlPartBoneMap.GetBoneNameForPart(partType)` maps the 19 NWN body part types (`head`, `chest`, `shol`, `bicepl`, etc.) to skeleton bone names (`head_g`, `torso_g`, `lshoulder_g`, `lbicep_g`, etc.). `MdlPartNaming.BuildBodyPartName(prefix, partType, n)` is the pure-string `{prefix}_{partType}{n:D3}` helper. Tests live in `Radoub.UI.Tests/Services/`. |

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
- MASTERFEAT subtype variants are filtered by class eligibility before grouping (#2096). `FeatService.IsSubtypeStructurallyApplicable(creature, subtypeFeatId)` drops variants the character cannot take: a `REQSKILL` subtype (Skill Focus family) must have its governed skill available via `SkillService.IsSkillAvailable` (class **or** cross-class skill in any of the creature's classes — multiclass widens this); a `MINSPELLLVL > 0` subtype (Spell Focus family) requires a spellcasting class (`FeatService.HasCasterClass`). `IsSubtypeApplicable(...)` adds the validation level on top — Strict also requires `CheckFeatPrerequisites().AllMet`. Both wizard grouping sites filter `group.SubtypeIds` and drop master rows whose surviving list is empty. Tests: `FeatServiceSubtypeApplicabilityTests`.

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
- Clone-and-commit for cancel/error safety (see below)
- Consolidated mode projects class levels, total level, and BAB via `FeatPrereqOverrides` so feat prereqs evaluate post-level-up state

### Clone-and-Commit (#2676, epic #2571)

The wizard edits a private copy and writes the caller's creature only on a successful apply.

```
open     → _creature = CreatureCloning.Clone(caller's creature); _liveCreature = caller's
navigate → every step mutates _creature only
finish   → ApplyLevelUp() on _creature, then _liveCreature.CopyFrom(_creature)
cancel / X / Esc / error → discard _creature; _liveCreature was never touched
```

`_liveCreature` has exactly two writes: the constructor assignment and `CommitToLiveCreature()`. No step partial references it.

Replaced a hand-maintained `RestoreFromOriginal()` rollback that omitted `HitPoints`/`MaxHitPoints`/`CurrentHitPoints` and `FortBonus`/`RefBonus`/`WillBonus` (#2572), and assigned list references rather than copies, making the snapshot single-use. The tentative ability increments that step 3 projects for feat prereqs also leaked to the live creature when the window was closed via the title-bar X (#2573). Both classes of bug are structurally impossible now: there is no rollback field list to drift and no shared reference to leak through.

Two constraints worth preserving:

- Clone with `CreatureCloning.Clone`, never `UtcFile.DeepCopy()`. `DeepCopy` is type-blind and returns a plain `UtcFile`, so cloning a `BicFile` silently drops all 27 player-only fields — Age, Experience, Gold, QBList, ReputationList, LvlStatList. Tracked in #2698.
- Commit with `CopyFrom`, not by reassigning the reference. Panels hold the live creature, so the commit must preserve instance identity.

`OnFinishClick` catches specific types only. Level-history encoding is guarded inside `LevelHistoryService.Encode` so a serializer failure cannot abort an otherwise-valid level-up.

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

OpenGL-based creature appearance rendering split across six classes. **All renderer classes moved to `Radoub.UI` in PR #2156**, and the part-mesh composition logic (formerly `ModelService.LoadPartBasedCreatureModel`'s ~250 lines of bone walks, mesh re-parenting, seam-overlap, and bounds aggregation) moved to `Radoub.UI.Services.MdlPartComposer` in **PR #2160** (PR3a of #1908). Quartermaster's role is now: provide creature-specific resolution (appearance.2da → race/gender/phenotype prefix, equipped-armor lookup, human-fallback prefix), build a `(partType, resRef)` list, and delegate composition to the shared composer. `ModelService.cs` shrunk from 870 to 389 lines (-481 net) across the move.

| Class | Location | Role |
|-------|----------|------|
| **ModelPreviewGLControl** | `Radoub.UI.Controls` | Avalonia `OpenGlControlBase` subclass: render loop, mesh buffer assembly, texture upload, animation tick |
| **ModelViewController** | `Radoub.UI.Services` | Pure math: camera state (rotation / zoom / pan target), world transforms, skinning transforms, pose override (#2124). No GL dependency, fully testable. |
| **OpenGLShaderManager** | `Radoub.UI.Controls` | GL lifecycle: shader compilation, linking, uniform setters. Owns shader program handle. |
| **SmoothGroupNormals** | `Radoub.UI.Controls` | Per-corner normal computation from face plane normals and SurfaceId smoothgroup bitmasks (#2026). Pure static helper, no dependencies. |
| **VertexWelder** | `Radoub.UI.Controls` | Deduplicates face-corner vertex streams by `(position, normal, UV)` triple (#2026). Pure static helper. |
| **MeshSkipHeuristic** | `Radoub.UI.Controls` | Texture-based skip rule for tiny bone-visualisation trimeshes (#2057). Pure static helper. |
| **TextureService** | `Radoub.UI.Services` | PLT/TGA/DDS texture loading, palette layered texture rendering. LRU caches preserved (palette 128, rendered 64). |
| **MdlAnimationEvaluator** | `Radoub.Formats` | Samples a named animation's per-node position/orientation/scale keyframes at a given time, returning a `Dictionary<string, NodePose>` for the render pipeline (#2124). |
| **MdlPartComposer** | `Radoub.UI.Services` | Generic skeleton+parts → composite `MdlModel`. `Compose()` for armor / creature body (with bone re-parenting + #1557 seam-overlap nudge); `ComposeFlat()` for skeleton-less composite weapons (#1908 PR3a, #2160). Used by QM `ModelService` and by Relique's PR3b 3D item preview wiring. |
| **MdlPartBoneMap** | `Radoub.UI.Services` | Static partType → `bone_g` lookup table (19 entries; `head` → `head_g`, `chest` → `torso_g`, `shol` → `lshoulder_g`, etc.). |
| **MdlPartNaming** | `Radoub.UI.Services` | Static `BuildBodyPartName(prefix, partType, n)` → `{prefix}_{partType}{n:D3}`. |

QM's `AppearancePanel` is now a thin wrapper that constructs per-window `TextureService` and `ModelService` instances and forwards them to the shared renderer via `SetTextureService` / `SetModelService` (existing API, unchanged). `ModelService` itself constructs an `MdlPartComposer` in its ctor and delegates all part-mesh assembly to it.

### Rendering Pipeline

```
AppearancePanel → ModelService → TextureService → ModelPreviewGLControl
                                                    ├── ModelViewController (transforms + pose override)
                                                    ├── OpenGLShaderManager (shaders/uniforms)
                                                    ├── MdlAnimationEvaluator (#2124)
                                                    ├── SmoothGroupNormals (#2026)
                                                    └── VertexWelder (#2026)
```

### Texture Fallback Chain

PLT → TGA → DDS → PBR `_d` diffuse → Human fallback bitmap

- BioWare proprietary DDS format conversion (20-byte → standard 128-byte header)
- Grayscale TGA support (type 3/11) for ghost creatures
- PLT-only invalidation on color change — `SetColorIndices()` deletes only PLT-backed entries from the GL texture cache; flat TGA/DDS textures (color-independent) survive (#2058). Tracked via `_pltTextureNames` populated during `UpdateTextures()` from the `isPlt` flag returned by `LoadTextureWithKind`/`LoadTexturePreferBIFWithKind`.
- **PBR `_d` diffuse fallback (#1755)**: NWN:EE PBR textures store the diffuse as `<name>_d` (with `_n`/`_r`/`_i` companions). When the bare name has no PLT/TGA/DDS, `LoadTextureWithKind` tries `<name>_d`. Fixes white CEP3-from-NWN2 creatures (Txpple beetles, CEP `una` spiders/rat).
- **Source-tier preference (#1758)**: `PreferBifTextures` is set per-model from `TextureSourcePolicy.PreferBif(_modelService.LastLoadedModelSource)` in `AppearancePanel.DataLoading`. HAK/Module models use the HAK-first chain (their own pack's texture wins); base/Override models keep BIF-prefer (#1867). When a non-base model still falls back to a base-game texture, `ModelPreviewGLControl.TextureSourceChanged` fires and the panel shows an inaccurate-preview warning. Replaces the old unconditional `PreferBifTextures = true` that gave CEP models a stale base stub. Resolver-level generalization tracked in #2397.
- `LoadTexturePreferBIF()` (base/Override models only now) — Override → BIF (skip HAK), falls back to full resolution for CEP-only textures

### Texture Orientation and Channel Handling

UV coordinates are passed raw to the shader (no V-flip), matching nwnexplorer behavior.

| Format | Orientation Fix | Channel Fix |
|--------|----------------|-------------|
| TGA | Flip vertically (top-down → OpenGL bottom-up) | None (TgaReader outputs RGBA) |
| PLT | Flip vertically (top-down → OpenGL bottom-up) | None (PltReader outputs RGBA) |
| DDS (BioWare) | None (Pfim output is OpenGL-native) | R↔B swap (BioWare stores BGR 5:6:5 endpoints) |
| DDS (standard) | None (Pfim output is OpenGL-native) | None (Pfim outputs RGBA) |

### Normal Strategy (#2026)

Per-mesh decision based on how the MDL encodes hard edges:

| Mesh Condition | Normal Source | Rationale |
|---|---|---|
| More than one distinct `SurfaceId` bitmask across faces | `SmoothGroupNormals.ComputePerCorner` — per-face-corner normals averaged from faces sharing at least one `SurfaceId` bit | The author used Aurora's smoothgroup mechanism. Stored per-vertex normals are an unreliable BioWare compiler artifact here (verified on `pfh0_head001`: ~27% of mirror-pair vertices had asymmetric stored normals). |
| Single `SurfaceId` across all faces | Stored `mesh.Normals` per-vertex array | The author encoded hard edges by duplicating vertices at the same position with different stored normals (e.g. shoulder/waist seams on body parts). Topology-averaging those would flatten intentional creases. |

After normal selection, `VertexWelder.Build` collapses face-corners with matching `(position, normal, UV)` triples. Same-smoothgroup neighbours share all three attributes and merge to a single GPU vertex; disjoint smoothgroups or UV seams produce different keys and stay separate. The GPU interpolates normals across welded (shared) edges and shows a hard boundary at unwelded seams.

```mermaid
flowchart LR
    A[mesh.Faces] --> B{distinct<br/>SurfaceIds > 1?}
    B -- Yes --> C[SmoothGroupNormals<br/>ComputePerCorner]
    B -- No --> D[mesh.Normals<br/>indexed by face corners]
    C --> E[Per-corner<br/>attribute arrays]
    D --> E
    E --> F[VertexWelder.Build]
    F --> G[GPU vertex buffer<br/>+ remapped index buffer]
```

### Lighting

Two-sided Lambertian lighting using `abs(dot(normal, lightDir))`. Ensures thin single-layer surfaces (bat wings, dragon membranes) are lit from both sides.

NWN textures already carry painted-in shading (skin highlights, cloth folds, eye shadow). Strong directional lighting on top of that texture detail exposes low-poly facets and fights the painted look, which was the surface symptom of #2026. The directional contribution is tuned low and ambient high so the texture dominates the render, matching the Aurora toolset's visual:

| Uniform | Value | Role |
|---|---|---|
| `lightDir` | `Normalize(0.3, -0.5, 0.8)` | Directional source |
| `lightColor` | `(0.25, 0.25, 0.25)` | Gentle directional cue only |
| `ambientColor` | `(0.70, 0.70, 0.70)` | Texture dominates |

Fragment-shader gamma lift is `pow(result, 1/1.1)`. Earlier values (ambient `0.95`, gamma `1/1.6`) over-brightened and bleached textures — most visible once the PBR `_d` fallback (#1755) loaded real diffuse maps on many creatures; lowered in #1762.

### Debug Visualisation

`ModelPreviewGLControl.DebugMode` (int) selects a fragment shader path. Cycled by the F8 keyboard shortcut from `MainWindow` via `AppearancePanel.CycleDebugMode()`:

| Mode | Output |
|---|---|
| 0 | Normal rendering (default) |
| 1 | World-space normals as RGB (`xyz → rgb` remapped from `[-1,1]` to `[0,1]`) |
| 2 | Lighting dot-product as grayscale — signed `max(dot(N,L), 0)` |
| 3 | Texture only, no directional lighting — reference for texture-dominant look |
| 4 | Texture tinted red on lit side / green on unlit side |

The current mode is surfaced in the status bar. All modes are ASCII-only in GLSL source (ANGLE on Windows rejects non-ASCII inside shader comments).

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

### Camera Input (#2124)

`OpenGlControlBase` has no hittable `Background` brush, so pointer events do not register on its transparent pixels. `AppearancePanel.axaml` overlays a transparent `Border` (`ModelPreviewInputSurface`) on top of the GL control in the same `Grid` cell. `AppearancePanel.EventHandlers.cs` attaches pointer / wheel / key handlers to that Border and forwards them to public methods on the GL control.

| Gesture | Method | Effect |
|---|---|---|
| Left drag | `RotateByPixels(dx, dy)` | Free orbit (both axes, no clamp); 0.01 rad/px |
| Middle drag / Shift+Left drag | `PanByPixels(dx, dy)` | Pan camera target in world space; scaled by viewport height and camera distance |
| Scroll wheel | `ZoomAtCursorPixels(pos, deltaY)` | 1.1× per notch; pivot at cursor via `UnprojectToTargetPlane` |
| Arrow keys / WASD | `Rotate` | Discrete 0.1 rad step |
| Home | `ResetView` | Clear pan, restore default rotation + zoom |
| F8 | `CycleDebugMode` | Cycle `DebugMode` 0..4 |
| F / B / L / R / T buttons | `SetViewPreset(ViewPreset)` | Snap to preset orientation, clear pan, reset zoom |

`ModelViewController.CameraTarget` is now honored in the view matrix. Before #2124, `LookAt` was hard-coded to `Vector3.Zero` and zoom only scaled distance-to-origin — zooming in pushed off-center detail off the screen. `ZoomAtPoint(factor, pivot)` scales zoom *and* pulls the camera target a matching fraction toward the pivot so the cursor-space point stays put. Pivot pull is suppressed when the zoom clamps (`0.1..10`) to prevent drift at the limit. Far plane scales with `CameraTarget.Length() / cameraDistance` so panned vertices stay in the frustum.

### Animation Playback (#2124)

Animation keyframes are sampled per frame by `MdlAnimationEvaluator.EvaluatePose(animation, time)`. Result is a `Dictionary<string, NodePose>` keyed on node name. `ModelPreviewGLControl.GetWorldTransform` walks a node's parent chain and, for any node whose name has a pose override, substitutes the sampled Position / Orientation / Scale in place of the bind values.

```mermaid
flowchart LR
    A[Animation selected] --> B[AdvanceAnimation<br/>per render tick]
    B --> C[MdlAnimationEvaluator<br/>EvaluatePose]
    C --> D[Dictionary&lt;name, NodePose&gt;]
    D --> E[GetWorldTransform<br/>walks parent chain]
    E --> F[Substitute sampled<br/>transform if name matches]
    F --> G[Apply to mesh vertices]
```

**Supermodel inheritance.** Most creature MDLs don't author their own idle / walk / attack / cast — they inherit from a supermodel chain (`a_ba`, `a_fa`, etc.). `ModelService.MergeSuperModelAnimations` walks `model.SuperModel`, loads the parent via `LoadModel`, appends animations the leaf doesn't already define, and repeats recursively. Cycle detection prevents infinite loops on malformed chains. Leaf animations win by name.

**Part-based creatures.** Humanoids (human / elf / dwarf / halfling / gnome / half-orc / half-elf) are assembled by `ModelService.LoadPartBasedCreatureModel` from a skeleton MDL plus per-slot body-part MDLs. The composite model now reuses the skeleton's full bone hierarchy as its `GeometryRoot` (previously a flat `composite_root` dummy). Each body-part mesh attaches as a child of its target bone (found via `FindBoneByName` using `GetBoneNameForPart`, e.g. `handl → lhand_g`). The existing `GetWorldTransform` parent-chain walk then picks up animated transforms from every bone in the chain — shoulder → bicep → forearm → hand.

**Playback control.** `ModelPreviewGLControl` owns `_activeAnimation`, `_animTime`, `_animSpeed` (0.1..5, UI clamp 0.1..2), `_animPlaying`. `AppearancePanel` exposes a dropdown, play/pause button, scrub slider, and speed slider. Dropdown-change pauses playback and seeks to 0; scrub-drag pauses and seeks. Advance is `_animTime += dt * _animSpeed`, wrapping on `Length`.

`AppearancePanel` subscribes and shows a status line below the 3D preview when meshes are hidden or filtered. Shows both filtered trimesh count and hidden mesh count when applicable. Uses `BrushManager.GetInfoBrush()` and `FontSizeSmall` dynamic resource.

### Appearance List

Display format: `[ID] Name (resref)` — e.g., `[2] Bat (c_a_bat)`. Resref sourced from `AppearanceInfo.Race` field. Right-click context menu with Copy Appearance Info / Name / ResRef / ID. Search via `AppearanceFilterHelper.MatchesTextSearch` matches Name, Label, and Race fields.

The Copy context menu is a single `ContextMenu` attached once to the parent `ListBox` in `WireEvents()`, not per-item (#2058). Handlers resolve the current `SelectedItem.Tag` (the `AppearanceId`) at click time and look up display data from the cached `_appearances` list. Fallback for unknown appearances synthesizes from the `ListBoxItem` content string. Previously each of ~5000 rows allocated its own `ContextMenu` + 4 `MenuItem`s + 4 async lambdas, re-allocated on every search keystroke and filter toggle.

### Panel Lifecycle & Event Unsubscription

`AppearancePanel.EventHandlers.cs` pairs `WireEvents()` / `WireBodyPartComboEvents()` with symmetric `UnwireEvents()` / `UnwireBodyPartComboEvents()`. The panel subscribes `Unloaded` in `InitializeComponent()` and calls `UnwireEvents()` on detach, releasing ~40 handler subscriptions (22+ ComboBox `SelectionChanged`, 8 `Click`, 5 pointer/wheel/key handlers on the input surface, 4 animation handlers, 4 color swatches, 3 source filters, plus search/phenotype). This lets the prior `CurrentCreature` graph and its child 2DA references be garbage-collected between creature switches (#2034). Five view-preset button handlers were refactored from anonymous lambdas to named methods (`OnViewFrontClicked` etc.) so they can be unsubscribed by reference.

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

**Armor overrides (#2601)**: Equipped chest armor's `ArmorPart_*` fields override creature body part numbers via `ModelService.ResolvePartNumber(creatureValue, armorValue)`, which applies the Aurora engine rule (xoreos `creature.cpp:533`): `armorValue > 0 ? armorValue : creatureValue`. The armor part wins whenever it is present and >0 — **even when the creature's own `BodyPart_*` is 0** (the common case for shoulders/belt). A creature value of 0 no longer suppresses an armor-supplied part (the prior short-circuit dropped armor pauldrons/belt on creatures like Bucky). Robe is armor-only (no creature body part) — loaded from `ArmorPart_Robe` when >0.

**Robe handling (#1989)**: A robe model is a near-complete posed body — it carries its own `torso_g`/`rbicep_g`/`rforearm_g`/`rhand_g`/`rthigh_g`/`rshin_g` bone-mesh hierarchy plus `coat`/`arms` skin meshes. `LoadPartBasedCreatureModel` loads the robe first; if it actually resolved, `RobePartSuppression` skips the body parts the robe replaces (chest, pelvis, legs, shoulders, biceps, forearms, hands, shins) — suppression is conditional so a missing robe doesn't strip the body to nothing. The shared `MdlPartComposer` then grafts the robe as a whole subtree (`IsFullBodyPart` → `GraftPartSubtree`) preserving internal transforms, rather than splicing meshes onto skeleton bones (which collapsed/ballooned limbs). Per-variant residuals (Render=false limb meshes, cloak placement) #2398; robe/skin animation #2399/#2400.

### Model Source Logging

`ModelService` logs which BIF/HAK file each model was loaded from via `FindResourceWithSource`. Helps identify when CEP overrides affect base game creatures.

### Module Directory Resource Resolution

`GameResourceResolver` searches Module Directory → Override → HAK → BIF. The module directory is set via `ConfigureModuleHaks()`, which all module-aware tools call. This allows `ModelService.LoadEquippedArmor()` to find module-local custom armor UTIs without per-tool workarounds.

`FindBaseResource()` intentionally skips module directory — returns Override or BIF only. Previously used by `LoadModelPreferBIF()` to protect base game skeletons from HAK overrides. As of #1676, all model loading uses standard resolution (`LoadModel()` via `FindResourceWithSource`) — the MDL parser handles both binary and ASCII CEP HAK models correctly.

### Module Switch Detection

`MainWindow.FileOps.LoadFile()` tracks `_lastLoadedModuleDir`. When a file is loaded from a different module directory, it calls `ConfigureModuleHaks()` to update HAK resolution and clears model/texture caches via `AppearancePanel.ClearResourceCaches()`. After module switch detection, `UpdateModuleIndicator()` refreshes the status bar module display. Prevents stale CEP HAK resources from persisting across module switches.

`GameDataService.ConfigureModuleHaks()` always calls `UpdateHakPaths()` and clears caches, even when no module paths are provided. This ensures a clean state when switching away from a module with HAKs to one without. The early-return path (invalid directory) explicitly clears the module directory to prevent stale references.

### Color Swatches

The Skin/Hair/Tattoo1/Tattoo2 Border controls in `AppearancePanel.axaml` have no `Background="{DynamicResource ...}"` set in XAML (#2004). `UpdateColorSwatch` assigns a `SolidColorBrush` at load time and on color-picker confirmation. Setting `Background` via XAML DynamicResource would keep a live resource observer on the property; subsequent `ApplySharedTheme()` calls (fired on every `MainWindow.Activated` event) could reassert the theme brush and overwrite the color. No Background in XAML means only the code-assigned value is ever applied.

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

`LoadFile` is truly async (#2252) — `BicReader.Read`/`UtcReader.Read` block on disk I/O and GFF parse, so the parse runs inside `Task.Run` while the UI thread stays responsive. Deep-inventory BIC loads previously froze the window for multiple seconds.

```csharp
private async Task LoadFile(string filePath)
{
    var isBic = Path.GetExtension(filePath).Equals(".bic", StringComparison.OrdinalIgnoreCase);
    var creature = await Task.Run<UtcFile>(() =>
        isBic ? BicReader.Read(filePath) : UtcReader.Read(filePath));
    _currentCreature = creature;
    _currentFilePath = filePath;
    PopulateInventoryUI();
    LoadAllPanels(_currentCreature);
}
```

### F4 Rename Flow (#2285)

Rename captures the old path, performs `File.Move`, persists the new ResRef via `SaveFile`, then removes the stale browser row by old path and triggers a panel refresh. Without the explicit removal the pre-rename row lingers pointing at a path that no longer exists — clicking it errors "file not found" and the new file is invisible until a manual reload.

```csharp
var oldFilePath = _currentFilePath;
File.Move(oldFilePath, newFilePath);
_currentFilePath = newFilePath;
await SaveFile();

var panel = this.FindControl<CreatureBrowserPanel>("CreatureBrowserPanel");
if (panel != null)
{
    panel.RemoveEntryByFilePath(oldFilePath);   // drop stale row
    await panel.RefreshAsync();                 // re-scan module → new file appears
}
```

`RemoveEntryByFilePath` lives on the shared `FileBrowserPanelBase` (see [Radoub-UI-Developer](Radoub-UI-Developer)).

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

### Down-Level / Save Level 1 Copy (#2249)

`OnDownLevelClick` in `MainWindow.MenuDialogs.cs` produces a level-1 copy of the current creature at a user-chosen save path. The flow routes through the shared `Radoub.Formats.Utc.CreatureCloning` helper (see [Radoub-Formats-BIC](Radoub-Formats-BIC#creaturecloning-helper-2249)) so the clone preserves runtime type — a `BicFile` source stays a `BicFile`, keeping Age, Gold, Experience, QBList, ReputationList, and LvlStatList intact.

```mermaid
sequenceDiagram
    participant U as User
    participant H as OnDownLevelClick
    participant CC as CreatureCloning
    participant B as BicFile.FromUtcFile
    participant Strip as StripCreatureToLevelOne
    U->>H: Down-Level menu
    H->>U: SaveFilePicker(.utc / .bic)
    H->>CC: Clone(_currentCreature)
    CC-->>H: typed deep copy
    alt UTC source bound to .bic path
        H->>B: FromUtcFile(copy)
        B-->>H: BicFile (Age=25, XP from level, default QBList)
    end
    H->>Strip: StripCreatureToLevelOne(copy)
    Note over Strip: 1 class @ lvl 1, racial+granted feats only,<br/>skills zeroed, BIC XP=0 + LvlStatList truncated
    H->>CC: Save(copy, savePath)
    CC->>CC: dispatch BicWriter vs UtcWriter by extension
```

`StripCreatureToLevelOne` polymorphically handles both `UtcFile` and `BicFile` — base-level resets apply to both, BIC-only resets (`Experience = 0`, `LvlStatList` truncated to first entry) trigger only when the runtime type is `BicFile`. Gold, Age, QBList, ReputationList are preserved as user data.

Known correctness gaps tracked in #2277 (HP not recalculated, feat/skill/stat math doesn't match a freshly-built level-1 character).

`TestingTools/BicInspector` (console app) reads and diffs UTC/BIC files for verifying these flows without launching the GUI.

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

**Sequential execution is enforced** (#1526). FlaUI tests share desktop-global resources (foreground window, focus, UIA client). Three layers of protection:

1. **Within the assembly**: `[assembly: CollectionBehavior(DisableTestParallelization = true)]` in `Radoub.IntegrationTests/AssemblyInfo.cs` serializes every test regardless of `[Collection]` assignment.
2. **Across processes**: `FlaUITestBase` acquires a named system mutex (`Global\Radoub.FlaUI.SerialExecution`, 30 s timeout) per test. Concurrent `dotnet test` runs from terminal + IDE Test Explorer + CI block on the mutex with a clear error rather than racing.
3. **Launch retry**: `StartApplication` retries once if `GetMainWindow` returns null on the first attempt — handles residual desktop-focus races (kills the process, waits 500 ms, relaunches). Both null events log loudly to `Console.Error` so real launch regressions can't hide as transient.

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

*Page freshness: 2026-07-21* <!-- updated by PR #2697 (#2676 sprint; #2572/#2573/#2696): Level-Up wizard converted to clone-and-commit. Constructor takes _creature = CreatureCloning.Clone(caller) and holds the caller as _liveCreature; every step partial mutates _creature only; OnFinishClick applies then calls CommitToLiveCreature() → _liveCreature.CopyFrom(_creature). Cancel/X/Esc/error discard the clone with no rollback call. DELETED RestoreFromOriginal() and _originalCreature — the old rollback restored 11 fields and omitted HitPoints/MaxHitPoints/CurrentHitPoints + FortBonus/RefBonus/WillBonus (#2572), and assigned list REFERENCES from the snapshot rather than copies, so _creature and _originalCreature aliased after one rollback (snapshot single-use, unreported). #2573 was X-button only: no IsCancel on the Cancel button means Escape does nothing at all on this window, and PrepareStep6 already unapplied on reaching the summary, so the leak window was steps 2-5. GOTCHA: clone via CreatureCloning.Clone, NOT UtcFile.DeepCopy() — DeepCopy is type-blind, returns a plain UtcFile, and drops all 27 BicFile player-only fields (Age/Experience/Gold/QBList/ReputationList/LvlStatList); building the wizard clone on it would have caused data loss on every BIC level-up (#2698 tracks consolidating DeepCopy onto CreatureCloning.Clone). New UtcFile.CopyFrom (Radoub.Formats) commits by round-tripping through the type's own writer/reader and assigning field-by-field, preserving instance identity because panels hold the live creature by reference; BicFile overrides CopyFromCore for the BIC writer/reader; cross-type copies throw (conversion is BicFile.FromUtcFile's job). Consequence worth knowing: copy fidelity == save fidelity, so BicWriter's deliberate Table 2.6.2 exclusions (TemplateResRef, Comment, ChallengeRating, Conversation) do NOT survive a BIC-to-BIC copy — pinned by explicit tests, not a bug. #2696 ApplyOverflowAbilityIncreases extracted to LevelUpApplicationService: _abilityIncreasesByLevel holds only increments that fit the every-4th-level slots (the levelIdx < _abilityIncreaseLevels.Count guard silently discards the rest), so consolidated apply dropped the CE overflow the single-level path applies via ExtraAbilityIncreases. LevelHistoryService.Encode now try/catches like its sibling Decode — a JsonException from the encoder previously escaped OnFinishClick's narrowed filter past Close() into the Avalonia dispatcher. FIXED in PR #2703: #2701 GetLevelUpFeatCount computed newTotalLevel from creature current level + 1 and ignored its newClassLevel parameter, so the consolidated pooling loop got the same answer every iteration and multi-level apply offered ZERO general feats (1→5 should offer 1, 1→8 should offer 2); granted feats were unaffected because they use the loop's own lvl. Now projects newTotalLevel = current total + (newClassLevel - currentLevelInThatClass), matching the projection PrepareStep3 already builds for prereqs (FeatSelection.cs:45-46) — the per-class delta matters for multiclass, where the queried class level is not the character level. GetExpectedFeatCount deliberately unchanged: it takes no level parameter and audits current state, and its 1 + totalLevel/3 agrees with the per-level rule. GOTCHA for test authors: every pre-existing GetLevelUpFeatCount test passed against the buggy code because each was a single-level case where current+1 coincidentally equalled the queried level — hold creature state fixed and vary only the queried level, or the test cannot see this class of bug. Querying class level 1 of a NEW class is not character level 1 (no racial feat). #2700 tracks making the wizard non-modal (user cannot consult character panels while levelling). | prior: PR #2656 (#2655 sprint; #2515/#2459): SaveFileAs picker replaced with shared Radoub.UI SaveBlueprintWindow (Extensions current-type-first [utc,bic] or [bic,utc], DefaultDirectoryByExtension utc→module / bic→localvault, Context QuartermasterScriptBrowserContext). The post-pick block is byte-identical to before — only the extension source changed, from Path.GetExtension(osFile) to "." + Result.Extension — so ValidateAuroraFilename, ValidatePlayableClassForBic, and BOTH conversion directions (BicFile.FromUtcFile, ToUtcFile + the portraits.2da PortraitId lookup fix) are preserved; cancel returns before any state mutation. PromptSaveNewCreature (the wizard's Finish-time save) likewise moved off SaveFilePickerAsync to the same dialog: ONE in-app save path, no second OS prompt. NOTE an earlier approach that prepopulated ChosenSavePath with a module-default path was implemented then REVERTED — it still popped the OS dialog (so it did not meet the one-in-app-path goal) and its fixed "new_creature" filename routed Finish down the direct-SaveFile branch, enabling silent overwrite and decoupling the filename from the character's ResRef; WizardSavePathResolver was deleted with it and UpdateFileTypeCards restored to clear-to-empty. #2459 dirty-on-open: MainWindow.FileOps cleared the loading guard synchronously right after LoadAllPanels while panels defer their own IsLoading reset via BasePanelControl.DeferLoadingReset at DispatcherPriority.Background, so queued populate-time SelectionChanged/TextChanged events reached MarkDirty (wired in InitializePanels) after the guard had dropped and marked a freshly opened file dirty. New Services/DeferredGuardReset.cs posts the window's reset (_isLoading=false; ClearDirty; UpdateTitle) at the SAME Background priority — dispatcher is FIFO within a priority and the window posts after the panels, so it drains last. Shared LoadingResetPriority const is now referenced by both DeferredGuardReset and BasePanelControl.DeferLoadingReset (plus the 3 inline panel posts in Stats/Character/Appearance) so the two sides cannot drift. Error-path catch keeps its synchronous clear. Sibling audit: QM-only — Reliquary already deferred (ScheduleLoadingReset), Relique/Fence populate synchronously. | prior: PR #2621 (#2587/#2027/#2028 appearance-list discoverability: ListBox→sortable DataGrid Row#/Name/Model/Maker bound to ObservableCollection<AppearanceRow>; AppearanceFilterHelper row-number search (all-digit query matches exact AppearanceId) + ParseMaker (last paren minus model-resref, skip synthetic (Dynamic)); select-by-item-not-index gotcha documented (sortable grid → SelectedIndex selects wrong row → silently changes AppearanceType); investigation confirmed no rows were ever dropped) | prior: PR #2614 (#2601 armor part resolution: ModelService.ResolvePartNumber(creatureValue, armorValue) extracted + unit-tested; applies engine rule armorValue>0 ? armorValue : creatureValue (xoreos creature.cpp:533) — armor-supplied shoulder/belt parts now render when creature BodyPart_*=0; removed the inverted creatureValue==0 short-circuit that dropped them) | prior: PR #2564 (#2562 ITP E2 #2421: AdvancedPanel + NewCharacterWizardWindow palette-category combo migrated to shared Radoub.UI.Utils.PaletteCategoryComboBinder — deleted PopulatePaletteCategoryCombo "(Id)"/ParentPath display loop + ComboBoxHelper.SelectByTag (synthetic-row) select + inline Tag-cast read-back; now Populate/SelectById/GetSelectedId (SelectById picks index 0 if PaletteID absent, no synthetic row — closed set); creature empty-data fallback = Custom id 1 passed to Populate (binder DefaultFallback is item-oriented). Duplicate/nested category display now inherited from binder BuildDisplayLabels (#2488). No QM-local populate/select/read-back glue remains) | prior: PR #2502 (#1485 wings/tail in 3D preview: ModelService resolves wing/tail MDL via AppearanceService.GetWingModel/GetTailModel MODEL column + GetWingTailScale, passes as Compose supermodels (P-models only); IsRealAttachment/HasConnectorNode filter dropdown lists to MDLs with top-level tail/wings node (excludes c_horse* mounts reused in tailmodel.2da); model caches → ConcurrentDictionary for background filter; SetModelService before SetDisplayService) + PR #2160 + PR #2213 + PR #2275 + PR #2284 + PR #2326 (#2096 MASTERFEAT subtype class-eligibility filter) + PR #2328 (#2291 PortraitBrowserWindow → Radoub.UI; new QuartermasterPortraitBrowserContext with all-asterisk padding skip) + PR #2330 (#2293 AdvancedPanel variables now use shared Radoub.UI VariablesPanel; local VariableViewModel deleted; CanAdd gated on loaded creature) + PR #2394 (#2381 rendering sprint: PBR `_d` diffuse fallback #1755; source-tier texture preference #1758; softer lighting ambient 0.70/gamma 1/1.1 #1762; conditional robe suppression + full-body subtree graft #1989; Edit-menu stubs removed #2250) + PR #2494 (#2487 Aurora data-sourcing sprint: #2480 SpellService all 7 caster columns via ResolveClassIdByLabel; #2479 GetSizeAcModifier reads creaturesize.2da ACATTACKMOD + GetRaceSizeCategory reads LABEL + GetAllRaces/GetPlayerRaces/GetAllClasses iterate RowCount instead of i>50 early-break; stock tables kept as WARN-once fallbacks. #2482 MDL+MTR deferred to own pre-warm) + PR #2525 (#2440 sprint: #2299 palette-cache CTS lifecycle extracted to Services/LinkedCtsHolder (Cancel→Dispose→null, the #2262 pattern); MainWindow.ItemPalette StartGameItemsLoad/ClearAndReloadPaletteCacheAsync use Restart(parentToken?), OnWindowClosing calls CancelAndDispose() FIRST so a close mid-build cancels the in-flight scan instead of waiting on its synchronous tail. #2286 FeatsPanel selected-list grid gained a spacer+separator column between the Has checkbox and feat name, dropped the "Status" header word. #2329 CharacterPanel.Dialogs Browse now calls SetInitialFilters(creature.Race, creature.Gender) — editor path was All/All, wizard path already filtered; QuartermasterPortraitBrowserContext dedupes by ResRef and collapses Race/Sex to -1 when duplicate rows disagree so the pre-filter can't hide a shared portrait) -->

