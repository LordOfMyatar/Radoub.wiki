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
| 8 | Size | char[] | Windows-1252 string |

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

### Hardening (PR #2266, issue #2244)

- `ExtractResource(byte[], entry)` promotes `Offset + Size` to `long` before the bounds check. A crafted entry with `Offset = 0xFFFFFFF0`, `Size = 0x20` previously wrapped in uint and passed the check.
- `UpdateResource` swaps the temp file into place via the shared `AtomicFile.Replace` helper (#2256), which performs a single `File.Move(temp, dest, overwrite: true)` instead of `File.Delete` + `File.Move`. The original ERF survives an AV scanner lock, permission denial, or disk-full mid-rename. (`UpdateResource` still creates its own timestamped backup, so it passes `backupPath: null`.)
- `ErfWriter` preserves `entry.ResId` on write when non-zero; falls back to the resource's index only when the field is unset. Third-party ERFs with non-sequential ResIds are no longer silently renumbered to `0..N-1` on round-trip.
- `ReadLocalizedStringsFromBuffer` (strict — throws on truncation) and `ReadLocalizedStrings` (lenient — silently breaks) both delegate to the shared `ReadLocalizedStringsCore` with a strict/lenient flag.

### Encoding Fix (PR #2272, issue #2242)

- `ErfReader` localized-string parse switched from UTF-8 to Windows-1252 (matches neverwinter.nim `erf.nim:80`). German/French/Polish HAK and MOD descriptions now round-trip byte-identical.
- `ErfWriter` localized-string serialize switched from UTF-8 to Windows-1252 (matches `erf.nim:227-228`).
- `Encoding.RegisterProvider(CodePagesEncodingProvider.Instance)` hoisted into static ctor on both classes.

## Metadata-path localized-string leniency (#2501)

`ReadMetadataOnly` previously read localized strings with `strict: true`, while the full `Read()` path used `strict: false`. Both call the shared `ReadLocalizedStringsCore`.

Community PRC HAKs (`prc_2das.hak`, `prc_textures.hak`, and siblings) declare a localized-string entry whose `StringSize` exceeds the localized-string block the header describes — the entry header's 8 bytes are not accounted for. The strict branch threw `InvalidDataException` on the entry-data bounds check, so `ReadMetadataOnly` failed on archives that `Read()` opened without complaint.

`ReadLocalizedStringsFromBuffer` now passes `strict: false`. Metadata enumeration never consumes localized strings, so the metadata path is now at least as tolerant as `Read()`; the lenient branch appends an empty entry and stops parsing loc strings, leaving resource enumeration (`ReadResourcesFromBuffers`) unaffected.

Regression test builds a valid single-resource HAK via `ErfWriter`, then inflates the `StringSize` field at file offset 164 (`HeaderSize` 160 + 4) — no PRC HAK is shipped in the test data.

---

*Page freshness: 2026-07-20*
