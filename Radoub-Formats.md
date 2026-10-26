# Radoub.Formats

Shared Aurora Engine file format parsing library for the Radoub toolset.

---

## Overview

Radoub.Formats provides .NET 9.0 parsers for Aurora Engine binary formats used by Neverwinter Nights and other BioWare Aurora games. The library is used internally by Parley and Manifest, and is available for other NWN tools.

**Status**: Stable
**Tests**: 980+ tests across 35+ test files
**Reference**: [neverwinter.nim](https://github.com/niv/neverwinter.nim) for edge case handling

---

## Supported Formats

| Format | Extension(s) | Description | Read | Write |
|--------|--------------|-------------|------|-------|
| [GFF](Radoub-Formats-GFF) | .dlg, .utc, .uti, .jrl, etc. | Generic File Format (tree structure) | Yes | Yes |
| [KEY](Radoub-Formats-KEY) | .key | Resource index for BIF archives | Yes | No |
| [BIF](Radoub-Formats-BIF) | .bif | Binary archive containing resources | Yes | No |
| [ERF](Radoub-Formats-ERF) | .erf, .hak, .mod, .sav | Encapsulated Resource File | Yes | Yes |
| [TLK](Radoub-Formats-TLK) | .tlk | Talk Table (string localization) | Yes | No |
| [2DA](Radoub-Formats-2DA) | .2da | Two-Dimensional Array (data tables) | Yes | No |
| [JRL](Radoub-Formats-JRL) | .jrl | Journal (GFF-based, high-level API) | Yes | Yes |
| UTI | .uti | Item Blueprint (GFF-based, high-level API) | Yes | Yes |
| UTC | .utc | Creature Blueprint (GFF-based, high-level API) | Yes | Yes |
| [UTM](Radoub-Formats-UTM) | .utm | Store/Merchant Blueprint (GFF-based) | Yes | Yes |
| [UTP](Radoub-Formats-UTP) | .utp | Placeable Blueprint (GFF-based) | Yes | Yes |
| [UTD](Radoub-Formats-UTD) | .utd | Door Blueprint (GFF-based) | Yes | Yes |
| [ARE](Radoub-Formats-ARE) | .are | Area Properties + Tile Layout (GFF-based) | Yes | Yes |
| [ITP](Bioware-Legacy-PaletteITP_Format) | .itp | Palette category tree (GFF-based; nested categories) | Yes | Yes |
| BIC | .bic | Player Character (extends UTC with player fields) | Yes | Yes |
| IFO | .ifo | Module information file (GFF-based) | Yes | Yes |
| FAC | .fac | Faction reputation table | Yes | Yes |
| SSF | .ssf | Soundset file | Yes | No |
| MDL | .mdl | Model geometry (binary + ASCII); creature/placeable preview | Yes | No |
| MTR | .mtr | NWN:EE material file (PBR shader/texture bindings; restype 3007) | Yes | No |

---

## Architecture

```
Radoub.Formats/
├── Bif/           # BIF archive reader
├── Common/        # ResourceTypes, Language enums, LruCache&lt;K,V&gt;
├── Erf/           # ERF/HAK/MOD reader
├── Gff/           # GFF reader/writer (core format)
├── Jrl/           # JRL high-level API
├── Key/           # KEY index reader
├── Resolver/      # GameResourceResolver (NWN search order)
├── Services/      # GameDataService, GarbageFilterService, BaseItemTypeService, PlaceableAppearanceService
├── Settings/      # Configuration, path detection, RadoubSettings (BackupRetentionDays, GarbageFilters, etc.)
├── Tlk/           # TLK string table reader
├── TwoDA/         # 2DA data table reader
├── Utc/           # UTC creature blueprint reader/writer
├── Uti/           # UTI item blueprint reader/writer
├── Utm/           # UTM store/merchant blueprint reader/writer
├── Utp/           # UTP placeable blueprint reader/writer
├── Utd/           # UTD door blueprint reader/writer
├── Are/           # ARE area properties + tile layout reader/writer
├── Itp/           # ITP palette category tree reader/writer (nested categories)
├── Bic/           # BIC player character reader/writer (extends UTC)
├── Ifo/           # IFO module information reader/writer
├── Fac/           # FAC faction reputation reader/writer
├── Ssf/           # SSF soundset reader
├── Mdl/           # MDL model reader (binary + ASCII); materialname = trimesh texture3 (#2496)
├── Mtr/           # MTR material reader (texture0 = diffuse; restype 3007, #2496)
├── Gff/Variable/  # VarTableHelper for local variable read/write
└── Search/        # Module-wide search engine (Marlinspike)
    ├── Models/    # SearchCriteria, SearchMatch, FieldDefinition, enums
    ├── Registry/  # SearchFieldRegistry, FieldRegistrations
    └── Providers/ # IFileSearchProvider, 9 type-specific + generic fallback (all with Replace)
```

### Design Patterns

**Reader/File Separation**:
- `*File.cs` - Data model classes (e.g., `GffFile`, `KeyFile`)
- `*Reader.cs` - Static methods for parsing binary data
- `*Writer.cs` - Static methods for serializing to binary (where implemented)

**Loading Methods**:
```csharp
// All readers support three loading patterns:
GffFile gff = GffReader.Read("path/to/file.dlg");           // From file path
GffFile gff = GffReader.Read(stream);                        // From stream
GffFile gff = GffReader.Read(byteArray);                     // From byte[]
```

---

## GameDataService

**Recommended API** for tools needing game data access. Wraps `GameResourceResolver` with 2DA caching and TLK convenience methods.

**Features**:
- Cached 2DA loading (including negative cache for missing files)
- TLK string resolution with custom TLK support
- Settings-based configuration via `RadoubSettings`
- Cache invalidation for configuration changes

**Cache management**: The service holds three internal caches — `_twoDACache`, `_ssfCache`, and `_paletteCache`. `ClearCache()` clears all three in a single `lock` to match the clear block inside `ConfigureModuleHaks()` (#2034). Previously `ClearCache()` only touched `_twoDACache`, leaving SSF and palette entries stale across module switches that went through the public clear API rather than the HAK reconfiguration path.

**Usage**:
```csharp
using Radoub.Formats.Services;

// Create from RadoubSettings (auto-configured)
using var service = new GameDataService();

// Or with explicit config
var config = new GameResourceConfig { GameDataPath = @"C:\Games\NWN\data" };
using var service = new GameDataService(config);

// Load and cache 2DA files
TwoDAFile? baseItems = service.Get2DA("baseitems");
string? itemName = service.Get2DAValue("baseitems", 0, "Name");

// Resolve TLK strings (handles custom TLK offset automatically)
string? text = service.GetString(12345);
string? text2 = service.GetString("12345");  // From string value

// Find resources
byte[]? data = service.FindResource("myresource", ResourceTypes.Dlg);

// Reload after settings change
service.ReloadConfiguration();
```

**When to use**:
- Tools that need repeated 2DA lookups (caching prevents re-parsing)
- Tools that resolve TLK strings from 2DA values
- Any tool using `RadoubSettings` for game path configuration

---

## GameResourceResolver

Lower-level API for resolving resources using NWN's standard search order:

```mermaid
flowchart TB
    Request[Find Resource] --> Module
    Module{Module Directory<br/>loose files} -->|Found| Return[Return Data]
    Module -->|Not Found| Override
    Override{Override Folder} -->|Found| Return
    Override -->|Not Found| HAK
    HAK{HAK Files<br/>in order} -->|Found| Return
    HAK -->|Not Found| BIF
    BIF{BIF via KEY} -->|Found| Return
    BIF -->|Not Found| NotFound[Return null]
```

**Search Order**:
1. Module directory (loose files — highest priority)
2. Override folder (loose files)
3. HAK files (in configured order)
4. Base game BIF files (via KEY index)

`FindBaseResource()` intentionally skips module directory and HAKs — returns Override or BIF only, protecting base game skeleton models from being shadowed.

**Usage**:
```csharp
var config = new GameResourceConfig
{
    GameDataPath = @"C:\Games\NWN\data",
    HakPaths = new[] { "myhak.hak", "anotherhak.hak" },
    CustomTlkPath = "custom.tlk"
};

using var resolver = new GameResourceResolver(config);

// Find a resource
byte[]? data = resolver.FindResource("myresource", ResourceTypes.Dlg);

// List all dialogs
var dialogs = resolver.ListResources(ResourceTypes.Dlg);

// Resolve TLK strings (handles custom TLK offset automatically)
string? text = resolver.GetTlkString(strRef);
```

---

## Quick Start

### Reading a GFF File

```csharp
using Radoub.Formats.Gff;

// Read dialog file
var gff = GffReader.Read("mydialog.dlg");

// Access root struct
var root = gff.RootStruct;

// Get field by name
var entryList = root.GetField("EntryList");

// Type-safe field access
uint delayEntry = root.GetFieldValue<uint>("DelayEntry", 0);
```

### Reading a KEY/BIF Combination

```csharp
using Radoub.Formats.Key;
using Radoub.Formats.Bif;

// Read KEY index
var key = KeyReader.Read("nwn_base.key");

// Find a resource
var entry = key.FindResource("myresource", ResourceTypes.Dlg);
if (entry != null)
{
    // Get BIF file info
    var bifEntry = key.GetBifForResource(entry);

    // Read BIF and extract resource
    var bif = BifReader.Read(bifEntry.Filename);
    byte[]? data = bif.ExtractVariableResource(entry.VariableTableIndex);
}
```

### Reading a TLK File

```csharp
using Radoub.Formats.Tlk;

var tlk = TlkReader.Read("dialog.tlk");

// Get string by StrRef
string? text = tlk.GetString(123);

// Get full entry (includes sound info)
var entry = tlk.GetEntry(123);
if (entry?.HasSound == true)
{
    string soundRef = entry.SoundResRef;
}
```

### Reading a UTC (Creature) File

```csharp
using Radoub.Formats.Utc;

var utc = UtcReader.Read("nw_bandit001.utc");

// Identity
string name = utc.FirstName.GetDefault();
string tag = utc.Tag;

// Stats
byte strength = utc.Str;
short hp = utc.HitPoints;

// Classes
foreach (var cls in utc.ClassList)
{
    Console.WriteLine($"Class {cls.Class} Level {cls.ClassLevel}");
}

// Equipment
foreach (var item in utc.EquipItemList)
{
    string slot = EquipmentSlots.GetSlotName(item.Slot);
    Console.WriteLine($"{slot}: {item.EquipRes}");
}

// Round-trip
byte[] buffer = UtcWriter.Write(utc);
```

### Reading a UTI (Item) File

```csharp
using Radoub.Formats.Uti;

var uti = UtiReader.Read("nw_wswls001.uti");

// Basic info
string name = uti.LocalizedName.GetDefault();
int baseItem = uti.BaseItem;  // Index into baseitems.2da

// Properties (enchantments)
foreach (var prop in uti.Properties)
{
    Console.WriteLine($"Property {prop.PropertyName} +{prop.CostValue}");
}

// Round-trip
byte[] buffer = UtiWriter.Write(uti);
```

---

## Resource Types

Common resource type constants are defined in `ResourceTypes`:

| Constant | Value | Extension | Description |
|----------|-------|-----------|-------------|
| `Dlg` | 2029 | .dlg | Dialog |
| `Utc` | 2027 | .utc | Creature |
| `Uti` | 2025 | .uti | Item |
| `Jrl` | 2056 | .jrl | Journal |
| `Nss` | 2009 | .nss | Script source |
| `Ncs` | 2010 | .ncs | Compiled script |
| `TwoDA` | 2017 | .2da | Data table |
| `Tlk` | 2018 | .tlk | Talk table |
| `Utm` | 2030 | .utm | Store/Merchant |
| `Bic` | 2042 | .bic | Player Character |
| `Mtr` | 3007 | .mtr | NWN:EE material file (#2496) |

See [ResourceTypes.cs](https://github.com/LordOfMyatar/Radoub/blob/main/Radoub.Formats/Radoub.Formats/Common/ResourceTypes.cs) for full list.

---

## ItemPropertyResolver

Resolves item property names from the 2DA chain (itempropdef.2da → subtype 2DAs → param tables).

**Usage**:
```csharp
using Radoub.Formats.Services;

var resolver = new ItemPropertyResolver(gameDataService);

// Resolve a single property
foreach (var prop in item.Properties)
{
    string display = resolver.Resolve(prop);
    // e.g., "Enhancement Bonus +3", "Damage Bonus: Fire 1d6"
}
```

**2DA Chain**:
1. `itempropdef.2da` - Property definitions (names, subtype 2DA references)
2. `iprp_*.2da` - Subtype tables (e.g., iprp_damagetype.2da, iprp_abilities.2da)
3. Cost/param tables - Value modifiers

**Label Fallback** (#1917): `ResolveSubtype`, `ResolveCostValue`, and `ResolveParamValue` all fall back to the 2DA `Label` column when the TLK `Name` strRef doesn't resolve. This ensures racial subtypes and other entries display readable names even without a TLK file.

---

## GarbageFilterService

Singleton service for filtering garbage/placeholder labels from 2DA display names. User-configurable via `RadoubSettings.GarbageFilters`.

**Pattern types**:
- Plain string = case-insensitive substring match (e.g., `"deleted"` matches `"Deleted_Nunchaku"`)
- `=` prefix = case-insensitive exact match (e.g., `"=User"` matches only `"User"`)

**Defaults**: `"deleted"`, `"=padding"`, `"=User"`, etc. — shipped in `RadoubSettings.GetDefaultGarbageFilters()`.

**Usage**:
```csharp
// Singleton — initialized from RadoubSettings on first access
bool isGarbage = GarbageFilterService.Instance.IsGarbageLabel("Deleted_Nunchaku"); // true

// TlkHelper.IsGarbageLabel() delegates here
bool isGarbage = TlkHelper.IsGarbageLabel("BIORESERVED_DELETED"); // true
```

**Consumers**: `TlkHelper.IsGarbageLabel()`, `ItemViewModelFactory`, `ItemFilterPanel`, `BaseItemTypeService`.

**Configuration**: Edit `~/Radoub/radoub_settings.json` → `GarbageFilters` array. All 6 tools expose **Edit > Edit Settings File...** menu item for direct access.

---

## BaseItemTypeService

Shared service for loading base item types from `baseitems.2da` (#1987). Consolidated from local copies in Fence and Relique into `Radoub.Formats.Services`.

**Usage**:
```csharp
using Radoub.Formats.Services;

var service = new BaseItemTypeService(gameDataService);
var types = service.GetBaseItemTypes();

// Store panel mapping (for Fence UTM integration)
int utmPanel = service.GetStorePanelForBaseItem(baseItemIndex);
```

**`BaseItemTypeInfo` model** (unified for all consumers):

| Property | Type | Purpose |
|----------|------|---------|
| `BaseItemIndex` | `int` | Row index in baseitems.2da |
| `DisplayName` | `string` | TLK-resolved name or formatted label |
| `Label` | `string` | Raw 2DA label |
| `StorePanel` | `int` | 2DA StorePanel column (Fence) |
| `ModelType` | `int` | 0=Simple, 1=Layered, 2=Composite, 3=Armor (Relique) |
| `Stacking` | `int` | Max stack size (1=single, >1=stackable) |
| `ChargesStarting` | `int` | Initial charges (0=none, >0=charge-based) |
| `WeaponWield` | `int` | `baseitems.2da` WeaponWield column. -1 = `****` (default melee handling) |

**Computed properties**: `IsStackable`, `HasCharges`, `HasColorFields`, `HasArmorParts`, `HasModelParts`, `HasMultipleModelParts`, `IsHeldWeapon`

**`IsHeldWeapon`** (PR #2157 #1908): true when `WeaponWield ∈ {-1, 4, 5, 6, 8, 10, 11}` — covers default-melee, polearm, bow, crossbow, two-bladed, sling, and thrown weapons. Used by Relique's `ItemPreviewController` to decide whether to apply the 90° X trophy rotation when previewing the item (held weapons are authored along +Y forward, since in-game they get their orientation from the rhand/lhand bone).

**Fallback**: Hardcoded list of ~60 common base items if 2DA unavailable.

---

## PlaceableAppearanceService

Resolves placeable appearance IDs to model and display names from `placeables.2da` (#2291, Reliquary epic #2289 pre-work). Cascade-aware via `IGameDataService` so CEP/PRC custom rows resolve. Mirrors Quartermaster's creature `AppearanceService` access pattern.

**Usage**:
```csharp
using Radoub.Formats.Services;

IPlaceableAppearanceService svc = new PlaceableAppearanceService(gameDataService);
string? mdl  = svc.GetModelName(64);     // ModelName column, null if padding
string  name = svc.GetDisplayName(64);   // StrRef→TLK, else LABEL, else "Placeable {id}"
var all      = svc.GetAll();             // cached, padding rows skipped
```

**`PlaceableAppearance` record**: `(uint Id, string Label, string ModelName, string DisplayName)`.

**Resolution order for `GetDisplayName`**: `StrRef` column → `GetString(strRef)` (TLK), fall back to `LABEL`, final fallback `"Placeable {id}"`. `GetById` returns null for `****`/empty `LABEL` rows. `GetAll()` is lock-cached (`InvalidateCache()` clears) and WARN-logs per-row parse failures.

**Consumer**: Reliquary's appearance combo (Sprint 5). The model name feeds `ModelPreviewGLControl` directly — see the Sprint 1 spike (Outcome A) for why no MDL-loader factor-out was needed.

---

## UnifiedLogger

Shared logging service for all Radoub tools. Provides session-based organization and privacy protection.

**Features**:
- Session-based log directories (timestamped)
- Log level filtering (ERROR, WARN, INFO, DEBUG, TRACE)
- Privacy-safe path sanitization
- Console + file output
- Session retention cleanup (deferred — see below)

**Usage**:
```csharp
using Radoub.Formats.Logging;

// Configure once, in Program.Main before the UI starts
UnifiedLogger.SetAppName("Quartermaster");
UnifiedLogger.Configure(new LoggerConfig
{
    AppName = "Quartermaster",
    LogLevel = LogLevel.INFO,
    RetainSessions = 10
});

// Log messages
UnifiedLogger.LogApplication(LogLevel.INFO, "Starting application");
UnifiedLogger.LogApplication(LogLevel.ERROR, "Failed to load file", ex);
```

**Log Location**: `~/Radoub/[AppName]/Logs/Session_[timestamp]/`

### Session retention (#2647)

`Configure` does **not** sweep old sessions — it runs in `Program.Main` before Avalonia starts, so a recursive session-tree delete there blocks first paint. Tools invoke cleanup after the window opens via `Radoub.UI`'s `StartupCleanupCoordinator`.

`CleanupOldSessions(retainSessionCount, baseDirectory?, protectedSessionDirectory?)`:

- `retainSessionCount` is a **total** including the live session, so it keeps meaning "sessions kept on disk".
- The live session is never deleted. It is open for appending, and the sweep now runs concurrently with active logging rather than before it. `protectedSessionDirectory` defaults to the live session; protection is **not** keyed off `baseDirectory`, so naming the real log root explicitly cannot silently disarm the guard.
- Pass the `UnifiedLogger.NoProtectedSession` sentinel to sweep a root that holds no live session (tests).

**Log-level conventions**:
- `ERROR` / `WARN`: always emitted
- `INFO`: high-level lifecycle (session start, file open/save, service init)
- `DEBUG`: once-per-operation summaries (one entry per file parsed, palette aggregated, etc.)
- `TRACE`: per-node, per-mesh, per-pointer hot-loop diagnostics — off by default

**MDL parser logging** (#2142): per-node and per-mesh diagnostics in `MdlBinaryReader.NodeParsing`, `MdlBinaryReader.MeshParsing`, `MdlBinaryReader.DataReading`, `MdlBinaryReader.PointerHelpers`, `MdlBinaryReader2`, and `MdlAsciiReader` use `LogLevel.TRACE` rather than `DEBUG`. A creature-browser session at DEBUG was generating ~165k log lines and visibly slowing app startup. Set log level to TRACE only when actively debugging MDL parse paths.

---

## Search Engine (Marlinspike)

Module-wide search across Aurora Engine GFF file types. Part of Epic #42.

### Architecture

```
SearchProviderFactory
├── DlgSearchProvider          # Dialog tree search (entries, replies, links, starting list)
├── UtcSearchProvider          # Creature/BIC search (names, scripts, VarTable)
├── UtiSearchProvider          # Item blueprint search (names, descriptions, tag)
├── UtmSearchProvider          # Store/merchant search (name, scripts, VarTable)
├── JrlSearchProvider          # Journal search (categories + entries, hierarchical location)
├── AreSearchProvider          # Area search (name, tag, resref, comments, event scripts)
├── GitSearchProvider          # Placed instances (8 lists, raw GFF, all instance types)
└── GenericGffSearchProvider   # Fallback: walks any GFF tree

SearchProviderBase (shared)
├── ReplaceInString()          # Plain string replacement (+ CaseStyle preserve, #2180)
├── ReplaceResRef()            # ResRef replacement (16-char limit)
├── ReplaceStringField()       # CExoString field replacement
├── ReplaceLocStringField()    # CExoLocString field replacement
└── SortReverseOffset()        # Process matches bottom-up to preserve offsets

CaseStyle                       # Pure: Detect/Apply case style for case-preserving replace (#2180)

SearchFieldRegistry
├── DLG fields (Text, Speaker, Scripts, Params, Sound, Quest, Comment)
├── UTC/BIC fields (Names, Tag, Scripts, Variables, 13 event scripts)
├── UTI fields (Name, Description, DescIdentified, Tag, TemplateResRef, Comment)
├── UTM fields (Name, Tag, ResRef, Scripts, Variables)
├── JRL fields (Category Name/Tag, Entry Text, Comment)
├── ARE fields (Name, Tag, ResRef, Comments, OnEnter/OnExit/OnHeartbeat/OnUserDefined scripts)
├── GIT fields (Tag, Name, TemplateResRef, Variables)
└── IFO fields (Module Name/Description, Tag)
```

**Location models**: Each provider uses type-specific location objects:
- `DlgMatchLocation` — node type, index, IsOnLink, DisplayPath
- `JrlMatchLocation` — category index, entry ID, DisplayPath
- `GitMatchLocation` — instance type, index, tag, DisplayPath
- ARE/UTC/UTI/UTM — field name string as location

### Usage

```csharp
using Radoub.Formats.Search;

// Search criteria
var criteria = new SearchCriteria
{
    Pattern = "Louis Romain",
    CaseSensitive = false,
    WholeWord = false,
    FieldTypeFilter = new[] { SearchFieldType.LocString }  // text only
};

// Search a single file
var factory = SearchProviderFactory.CreateDefault();
var provider = factory.GetProvider(ResourceTypes.Dlg);
var gff = GffReader.Read("mydialog.dlg");
var matches = provider.Search(gff, criteria);

// Each match has location context
foreach (var match in matches)
{
    var loc = match.Location as DlgMatchLocation;
    Console.WriteLine($"{loc.DisplayPath}: {match.MatchedText}");
    // "Entry #3: Louis Romain"
}
```

### Search Field Types

| Type | Behavior |
|------|----------|
| `LocString` | Searches all language variants in CExoLocString |
| `Text` | Plain CExoString search |
| `ResRef` | CResRef search (max 16 chars, warn on replace overflow) |
| `Tag` | Case-insensitive by default |
| `Script` | Script reference search |
| `ScriptParam` | Key/value pair search |
| `Variable` | VarTable name + string value search |

### Replace

All 8 providers (DLG, UTC, UTI, UTM, JRL, ARE, GIT, GenericGFF) implement `Replace()` via shared helpers in `SearchProviderBase`.

**Models**: `ReplaceOperation` (pattern, replacement, criteria) and `ReplaceResult` (success, modified GFF, changes made).

**Shared helpers**:
- `ReplaceInString()` — plain string replacement; single write chokepoint for case preservation (see below)
- `ReplaceResRef()` — ResRef replacement with 16-char overflow warning (funnels through `ReplaceInString`)
- `ReplaceStringField()` / `ReplaceLocStringField()` — GFF field-level replacement
- `SortReverseOffset()` — process matches bottom-up to preserve string offsets

**ResRef exclusion**: ResRef fields are marked `IsReplaceable = false`. Replacing a ResRef requires renaming the underlying file, which is tracked separately (#1926).

**Case preservation (#2180)**: `CaseStyle` (`Search/CaseStyle.cs`) is a pure helper — `Detect(matched) → {AllUpper, AllLower, TitleCase, Mixed}`, `Apply(kind, replacement)`. When `ReplaceOperation.PreserveCase` is true, `ReplaceInString` applies `CaseStyle.Apply(Detect(MatchedText), ReplacementText)` so the replacement adopts each match's case (`louis`/`Louis`/`LOUIS` → `lewie`/`Lewie`/`LEWIE`). Gated off for `FieldType == SearchFieldType.ResRef` (ResRefs stay lowercase). Mixed/ambiguous → verbatim. Model default false; consumers opt in.

### Phased Delivery

| Phase | Status | Content |
|-------|--------|---------|
| 0 | Done | Search engine foundation (models, registry, DLG + generic providers) |
| 1 | Done | Parley integration (ModuleSearchService, Ctrl+F, Ctrl+Shift+F module search) |
| 2 | Done | Multi-type providers (UTC, UTI, UTM, JRL, ARE, GIT) |
| 3 | Done | Replace engine (all 8 providers), shared helpers, ResRef exclusion |

---

## Error Handling

All readers throw `InvalidDataException` for malformed files with descriptive messages:

```csharp
try
{
    var gff = GffReader.Read("corrupt.dlg");
}
catch (InvalidDataException ex)
{
    // ex.Message: "Invalid struct index: 999 >= 50"
    // ex.Message: "Unsupported GFF version: 'V4.0', expected 'V3.2'"
}
```

---

## Implementation Notes

### Reference Implementation

Radoub.Formats follows patterns from [neverwinter.nim](https://github.com/niv/neverwinter.nim):

- Edge case handling for malformed files
- Legacy character artifact cleanup (0xC0 bytes in TLK)
- Windows-1252 encoding fallback for non-UTF8 strings
- Validation of offsets and counts before access

### Character Encoding

- **GFF strings**: UTF-8 with Windows-1252 fallback
- **TLK strings**: Windows-1252 (legacy NWN default)
- **ResRefs**: ASCII, max 16 characters
- **Labels**: ASCII, max 16 characters

### Thread Safety

Readers are stateless static methods - thread safe. File objects are not thread-safe for modification but can be read concurrently.

### Atomic File Writes (#2256)

`Radoub.Formats.Common.AtomicFile.Replace(source, destination, backupPath?)` is the shared cross-OS helper for the write-temp-then-swap pattern. Callers write the new content to a temp file *on the same volume as the destination* (e.g. `dest + ".tmp"`), then call the helper to swap it into place.

```csharp
var tmp = path + ".tmp";
UtmWriter.Write(store, tmp);
AtomicFile.Replace(tmp, path, backupPath: path + ".bak");
```

- Performs a single `File.Move(source, dest, overwrite: true)` — maps to `MoveFileEx` (Windows/NTFS) and `rename(2)` (Linux/macOS), atomic on the same volume on every OS. The original survives in place until the rename completes, so there is no window where the destination is missing.
- Deliberately **not** `File.Replace`: on .NET-for-Unix it has weaker/edge-case behavior (throws if the destination is absent, cross-device quirks). `File.Move(overwrite:true)` behaves uniformly.
- Optional `backupPath` copies the prior destination contents before the swap (best-effort; a backup failure is logged but does not abort the replace). No backup is made when the destination did not already exist.
- Throws `FileNotFoundException` if the source is missing, `ArgumentException` on null/empty paths.

Used by `ErfWriter.UpdateResource` (`.mod`/`.hak` resource updates) and Fence's UTM save. Replaced the prior inline Delete-then-Move logic that could lose the original file on a mid-save failure.

### Module Working Directory (#2355)

`Radoub.Formats.Common.PathHelper.FindWorkingDirectoryWithFallbacks(modulePath, requireModuleIfo = false)` resolves a module's unpacked working directory. For a `.mod` file it checks, in priority order, a sibling directory named after the module, then `temp0`, then `temp1`; for an existing directory it returns it directly; otherwise null. With `requireModuleIfo: true` a candidate only matches if it contains `module.ifo` (case-insensitive via `FileExistsInDirectory`).

Consolidated from four near-identical per-tool copies in the script-browser contexts (Quartermaster, Fence, Reliquary, Parley). Trebuchet's `ModulePathHelper.FindWorkingDirectoryWithFallbacks` now delegates here. Parley calls it with `requireModuleIfo: true` to keep its stricter check; the other tools use the default loose behavior.

---

## Testing

```bash
cd Radoub.Formats
dotnet test
```

Tests cover:
- Header parsing and validation
- Field type handling (all 16 GFF types)
- Edge cases (empty files, max values)
- Round-trip for GFF/JRL/UTC/UTI/UTM/BIC/IFO write support
- Resource resolution order
- VarTableHelper read/write (48 tests)
- GameDataService caching and resolution
- Search engine: 163+ tests (criteria, registry, 8 providers with search + replace: DLG, UTC, UTI, UTM, JRL, ARE, GIT + generic)
- BaseItemTypeService: 2DA loading, TLK resolution, garbage filtering, store panel mapping, hardcoded fallback (#1987)

### Singleton Test Wiring (#2051)

`RadoubSettings` is a process-global singleton bound to the `RADOUB_SETTINGS_DIR` environment variable. Test classes that mutate the singleton join `[Collection("RadoubSettings")]`, which carries `ICollectionFixture<RadoubSettingsFixture>`. The fixture owns the per-collection lifecycle: temp directory creation, env var binding, singleton reset on construction, and guaranteed env-var clear + directory delete on disposal.

`Radoub.Formats.Tests/AssemblyInfo.cs` forces serial execution across the whole assembly so any future test class that transitively touches `RadoubSettings.Instance` (auto-detect on first call) cannot race against the collection.

---

## For Developers

See format-specific pages for binary layout details:
- [GFF Format](Radoub-Formats-GFF)
- [KEY Format](Radoub-Formats-KEY)
- [BIF Format](Radoub-Formats-BIF)
- [ERF Format](Radoub-Formats-ERF)
- [TLK Format](Radoub-Formats-TLK)
- [2DA Format](Radoub-Formats-2DA)

---

*Page freshness: 2026-07-20* <!-- updated by PR #2673 (#2647): UnifiedLogger.Configure no longer calls CleanupOldSessions � it runs in Program.Main before Avalonia starts, so the recursive session-tree delete blocked first paint; cleanup moved to Radoub.UI StartupCleanupCoordinator invoked from each tool Opened handler. CleanupOldSessions gained optional baseDirectory + protectedSessionDirectory: the live session is never deleted (sweep is now concurrent with active logging, not sequential-before-it) and CONSUMES a retention slot so retainSessionCount keeps meaning total-on-disk (a first cut excluded it, silently making the setting N+1). Protection is deliberately NOT keyed off baseDirectory � passing the real log root explicitly must not disarm the guard; opt out via the NoProtectedSession sentinel. Also corrected pre-existing drift on this page: the API is Configure/RetainSessions not Initialize/MaxSessionsToKeep, and logs live at ~/Radoub/[AppName]/Logs/ not ~/[AppName]/Logs/. | prior: PR #2554 (#2544 MdlBinaryReader.TypeParsing.ParseEmitterNode now decodes the EmitterFlags bitfield (0x144) into discrete bools — P2P/P2PSel(→P2PBezier)/AffectedByWind/Bounce/Random/Inherit/InheritLocal/IsSplat/InheritPart, rollnw EmitterFlag bit constants — and stringifies the spawnType uint (0x84); previously the binary path dropped these while ASCII populated them, so the same emitter yielded different MdlEmitterNode state on the two paths. IsTinted 0x0008 / InheritVel 0x0080 stay UI-compiler-consumed) + PR #2157 (BaseItemTypeService.WeaponWield/IsHeldWeapon) + PR #2222 (RadoubSettings singleton test wiring for #2051) + PR #2306 (AtomicFile.Replace shared helper #2256) + PR #2328 (#2291 PlaceableAppearanceService — placeables.2da model/display name, StrRef→TLK with LABEL fallback) + PR #2454 (#2180 CaseStyle case-preserving content replace at SearchProviderBase.ReplaceInString chokepoint, ReplaceOperation.PreserveCase, ResRef-gated) + PR #2474 (#2280 ItpReader/PaletteCategoryNode preserve categories nested under categories — Children collection + FlattenCategories/GameDataService.ExtractCategories recursion; #2301 new ItpWriter round-trips ITP, guards empty-ResRef blueprint + unknown node subtype; format-layer M1 of ITP palette editor, M2 #2476 / M3 #2477) + PR #2499 (#2496 new Mtr/ reader: MtrFile/MtrReader parse NWN:EE .mtr ASCII — texture0=diffuse, renderhint, params; ResourceTypes.Mtr=3007; MDL materialname now parsed — binary captures trimesh texture3 slot per rollnw, ASCII gains materialname case. Foundation for #2482 white-model fix C/D) -->
