# GFF Format

Generic File Format - the foundation format for most Aurora Engine data files.

---

## Overview

GFF (Generic File Format) is a hierarchical tree structure used by virtually all Aurora Engine game data. Dialog files (.dlg), creature templates (.utc), items (.uti), journals (.jrl), and dozens of other file types are all GFF files with different type signatures.

**File Types Using GFF**: DLG, UTC, UTI, UTP, UTD, UTE, UTT, UTS, UTW, UTM, JRL, IFO, ARE, GIT, GIC, FAC, GUI, ITP, and more.

---

## Binary layout

### Header (56 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | char[4] | FileType (e.g., "DLG ", "UTC ", "JRL ") |
| 4 | 4 | char[4] | Version (always "V3.2") |
| 8 | 4 | uint32 | StructOffset |
| 12 | 4 | uint32 | StructCount |
| 16 | 4 | uint32 | FieldOffset |
| 20 | 4 | uint32 | FieldCount |
| 24 | 4 | uint32 | LabelOffset |
| 28 | 4 | uint32 | LabelCount |
| 32 | 4 | uint32 | FieldDataOffset |
| 36 | 4 | uint32 | FieldDataCount |
| 40 | 4 | uint32 | FieldIndicesOffset |
| 44 | 4 | uint32 | FieldIndicesCount |
| 48 | 4 | uint32 | ListIndicesOffset |
| 52 | 4 | uint32 | ListIndicesCount |

### Data sections

```mermaid
flowchart TB
    Header[Header 56 bytes]
    Structs[Struct Array]
    Fields[Field Array]
    Labels[Label Array]
    FieldData[Field Data]
    FieldIndices[Field Indices]
    ListIndices[List Indices]

    Header --> Structs
    Structs --> Fields
    Fields --> Labels
    Labels --> FieldData
    FieldData --> FieldIndices
    FieldIndices --> ListIndices
```

---

## Structs

Each struct is 12 bytes:

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | uint32 | Type (application-specific meaning) |
| 4 | 4 | uint32 | DataOrDataOffset (see below) |
| 8 | 4 | uint32 | FieldCount |

**DataOrDataOffset interpretation**:
- `FieldCount == 0`: No fields (value ignored)
- `FieldCount == 1`: Direct field index
- `FieldCount > 1`: Byte offset into FieldIndices array

The root struct is always index 0.

---

## Fields

Each field is 12 bytes:

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | uint32 | Type (see Field Types below) |
| 4 | 4 | uint32 | LabelIndex |
| 8 | 4 | uint32 | DataOrDataOffset |

**DataOrDataOffset interpretation**:
- Simple types (1-byte / 2-byte / 4-byte values that fit in 32 bits): value stored directly
- Complex types (anything that does not fit in 32 bits, including 64-bit numeric types and all variable-size types): byte offset into FieldData

---

## Field types

| Value | Name | Size | Storage |
|-------|------|------|---------|
| 0 | BYTE | 1 | Direct |
| 1 | CHAR | 1 | Direct |
| 2 | WORD | 2 | Direct |
| 3 | SHORT | 2 | Direct |
| 4 | DWORD | 4 | Direct |
| 5 | INT | 4 | Direct |
| 6 | DWORD64 | 8 | FieldData |
| 7 | INT64 | 8 | FieldData |
| 8 | FLOAT | 4 | Direct |
| 9 | DOUBLE | 8 | FieldData |
| 10 | CExoString | Variable | FieldData |
| 11 | CResRef | 1-17 | FieldData |
| 12 | CExoLocString | Variable | FieldData |
| 13 | VOID | Variable | FieldData |
| 14 | Struct | 4 | FieldData (struct index) |
| 15 | List | Variable | ListIndices |

64-bit types (DWORD64 / INT64 / DOUBLE) do not fit in the 4-byte DataOrDataOffset slot, so they are written as 8 raw bytes into the FieldData section and the field's DataOrDataOffset stores the offset into that section. Matches neverwinter.nim `gff.nim:147`. Implementations that treat them as direct-storage corrupt the value on round-trip (PR #2265, issue #2241).

---

## Complex type formats

### DWORD64 / INT64 / DOUBLE (Types 6, 7, 9)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 8 | uint64 / int64 / double | Little-endian 8-byte value |

The field's `DataOrDataOffset` holds the offset into FieldData where the 8 bytes begin.

### CExoString (Type 10)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | uint32 | Length |
| 4 | Length | char[] | Windows-1252 string (not null-terminated) |

### CResRef (Type 11)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 1 | byte | Length (max 16) |
| 1 | Length | char[] | ASCII resource reference |

### CExoLocString (Type 12)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | uint32 | TotalSize (bytes following) |
| 4 | 4 | uint32 | StrRef (0xFFFFFFFF = no TLK) |
| 8 | 4 | uint32 | SubStringCount |
| 12+ | Variable | SubString[] | Localized strings |

**SubString format**:
| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | uint32 | LanguageID (Language * 2 + Gender) |
| 4 | 4 | uint32 | StringLength |
| 8 | Length | char[] | Windows-1252 string |

### VOID (Type 13)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | uint32 | Length |
| 4 | Length | byte[] | Raw binary data |

### Struct (Type 14)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | uint32 | Struct index |

### List (Type 15)

DataOrDataOffset points to ListIndices array:

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | uint32 | Count |
| 4 | Count*4 | uint32[] | Struct indices |

---

## Labels

Labels are 16-byte fixed-width fields:

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 16 | char[16] | Null-padded label text |

Maximum label length is 16 characters.

---

## Usage in Radoub.Formats

### Reading

```csharp
using Radoub.Formats.Gff;

var gff = GffReader.Read("mydialog.dlg");

// Access file metadata
string type = gff.FileType;     // "DLG "
string version = gff.FileVersion; // "V3.2"

// Navigate structure
var root = gff.RootStruct;
var entryList = root.GetField("EntryList");

// Type-safe access
uint delay = root.GetFieldValue<uint>("DelayEntry", 0);
string text = root.GetFieldValue<CExoLocString>("Text")?.GetDefaultString();

// Iterate list
if (entryList?.Value is GffList list)
{
    foreach (var entry in list.Elements)
    {
        // Process each struct
    }
}
```

### Writing

```csharp
using Radoub.Formats.Gff;

var gff = new GffFile
{
    FileType = "DLG ",
    FileVersion = "V3.2"
};

// Build structure
gff.RootStruct = new GffStruct { Type = 0xFFFFFFFF };
gff.RootStruct.Fields.Add(new GffField
{
    Type = GffField.DWORD,
    Label = "DelayEntry",
    Value = 0u
});

// Write to file
GffWriter.Write(gff, "output.dlg");
```

---

## Implementation notes

### Label format auto-detection

Radoub.Formats auto-detects label format based on section size:
- 16-byte fixed (Aurora standard)
- 18-byte length-prefixed (some tools)
- Null-terminated (rare)

### Encoding

NWN1 native text encoding is **Windows-1252** (matches neverwinter.nim `util.nim:49` `getNwnEncoding` default). CP-1252 is a total single-byte encoding — every byte decodes to a character, so no fallback path is needed.

- **CExoString** — Windows-1252 (read + write)
- **CExoLocString substrings** — Windows-1252 (read + write)
- **CResRef** — ASCII only (filename, 16-char limit)
- **Labels** — ASCII only

Non-CP-1252 NWN locales (Polish CP-1250, Russian CP-1251, Korean / Simplified / Traditional Chinese) are tracked under #2273 — current implementation hardcodes CP-1252.

### Validation

The reader validates:
- Header size and magic
- Version string ("V3.2" only)
- Array bounds for all offsets
- Struct/field indices within range

### Hardening (PR #2266, issue #2244)

- `ReadCExoString` cap raised from 65,535 bytes to `int.MaxValue`. The 64 KiB ceiling rejected legitimately long descriptions; `ValidateAccess` still rejects anything that exceeds the buffer.
- `ReadCExoLocString` no longer `break`s on the first oversized substring. A single bad entry in a `CExoLocString` previously abandoned every remaining language for that field — French, German, Spanish, etc. silently dropped. The bad entry is now logged at WARN level and the loop continues to the next substring.
- `GffStruct.GetFieldValue<T>` narrows the numeric-conversion catch to `OverflowException` / `InvalidCastException` / `FormatException` and logs the failure at WARN level with the field label. Bare `catch { }` previously masked NREs from upstream bugs and custom `IConvertible` failures.

### Encoding Fix (PR #2272, issue #2242)

- `GffWriter.WriteCExoString` + `WriteCExoLocString` switched from UTF-8 to CP-1252. Round-tripping vanilla NWN files (German, French, Polish, etc.) preserves bytes; previous UTF-8 writes silently corrupted accented chars and broke in-game string lookup.
- `GffReader` UTF-8-first / CP-1252-fallback path removed — pure CP-1252 read matches neverwinter.nim `gff.nim:452/461`. The old fallback was a workaround for the writer bug that masked corruption on legitimately CP-1252 vanilla files whose bytes happened to look like valid UTF-8 sequences.
- `Encoding.RegisterProvider(CodePagesEncodingProvider.Instance)` hoisted into static ctor on `GffReader` + `GffWriter` (mirrors `TlkReader`/`TlkWriter` pattern). Was previously called per CExoString read; now once per process lifetime.

---

*Page freshness: 2026-05-27*
