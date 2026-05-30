# KEY Format

KEY files index resources stored in BIF archives.

---

## Overview

KEY files act as a master index for game resources. They map resource names (ResRefs) and types to locations within BIF archive files. A single KEY file typically references multiple BIF files containing thousands of resources.

**Common Files**: `nwn_base.key`, `xp1.key`, `xp2.key`

---

## Binary layout

### Header (64 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | char[4] | FileType ("KEY ") |
| 4 | 4 | char[4] | Version ("V1  ") |
| 8 | 4 | uint32 | BifCount |
| 12 | 4 | uint32 | KeyCount (resource entries) |
| 16 | 4 | uint32 | FileTableOffset |
| 20 | 4 | uint32 | KeyTableOffset |
| 24 | 4 | uint32 | BuildYear (since 1900) |
| 28 | 4 | uint32 | BuildDay (day of year) |
| 32 | 32 | byte[32] | Reserved |

### BIF file table

Each entry is 12 bytes:

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | uint32 | FileSize |
| 4 | 4 | uint32 | FilenameOffset |
| 8 | 2 | uint16 | FilenameLength |
| 10 | 2 | uint16 | Drives (typically 1) |

Filenames are stored in a string table immediately following BIF entries.

### Key (resource) table

Each entry is 22 bytes:

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 16 | char[16] | ResRef (null-padded) |
| 16 | 2 | uint16 | ResourceType |
| 18 | 4 | uint32 | ResId |

**ResId encoding**:
- Top 12 bits — BIF index
- Bottom 20 bits — Variable table index within BIF

```
ResId = (BifIndex << 20) | VariableTableIndex
```

---

## Resource resolution flow

```mermaid
flowchart TB
    Start[Find Resource] --> FindKey[Search KEY for ResRef + Type]
    FindKey --> Extract[Extract BIF index and variable index]
    Extract --> GetBif[Look up BIF filename]
    GetBif --> OpenBif[Open BIF file]
    OpenBif --> ReadVar[Read variable resource at index]
    ReadVar --> Return[Return resource data]
```

---

## Usage in Radoub.Formats

```csharp
using Radoub.Formats.Key;
using Radoub.Formats.Bif;
using Radoub.Formats.Common;

// Read KEY index
var key = KeyReader.Read(@"C:\Games\NWN\data\nwn_base.key");

Console.WriteLine($"BIF files: {key.BifEntries.Count}");
Console.WriteLine($"Resources: {key.ResourceEntries.Count}");

// Find a specific resource
var entry = key.FindResource("nw_it_sparscr001", ResourceTypes.Uti);

if (entry != null)
{
    // Get BIF file info
    var bifEntry = key.GetBifForResource(entry);
    Console.WriteLine($"Found in: {bifEntry.Filename}");
    Console.WriteLine($"BIF index: {entry.BifIndex}");
    Console.WriteLine($"Variable index: {entry.VariableTableIndex}");

    // Extract the resource
    var bif = BifReader.Read(bifEntry.Filename);
    byte[]? data = bif.ExtractVariableResource(entry.VariableTableIndex);
}

// List all resources of a type
foreach (var res in key.GetResourcesByType(ResourceTypes.Dlg))
{
    Console.WriteLine($"{res.ResRef}.dlg");
}
```

---

## BIF path resolution

BIF filenames in KEY files use backslash paths relative to the game installation:

```
data\nwn_base.bif
data\xp1.bif
```

Radoub.Formats normalizes these to the platform separator and resolves relative to the configured game data path.

---

## Implementation notes

### Case sensitivity

- ResRefs are case-insensitive (compared using `OrdinalIgnoreCase`)
- BIF paths are normalized to platform separators

### Resource counts

Typical NWN installations:
- `nwn_base.key`: ~60,000+ resources
- Expansion keys add additional resources

### Thread safety

`KeyReader.Read()` is thread-safe. `KeyFile` can be read concurrently but is not safe for concurrent modification.

### Hardening (PR #2266, issue #2244)

- `ReadBifEntries` and `ReadKeyEntries` validate the base table offset against `int.MaxValue` and compute per-entry offsets in `long` before casting to `int`, matching the `ErfReader.ReadResources` pattern. A header claiming a near-uint-max table offset previously cast to a negative `int` that passed the bounds check, then threw `ArgumentOutOfRangeException` deep in `BitConverter` instead of a diagnosable `InvalidDataException`.
- `FilenameOffset` lookup in the BIF filename table is bounded by `long`-promoted arithmetic so a malicious filename offset cannot wrap.

---

*Page freshness: 2026-05-26*
