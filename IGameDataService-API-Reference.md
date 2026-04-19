# IGameDataService API Reference

Core game data access for the Radoub toolset. Provides cached access to 2DA tables, TLK strings, game resources, soundsets, and palettes.

---

## Table of Contents

- [Overview](#overview)
- [Resource Resolution Chain](#resource-resolution-chain)
- [2DA Access](#2da-access)
- [TLK String Resolution](#tlk-string-resolution)
- [Resource Access](#resource-access)
- [Soundset Access](#soundset-access)
- [Palette Access](#palette-access)
- [Configuration](#configuration)
- [Supporting Types](#supporting-types)

---

## Overview

`IGameDataService` is defined in `Radoub.Formats.Services` and implemented by `GameDataService`. It wraps `GameResourceResolver` with caching and convenience methods.

**Package**: `Radoub.Formats`

**Lifetime**: Singleton per tool. Implements `IDisposable` - dispose when done.

**Construction**:

```csharp
// Auto-configured from RadoubSettings
using var service = new GameDataService();

// Explicit configuration
var config = new GameResourceConfig { GameDataPath = @"C:\Games\NWN\data" };
using var service = new GameDataService(config);
```

---

## Resource Resolution Chain

All resource lookups follow NWN's standard priority:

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

## 2DA Access

2DA files are cached on first load (including negative cache for missing files).

### Get2DA

```csharp
TwoDAFile? Get2DA(string name)
```

Get a 2DA file by name (without extension). Returns cached instance on subsequent calls.

```csharp
TwoDAFile? baseItems = service.Get2DA("baseitems");
TwoDAFile? races = service.Get2DA("racialtypes");
```

### Get2DAValue

```csharp
string? Get2DAValue(string twoDAName, int rowIndex, string columnName)
```

Convenience method to get a single cell value. Combines `Get2DA()` + row/column lookup.

```csharp
string? raceName = service.Get2DAValue("racialtypes", 0, "Label");  // "Human"
string? baseAC = service.Get2DAValue("baseitems", 12, "BaseAC");
```

### Has2DA

```csharp
bool Has2DA(string name)
```

Check if a 2DA file exists in the resolution chain.

### ClearCache

```csharp
void ClearCache()
```

Clear all cached 2DA files. Call after resource paths change (e.g., module switch).

---

## TLK String Resolution

### GetString (uint)

```csharp
string? GetString(uint strRef)
```

Resolve a TLK string reference to text. Automatically routes to custom TLK for StrRef >= 16777216 (0x01000000).

```csharp
string? text = service.GetString(12345);        // Base TLK
string? custom = service.GetString(16777300);    // Custom TLK (offset applied)
```

### GetString (string)

```csharp
string? GetString(string? strRefStr)
```

Resolve from a string value. Handles `"****"` and invalid values gracefully (returns null).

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

Set the custom TLK file path for module-specific strings. Pass `null` to clear.

```csharp
service.SetCustomTlk(@"C:\NWN\modules\mymod\customtlk.tlk");
```

---

## Resource Access

### FindResource

```csharp
byte[]? FindResource(string resRef, ushort resourceType)
```

Find a resource by ResRef and type ID. Returns raw bytes or null.

```csharp
byte[]? dlgData = service.FindResource("conv001", ResourceTypes.Dlg);
byte[]? utcData = service.FindResource("goblin01", ResourceTypes.Utc);
```

### FindBaseResource

```csharp
byte[]? FindBaseResource(string resRef, ushort resourceType)
```

Find a resource in Override and BIF only, skipping HAK files. Use for resources that must come from the base game regardless of HAK overrides (e.g., standard race skeletons that CEP HAKs may replace with incompatible versions).

```csharp
byte[]? skelData = service.FindBaseResource("c_human", ResourceTypes.Mdl);
```

### FindResourceWithSource

```csharp
ResourceResult? FindResourceWithSource(string resRef, ushort resourceType)
```

Find a resource and return source information indicating which layer in the resolution chain (Override, HAK, Module, BIF) provided the data. Use when callers need to display or log where a resource came from.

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

List all resources of a specific type across all sources.

```csharp
var allDialogs = service.ListResources(ResourceTypes.Dlg);
foreach (var info in allDialogs)
    Console.WriteLine($"{info.ResRef} from {info.Source}");
```

---

## Soundset Access

### GetSoundset

```csharp
SsfFile? GetSoundset(int soundsetId)
```

Get a soundset by its row index in `soundset.2da`. Returns parsed SSF file.

### GetSoundsetByResRef

```csharp
SsfFile? GetSoundsetByResRef(string resRef)
```

Get a soundset directly by its ResRef (without `.ssf` extension).

### GetSoundsetResRef

```csharp
string? GetSoundsetResRef(int soundsetId)
```

Get the ResRef string for a soundset from `soundset.2da`.

```csharp
string? resRef = service.GetSoundsetResRef(42);  // e.g., "vs_fhuman_1"
SsfFile? ssf = service.GetSoundsetByResRef(resRef!);
```

---

## Palette Access

### GetPaletteCategories

```csharp
IEnumerable<PaletteCategory> GetPaletteCategories(ushort resourceType)
```

Get palette categories from skeleton ITP files (e.g., `creaturepal.itp` for UTC type 2027).

```csharp
var categories = service.GetPaletteCategories(2027);  // UTC palette
foreach (var cat in categories)
    Console.WriteLine($"[{cat.Id}] {cat.FullPath}");
```

### GetPaletteCategoryName

```csharp
string? GetPaletteCategoryName(ushort resourceType, byte categoryId)
```

Get a category name by its ID (matches `PaletteID` field in blueprints).

```csharp
string? name = service.GetPaletteCategoryName(2027, 5);  // e.g., "Animals"
```

---

## Configuration

### IsConfigured

```csharp
bool IsConfigured { get; }
```

Whether the service has valid game paths configured. Check before making calls.

### ReloadConfiguration

```csharp
void ReloadConfiguration()
```

Reload configuration from `RadoubSettings`. Call after the user changes game paths in settings. Clears all caches.

### ConfigureModuleHaks

```csharp
void ConfigureModuleHaks(string moduleDirectory)
```

Configure module-aware HAK scanning by reading the module's IFO HakList. Only HAK files referenced by the module will be loaded into the resolver, avoiding the performance penalty of scanning all HAK files (80+ files, 15+ seconds). Clears all caches (2DA, SSF, palette) since resource resolution order changes.

```csharp
service.ConfigureModuleHaks(@"C:\NWN\modules\MyModule");
```

---

## Supporting Types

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

## See Also

- [Radoub-Formats](Radoub-Formats) - Format library overview
- [Game-Data-Integration-Guide](Game-Data-Integration-Guide) - Bootstrap and integration patterns
- [Radoub-UI-Developer](Radoub-UI-Developer) - Shared UI components using IGameDataService

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2026-04-18*
