# 2DA Format

2DA files are Two-Dimensional Array tables containing game data.

---

## Overview

2DA (Two-Dimensional Array) files are text-based data tables used for game configuration. Unlike other Aurora formats, 2DA files are human-readable text files. They define everything from spell properties to appearance types.

**Common Files**: `spells.2da`, `appearance.2da`, `classes.2da`, `feat.2da`

---

## Text format

```
2DA V2.0

DEFAULT: ****

LABEL           COLUMN1    COLUMN2    COLUMN3
0               value1     value2     "quoted value"
1               ****       data       more
2               test       123        ****
```

### Structure

1. **Signature line** — `2DA V2.0`
2. **Optional blank lines**
3. **Optional DEFAULT line** — `DEFAULT: value`
4. **Column headers** — Space/tab-separated
5. **Data rows** — Row label + values

### Field rules

- Fields are space or tab-separated
- `****` represents empty/null values
- Quoted strings can contain spaces: `"Hello World"`
- Escaped quotes: `""` within quoted strings
- Row labels (first column) are typically numeric indices

---

## Binary considerations

While 2DA is text-based, some tools store it as binary. Radoub.Formats handles:
- Windows line endings (CRLF)
- Unix line endings (LF)
- Windows-1252 (default — matches NWN1 native encoding, neverwinter.nim `twoda.nim:118/246`)
- UTF-8 with BOM (`EF BB BF` opts the reader into UTF-8 so hand-edited / tool-exported UTF-8 2DAs still parse)
- Plain ASCII (subset of CP-1252)

---

## Usage in Radoub.Formats

### Reading

```csharp
using Radoub.Formats.TwoDA;

var twoDA = TwoDAReader.Read("spells.2da");

// File info
Console.WriteLine($"Version: {twoDA.FileVersion}");
Console.WriteLine($"Default: {twoDA.DefaultValue ?? "(none)"}");
Console.WriteLine($"Columns: {twoDA.ColumnCount}");
Console.WriteLine($"Rows: {twoDA.RowCount}");

// List columns
foreach (var col in twoDA.Columns)
{
    Console.WriteLine($"  {col}");
}

// Access by column name
string? spellName = twoDA.GetValue(123, "Label");

// Access by column index
string? iconResRef = twoDA.GetValue(123, 2);

// Check column existence
if (twoDA.HasColumn("TargetType"))
{
    int colIndex = twoDA.GetColumnIndex("TargetType");
}

// Iterate rows
foreach (var row in twoDA.Rows)
{
    Console.WriteLine($"Row {row.Label}:");
    for (int i = 0; i < row.Values.Count; i++)
    {
        string? value = row[i]; // null if ****
        Console.WriteLine($"  {twoDA.Columns[i]}: {value ?? "(empty)"}");
    }
}
```

### Parsing from string

```csharp
string content = @"2DA V2.0

LABEL    VALUE
0        first
1        second
";

var twoDA = TwoDAReader.Parse(content);
```

### Writing

`TwoDAWriter` (added #2271) renders a `TwoDAFile` back to 2DA text, matching neverwinter.nim `twoda.nim` formatting: `2DA V2.0` header, optional `DEFAULT:` line, column-aligned rows (width = max of header and cell widths per column), `****` for null cells, CP-1252 encoding, and numeric row indices in the leftmost unnamed column. The round-trip is byte-stable (idempotent) once column widths are normalized.

```csharp
byte[] bytes = TwoDAWriter.Write(twoDA);        // CP-1252 encoded
string text  = TwoDAWriter.WriteString(twoDA);  // rendered text
TwoDAWriter.Write(twoDA, "out.2da");            // to a file path
```

Cells containing whitespace (or empty strings) are double-quoted; a cell containing a `"` is not representable in the 2DA format and throws `InvalidOperationException`.

---

## Common 2DA files

| File | Contents |
|------|----------|
| `appearance.2da` | Creature appearance definitions |
| `classes.2da` | Character class definitions |
| `feat.2da` | Feat definitions |
| `spells.2da` | Spell definitions |
| `soundset.2da` | Voice set references |
| `portraits.2da` | Portrait references |
| `baseitems.2da` | Base item types |
| `placeables.2da` | Placeable object types |

---

## Default values

When a cell is empty (`****`) or out of range, `GetValue` returns:
1. The DEFAULT value if specified in the file
2. `null` otherwise

```csharp
// If spells.2da has: DEFAULT: 0
string? value = twoDA.GetValue(999, "Label");
// Returns "0" if row 999 doesn't exist

// If no DEFAULT specified
string? value = twoDA.GetValue(999, "Label");
// Returns null
```

---

## Quoted strings

Handle spaces and special characters:

```
LABEL        DESCRIPTION
0            "This is a long description"
1            "He said ""Hello"""
2            Simple
```

```csharp
twoDA.GetValue(0, "DESCRIPTION"); // "This is a long description"
twoDA.GetValue(1, "DESCRIPTION"); // "He said \"Hello\""
twoDA.GetValue(2, "DESCRIPTION"); // "Simple"
```

---

## Implementation notes

### Column limits

Radoub.Formats limits 2DA files to 1024 columns to prevent memory issues with malformed files.

### Case sensitivity

Column names are case-insensitive:
```csharp
twoDA.GetValue(0, "LABEL");  // Same as
twoDA.GetValue(0, "Label");  // Same as
twoDA.GetValue(0, "label");
```

### Row padding

If a row has fewer values than columns, remaining cells are treated as empty (return DEFAULT or null).

### Empty column headers

Empty column headers throw `InvalidDataException`:
```
LABEL        COLUMN1
```
This is invalid because column 2 would have no name.

### Encoding Fix (PR #2272, issue #2242)

- `TwoDAReader` switched from UTF-8 to Windows-1252 native. Accented German/French/Polish 2DA cells now decode correctly instead of producing replacement chars (`�`).
- UTF-8 BOM (`EF BB BF`) at byte 0 opts the reader into UTF-8 for hand-edited 2DAs.
- `Encoding.RegisterProvider(CodePagesEncodingProvider.Instance)` hoisted into static ctor.

---

*Page freshness: 2026-06-25* <!-- updated by PR #2600 (#2271): added Writing section — TwoDAWriter renders TwoDAFile to 2DA text (neverwinter.nim formatting, CP-1252, byte-stable round-trip) -->

