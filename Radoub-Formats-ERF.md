# ERF Format

ERF files are self-contained resource archives used for modules, HAK packs, and save games.

---

## Overview

ERF (Encapsulated Resource File) is a simpler archive format than KEY/BIF. Unlike BIF files which require a KEY index, ERF files contain their own resource directory. Different file types use the same format with different signatures.

**Variants**:
- `.erf` — Generic ERF
- `.hak` — HAK pack (custom content)
- `.mod` — Module file
- `.sav` — Save game
- `.nwm` — NWN module

---

## Binary layout

### Header (160 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | char[4] | FileType ("ERF ", "HAK ", "MOD ", "SAV ", "NWM ") |
| 4 | 4 | char[4] | Version ("V1.0") |
| 8 | 4 | uint32 | LanguageCount |
| 12 | 4 | uint32 | LocalizedStringSize |
| 16 | 4 | uint32 | EntryCount |
| 20 | 4 | uint32 | OffsetToLocalizedString |
| 24 | 4 | uint32 | OffsetToKeyList |
| 28 | 4 | uint32 | OffsetToResourceList |
| 32 | 4 | uint32 | BuildYear (since 1900) |
| 36 | 4 | uint32 | BuildDay (day of year) |
| 40 | 4 | uint32 | DescriptionStrRef |
| 44 | 116 | byte[116] | Reserved |

### Localized string entry

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | uint32 | LanguageId |
| 4 | 4 | uint32 | StringSize |
| 8 | Size | char[] | UTF-8 string |

### Key entry (24 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 16 | char[16] | ResRef (null-padded) |
| 16 | 4 | uint32 | ResId |
| 20 | 2 | uint16 | ResourceType |
| 22 | 2 | byte[2] | Unused |

### Resource entry (8 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | uint32 | Offset (from file start) |
| 4 | 4 | uint32 | Size |

Key entries and resource entries are parallel arrays - entry N in the key list corresponds to entry N in the resource list.

---

## Archive structure

```mermaid
flowchart TB
    Header[Header 160 bytes]
    LocStrings[Localized Strings]
    Keys[Key List]
    Resources[Resource List]
    Data[Resource Data]

    Header --> LocStrings
    LocStrings --> Keys
    Keys --> Resources
    Resources --> Data
```

---

## Usage in Radoub.Formats

### Reading

```csharp
using Radoub.Formats.Erf;
using Radoub.Formats.Common;

var erf = ErfReader.Read("mymodule.mod");

// Check file type
Console.WriteLine($"Type: {erf.FileType}"); // "MOD "
Console.WriteLine($"Is HAK: {erf.IsHak}");
Console.WriteLine($"Is MOD: {erf.IsMod}");
Console.WriteLine($"Resources: {erf.Resources.Count}");

// Access description
if (erf.LocalizedStrings.Count > 0)
{
    Console.WriteLine($"Description: {erf.LocalizedStrings[0].Text}");
}

// Find a resource
var entry = erf.FindResource("mydialog", ResourceTypes.Dlg);

// List all dialogs
foreach (var res in erf.GetResourcesByType(ResourceTypes.Dlg))
{
    Console.WriteLine($"{res.ResRef}.dlg ({res.Size} bytes)");
}
```

### Extracting resources

```csharp
// Extract from buffer (after reading full file)
var erfBuffer = File.ReadAllBytes("mymodule.mod");
var erf = ErfReader.Read(erfBuffer);

var entry = erf.FindResource("mydialog", ResourceTypes.Dlg);
if (entry != null)
{
    byte[] data = ErfReader.ExtractResource(erfBuffer, entry);
}

// Extract without loading full file into memory
var erf = ErfReader.Read("large.mod");
var entry = erf.FindResource("mydialog", ResourceTypes.Dlg);
if (entry != null)
{
    byte[] data = ErfReader.ExtractResource("large.mod", entry);
}
```

---

## File type identification

```csharp
var erf = ErfReader.Read(path);

switch (erf.FileType.Trim())
{
    case "ERF":
        // Generic ERF
        break;
    case "HAK":
        // HAK pack - custom content
        break;
    case "MOD":
        // Module file
        break;
    case "SAV":
        // Save game
        break;
    case "NWM":
        // NWN module
        break;
}
```

---

## Implementation notes

### Invalid resource types

Per neverwinter.nim, resource type 0xFFFF indicates an invalid/deleted entry and is skipped during reading.

### Localized strings

Module descriptions can be localized:
```csharp
foreach (var loc in erf.LocalizedStrings)
{
    Console.WriteLine($"Language {loc.Language}, Gender {loc.Gender}: {loc.Text}");
}
```

### Memory efficiency

For large ERF files, use the path-based extraction overload to avoid loading the entire archive into memory:

```csharp
// Loads entire file - fast for small files
byte[] data = ErfReader.ExtractResource(buffer, entry);

// Seeks and reads only needed bytes - better for large files
byte[] data = ErfReader.ExtractResource("path/to/large.mod", entry);
```

---

*Page freshness: 2026-05-24*
