# IGameDataService API reference

Core game-data access for the Radoub toolset — cached 2DA tables, TLK strings, game resources, soundsets, and palettes.

---

## Table of Contents

- [Overview](#overview)
- [Resource Resolution Chain](#resource-resolution-chain)
- [2DA Access](#2da-access)
- [Game Rules](#game-rules)
- [TLK String Resolution](#tlk-string-resolution)
- [Resource Access](#resource-access)
- [Soundset Access](#soundset-access)
- [Palette Access](#palette-access)
- [Configuration](#configuration)
- [Supporting Types](#supporting-types)

---

## Overview

`IGameDataService` lives in `Radoub.Formats.Services` and is implemented by `GameDataService`. It wraps `GameResourceResolver` with caching and convenience methods.

**Package:** `Radoub.Formats`

**Lifetime:** singleton per tool. Implements `IDisposable` — dispose when done.

**Construction:**

```csharp
// Auto-configured from RadoubSettings
using var service = new GameDataService();

// Explicit configuration
var config = new GameResourceConfig { GameDataPath = @"C:\Games\NWN\data" };
using var service = new GameDataService(config);
```

---

## Resource resolution chain

Every resource lookup follows NWN's standard priority:

```
1. Override folder (loose files)     ← Highest priority
2. HAK files (in configured order)
3. Module resources
4. Base game BIF files (via KEY)     ← Lowest priority
```

```mermaid
flowchart TB
    Request[Find Resource] --> Override
    Override{Override Folder} -->|Found| Return[Return Data]
    Override -->|Not Found| HAK
    HAK{HAK Files} -->|Found| Return
    HAK -->|Not Found| Module
    Module{Module Resources} -->|Found| Return
    Module -->|Not Found| BIF
    BIF{BIF via KEY} -->|Found| Return
    BIF -->|Not Found| Null[Return null]
```

---

## 2DA access

2DA files cache on first load (including a negative cache for missing files).

### Get2DA

```csharp
TwoDAFile? Get2DA(string name)
```

Gets a 2DA file by name (without extension). Returns the cached instance on subsequent calls.

```csharp
TwoDAFile? baseItems = service.Get2DA("baseitems");
TwoDAFile? races = service.Get2DA("racialtypes");
```

### Get2DAValue

```csharp
string? Get2DAValue(string twoDAName, int rowIndex, string columnName)
```

Convenience method for a single cell value. Combines `Get2DA()` with a row/column lookup.

```csharp
string? raceName = service.Get2DAValue("racialtypes", 0, "Label");  // "Human"
string? baseAC = service.Get2DAValue("baseitems", 12, "BaseAC");
```

### Has2DA

```csharp
bool Has2DA(string name)
```

Checks whether a 2DA file exists in the resolution chain.

### ClearCache

```csharp
void ClearCache()
```

Clears every cached 2DA file. Call it after resource paths change (e.g., a module switch).

---

## Game rules

Default-interface methods (added #2481) that source NWN game mechanics from 2DA so callers do not bake stock-game constants into their logic. Each builds on the 2DA primitives above and falls back to the stock-NWN value when the backing table is unavailable, so a caller always gets a usable answer. `GameDataService` inherits the default implementations; an implementation may override them for caching or custom rulesets.

### GetXpForLevel

```csharp
uint GetXpForLevel(int level)
```

Minimum experience required to be a given total character level, read from `exptable.2da` (row = `level - 1`, column `XP`). Falls back to the stock formula `(N-1)*N/2*1000` when the table or cell is missing.

### GetClassHitDie

```csharp
int GetClassHitDie(int classId)
```

Hit die size (e.g. 8 for d8) for a class, from `classes.2da` column `HitDie` at the class row. Returns 0 when the table or cell is unavailable (callers treat 0 as "average/unrolled").

### GetSkillCount

```csharp
int GetSkillCount()
```

Number of skills in `skills.2da` (custom content such as PRC adds rows past the stock 28). Falls back to 28 when the table is unavailable.

### GetEpicLevelThreshold

```csharp
int GetEpicLevelThreshold()
```

Lowest character level considered epic. Fixed at 21 in stock NWN; exposed as an accessor so custom rulesets can override it.

**Consumer:** `BicFile.FromUtcFile(utc, gameData)` uses all four to populate `LvlStatList` (per-level hit die, skill-list length, epic flag) and `Experience` from 2DA instead of hardcoded stock values. Passing no service keeps the stock defaults and logs a one-time warning.

---

## TLK string resolution

### GetString (uint)

```csharp
string? GetString(uint strRef)
```

Resolves a TLK string reference to text. Routes to the custom TLK automatically for StrRefs ≥ `16777216` (`0x01000000`).

```csharp
string? text = service.GetString(12345);        // Base TLK
string? custom = service.GetString(16777300);    // Custom TLK (offset applied)
```

### GetString (string)

```csharp
string? GetString(string? strRefStr)
```

Resolves from a string value. Returns `null` for `"****"` and other non-numeric input.

```csharp
string? text = service.GetString("12345");   // Resolves
string? none = service.GetString("****");    // Returns null
string? bad = service.GetString("abc");      // Returns null
```

### HasCustomTlk

```csharp
bool HasCustomTlk { get; }
```

Whether a custom TLK is currently loaded.

### SetCustomTlk

```csharp
void SetCustomTlk(string? path)
```

Sets the custom TLK file path for module-specific strings. Pass `null` to clear.

```csharp
service.SetCustomTlk(@"C:\NWN\modules\mymod\customtlk.tlk");
```

---

## Resource access

### FindResource

```csharp
byte[]? FindResource(string resRef, ushort resourceType)
```

Finds a resource by ResRef and type ID. Returns raw bytes or `null`.

```csharp
byte[]? dlgData = service.FindResource("conv001", ResourceTypes.Dlg);
byte[]? utcData = service.FindResource("goblin01", ResourceTypes.Utc);
```

### FindBaseResource

```csharp
byte[]? FindBaseResource(string resRef, ushort resourceType)
```

Finds a resource in Override and BIF only, skipping HAK files. Use it when the resource must come from the base game regardless of HAK overrides (e.g., standard race skeletons that CEP HAKs may replace with incompatible versions).

```csharp
byte[]? skelData = service.FindBaseResource("c_human", ResourceTypes.Mdl);
```

### FindResourceWithSource

```csharp
ResourceResult? FindResourceWithSource(string resRef, ushort resourceType)
```

Finds a resource and returns source information showing which layer in the resolution chain (Override, HAK, Module, or BIF) provided the data. Use it when callers need to display or log where a resource came from.

```csharp
var result = service.FindResourceWithSource("goblin01", ResourceTypes.Utc);
if (result != null)
    Console.WriteLine($"Loaded from {result.Source}");
```

Defined in `Radoub.Formats.Resolver.ResourceResult`.

### ListResources

```csharp
IEnumerable<GameResourceInfo> ListResources(ushort resourceType)
```

Lists every resource of the given type across all sources.

```csharp
var allDialogs = service.ListResources(ResourceTypes.Dlg);
foreach (var info in allDialogs)
    Console.WriteLine($"{info.ResRef} from {info.Source}");
```

---

## Soundset access

### GetSoundset

```csharp
SsfFile? GetSoundset(int soundsetId)
```

Gets a soundset by its row index in `soundset.2da`. Returns the parsed SSF file.

### GetSoundsetByResRef

```csharp
SsfFile? GetSoundsetByResRef(string resRef)
```

Gets a soundset by ResRef (without the `.ssf` extension).

### GetSoundsetResRef

```csharp
string? GetSoundsetResRef(int soundsetId)
```

Gets the ResRef for a soundset from `soundset.2da`.

```csharp
string? resRef = service.GetSoundsetResRef(42);  // e.g., "vs_fhuman_1"
SsfFile? ssf = service.GetSoundsetByResRef(resRef!);
```

---

## Palette access

### GetPaletteCategories

```csharp
IEnumerable<PaletteCategory> GetPaletteCategories(ushort resourceType)
```

Gets palette categories from skeleton ITP files (e.g., `creaturepal.itp` for UTC type `2027`).

```csharp
var categories = service.GetPaletteCategories(2027);  // UTC palette
foreach (var cat in categories)
    Console.WriteLine($"[{cat.Id}] {cat.FullPath}");
```

### GetPaletteCategoryName

```csharp
string? GetPaletteCategoryName(ushort resourceType, byte categoryId)
```

Gets a category name by ID (matches the `PaletteID` field in blueprints).

```csharp
string? name = service.GetPaletteCategoryName(2027, 5);  // e.g., "Animals"
```

---

## Configuration

### IsConfigured

```csharp
bool IsConfigured { get; }
```

Whether the service has valid game paths configured. Check before calling other methods.

### ReloadConfiguration

```csharp
void ReloadConfiguration()
```

Reloads configuration from `RadoubSettings`. Call after the user changes game paths. Clears every cache.

### ConfigureModuleHaks

```csharp
void ConfigureModuleHaks(string moduleDirectory)
```

Enables module-aware HAK scanning by reading the module's IFO HakList. Only HAK files referenced by the module load into the resolver, avoiding the penalty of scanning every HAK on disk (80+ files, 15+ seconds). Clears every cache (2DA, SSF, palette) because resolution order changes.

```csharp
service.ConfigureModuleHaks(@"C:\NWN\modules\MyModule");
```

---

## Supporting types

### GameResourceInfo

```csharp
public class GameResourceInfo
{
    public required string ResRef { get; init; }
    public required ushort ResourceType { get; init; }
    public required GameResourceSource Source { get; init; }
    public string? SourcePath { get; init; }
}
```

### GameResourceSource

```csharp
public enum GameResourceSource
{
    Override,   // Override folder (highest priority)
    Hak,        // HAK file
    Module,     // Module resource
    Bif         // Base game BIF file (lowest priority)
}
```

### PaletteCategory

```csharp
public class PaletteCategory
{
    public byte Id { get; init; }
    public required string Name { get; init; }
    public string? ParentPath { get; init; }
    public string FullPath => string.IsNullOrEmpty(ParentPath)
        ? Name : $"{ParentPath}/{Name}";
}
```

---

## See also

- [Radoub-Formats](Radoub-Formats) — format library overview
- [Game-Data-Integration-Guide](Game-Data-Integration-Guide) — bootstrap and integration patterns
- [Radoub-UI-Developer](Radoub-UI-Developer) — shared UI components using `IGameDataService`

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2026-06-25* <!-- updated by PR #2600 (#2481): added Game rules section — GetXpForLevel/GetClassHitDie/GetSkillCount/GetEpicLevelThreshold default-interface methods sourcing NWN rules from 2DA with stock fallbacks; consumed by BicFile.FromUtcFile -->

