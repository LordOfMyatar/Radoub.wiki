# TLK Format

TLK files are Talk Tables containing localized game strings.

---

## Overview

TLK (Talk Table) files store all localizable text in Aurora Engine games. Each string is referenced by a StrRef (string reference) number. The game maintains a base TLK for game strings and supports custom TLKs for module-specific text.

**Common Files**:
- `dialog.tlk` — Base game strings
- `dialogf.tlk` — Female variants (some languages)
- Custom TLK — Module-specific strings (StrRef >= 16777216)

---

## Binary layout

### Header (20 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | char[4] | FileType ("TLK ") |
| 4 | 4 | char[4] | Version ("V3.0") |
| 8 | 4 | uint32 | LanguageId |
| 12 | 4 | uint32 | StringCount |
| 16 | 4 | uint32 | StringDataOffset |

### String entry (40 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 4 | uint32 | Flags |
| 4 | 16 | char[16] | SoundResRef |
| 20 | 4 | uint32 | VolumeVariance |
| 24 | 4 | uint32 | PitchVariance |
| 28 | 4 | uint32 | StringOffset (from StringDataOffset) |
| 32 | 4 | uint32 | StringLength |
| 36 | 4 | float | SoundLength (seconds) |

**Flags**:
- Bit 0 (0x1) — Has text
- Bit 1 (0x2) — Has sound
- Bit 2 (0x4) — Has sound length

---

## String resolution flow

```mermaid
flowchart TB
    StrRef[StrRef Value] --> Check{StrRef >= 16777216?}
    Check -->|Yes| Custom[Custom TLK<br/>Index = StrRef - 16777216]
    Check -->|No| Base[Base TLK<br/>Index = StrRef]
    Custom --> Lookup[Look up entry]
    Base --> Lookup
    Lookup --> HasText{Has text flag?}
    HasText -->|Yes| ReadString[Read from StringData]
    HasText -->|No| Empty[Return empty]
    ReadString --> Return[Return string]
```

---

## Usage in Radoub.Formats

### Basic reading

```csharp
using Radoub.Formats.Tlk;

var tlk = TlkReader.Read(@"C:\Games\NWN\data\dialog.tlk");

Console.WriteLine($"Language: {tlk.LanguageId}");
Console.WriteLine($"Strings: {tlk.Count}");

// Get string by StrRef
string? text = tlk.GetString(123);
if (text != null)
{
    Console.WriteLine(text);
}

// Get full entry (includes sound info)
var entry = tlk.GetEntry(123);
if (entry != null)
{
    Console.WriteLine($"Has text: {entry.HasText}");
    Console.WriteLine($"Has sound: {entry.HasSound}");
    if (entry.HasSound)
    {
        Console.WriteLine($"Sound: {entry.SoundResRef}");
        Console.WriteLine($"Duration: {entry.SoundLength}s");
    }
}
```

### Custom TLK handling

Custom TLK strings use StrRefs starting at 16777216 (0x1000000):

```csharp
// Manual handling
const uint CustomTlkOffset = 16777216;
uint strRef = 16777300; // Custom string

if (strRef >= CustomTlkOffset)
{
    var customTlk = TlkReader.Read("custom.tlk");
    string? text = customTlk.GetString(strRef - CustomTlkOffset);
}

// Or use GameResourceResolver which handles this automatically
var config = new GameResourceConfig
{
    TlkPath = "dialog.tlk",
    CustomTlkPath = "custom.tlk"
};
using var resolver = new GameResourceResolver(config);
string? text = resolver.GetTlkString(strRef);
```

---

## Language IDs

| ID | Language |
|----|----------|
| 0 | English |
| 1 | French |
| 2 | German |
| 3 | Italian |
| 4 | Spanish |
| 5 | Polish |
| 128 | Korean |
| 129 | Chinese Traditional |
| 130 | Chinese Simplified |
| 131 | Japanese |

---

## Implementation notes

### Character encoding

- **Legacy files** — Windows-1252 encoding
- **Modern files** — UTF-8

Radoub.Formats attempts Windows-1252 first (as it's more common in NWN files), falling back to UTF-8.

### Sound ResRef cleanup

Per neverwinter.nim, sound ResRefs may contain legacy editor artifacts (0xC0 bytes) which are stripped during reading.

### Entry flags

Always check `HasText` before accessing the text content:

```csharp
var entry = tlk.GetEntry(strRef);
if (entry?.HasText == true)
{
    string text = entry.Text;
}
```

### Sound length

Sound length may be negative in malformed files. Radoub.Formats normalizes this to 0:

```csharp
if (entry.SoundLength < 0)
    entry.SoundLength = 0;
```

### Hardening (PR #2266, issue #2244)

- `CleanResRef` no longer strips internal whitespace. `TlkWriter` only null-pads, so a `SoundResRef` like `"a b\0\0..."` round-tripped as `"ab"` — asymmetric corruption. Now matches neverwinter.nim: stop at the first null, strip legacy 0xC0 artifacts only.
- Dead UTF-8 fallback removed from text decode. `Encoding.GetEncoding(1252).GetString` is total — every byte maps to a character — so the prior `try { CP-1252 } catch { UTF-8 }` was unreachable.

---

*Page freshness: 2026-05-26*
