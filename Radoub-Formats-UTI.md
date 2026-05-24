# UTI Format

UTI files store item blueprints using the GFF format with a high-level API.

---

## Overview

UTI (Universal Template Item) files define item templates for NWN modules. While UTI is technically a GFF file, Radoub.Formats provides a high-level API specifically for item data, making it easier to work with item properties, model parts, and armor configurations.

---

## Structure

```mermaid
flowchart TB
    UTI[UTI File] --> Identity[Identity Fields]
    UTI --> Model[Model/Color Fields]
    UTI --> Props[Properties List]
    Identity --> Tag[Tag, Name, Description]
    Identity --> BaseItem[BaseItem → baseitems.2da]
    Model --> Parts[ModelPart1/2/3]
    Model --> Colors[Cloth/Leather/Metal Colors]
    Model --> Armor[ArmorParts Dictionary]
    Props --> P1[Property 1: Enhancement +1]
    Props --> P2[Property 2: Damage Bonus]
```

### Core fields

| Property | Type | Description |
|----------|------|-------------|
| TemplateResRef | string | Blueprint filename (max 16 chars) |
| Tag | string | Item tag (max 32 chars) |
| LocalizedName | CExoLocString | Item name when identified |
| Description | CExoLocString | Unidentified description |
| DescIdentified | CExoLocString | Identified description |
| BaseItem | int | Index into baseitems.2da |
| StackSize | ushort | Stack size (1 for unstackable) |
| Charges | byte | Charges remaining |
| Cost | uint | Base cost |
| AddCost | uint | Additional cost modifier |

### Flags

| Property | Type | Description |
|----------|------|-------------|
| Cursed | bool | Cannot be removed from inventory |
| Plot | bool | Cannot be sold |
| Stolen | bool | Item was stolen |

### Model fields

Model fields depend on the `ModelType` column in baseitems.2da:

**Simple (ModelType 0) / Layered (ModelType 1)**:
- `ModelPart1` — Part number

**Composite (ModelType 2)**:
- `ModelPart1`, `ModelPart2`, `ModelPart3` — Part numbers

**Armor (ModelType 3)**:
- `ArmorParts` dictionary with keys: Belt, LBicep, RBicep, LFArm, RFArm, LFoot, RFoot, LHand, RHand, LShin, RShin, LShoul, RShoul, LThigh, RThigh, Neck, Pelvis, Robe, Torso

### Color fields

Present for Layered (ModelType 1) and Armor (ModelType 3):

| Property | Type | Description |
|----------|------|-------------|
| Cloth1Color | byte | Cloth color 1 (PLT layer) |
| Cloth2Color | byte | Cloth color 2 (PLT layer) |
| Leather1Color | byte | Leather color 1 (PLT layer) |
| Leather2Color | byte | Leather color 2 (PLT layer) |
| Metal1Color | byte | Metal color 1 (PLT layer) |
| Metal2Color | byte | Metal color 2 (PLT layer) |

---

## Item properties

Item properties (enchantments, abilities) are stored in the `Properties` list:

| Property | Type | Description |
|----------|------|-------------|
| PropertyName | ushort | Index into itempropdef.2da |
| Subtype | ushort | Subtype index (property-specific) |
| CostTable | byte | Index into iprp_costtable.2da |
| CostValue | ushort | Index into cost table |
| Param1 | byte | Parameter table index (0xFF = none) |
| Param1Value | byte | Parameter value |
| ChanceAppear | byte | Obsolete - always 100 |

---

## GFF field mapping

UTI files use these GFF fields:

**Root struct**:
- `TemplateResRef` (CResRef) - Blueprint filename
- `Tag` (CExoString) - Item tag
- `LocalizedName` / `LocName` (CExoLocString) - Item name
- `Description` (CExoLocString) - Unidentified description
- `DescIdentified` (CExoLocString) - Identified description
- `BaseItem` (INT) - baseitems.2da index
- `StackSize` (WORD) - Stack size
- `Charges` (BYTE) - Remaining charges
- `Cost` (DWORD) - Base cost
- `AddCost` (DWORD) - Additional cost
- `Cursed`, `Plot`, `Stolen` (BYTE) - Flags
- `ModelPart1`, `ModelPart2`, `ModelPart3` (BYTE) - Model parts
- `Cloth1Color`, etc. (BYTE) - Color indices
- `ArmorPart_*` (BYTE) - Armor part indices
- `PropertiesList` (List) - Item properties
- `Comment` (CExoString) - Designer comment
- `PaletteID` (BYTE) - Toolset palette ID

**Property struct** (StructID varies):
- `PropertyName` (WORD) - Property type
- `Subtype` (WORD) - Subtype
- `CostTable` (BYTE) - Cost table index
- `CostValue` (WORD) - Cost value
- `Param1`, `Param1Value` (BYTE) - Parameters
- `ChanceAppear` (BYTE) - Obsolete

---

## Usage in Radoub.Formats

### Reading

```csharp
using Radoub.Formats.Uti;

var uti = UtiReader.Read("nw_wswls001.uti");

// Basic info
Console.WriteLine($"Name: {uti.LocalizedName.GetDefault()}");
Console.WriteLine($"Tag: {uti.Tag}");
Console.WriteLine($"BaseItem: {uti.BaseItem}");  // Index into baseitems.2da
Console.WriteLine($"Stack: {uti.StackSize}");
Console.WriteLine($"Cost: {uti.Cost} + {uti.AddCost}");

// Flags
if (uti.Plot) Console.WriteLine("Plot item (cannot sell)");
if (uti.Cursed) Console.WriteLine("Cursed (cannot remove)");

// Properties (enchantments)
foreach (var prop in uti.Properties)
{
    Console.WriteLine($"Property: {prop.PropertyName}, Subtype: {prop.Subtype}");
    Console.WriteLine($"  Cost: {prop.CostTable}/{prop.CostValue}");
}

// Armor parts (if armor)
foreach (var part in uti.ArmorParts)
{
    Console.WriteLine($"Armor {part.Key}: {part.Value}");
}
```

### Writing

```csharp
using Radoub.Formats.Uti;

var uti = new UtiFile
{
    TemplateResRef = "my_sword",
    Tag = "my_sword_tag",
    BaseItem = 41,  // Longsword from baseitems.2da
    StackSize = 1,
    Cost = 500
};

// Set localized name
uti.LocalizedName.SetString(0, "Sword of Testing");

// Add a property (Enhancement +1)
uti.Properties.Add(new ItemProperty
{
    PropertyName = 6,   // Enhancement bonus
    Subtype = 0,
    CostTable = 2,
    CostValue = 1       // +1
});

// Write to file
byte[] buffer = UtiWriter.Write(uti);
File.WriteAllBytes("my_sword.uti", buffer);
```

### Using GameDataService for 2DA lookups

```csharp
using Radoub.Formats.Services;
using Radoub.Formats.Uti;

using var service = new GameDataService();
var uti = UtiReader.Read("nw_wswls001.uti");

// Get base item name from 2DA
string? baseItemLabel = service.Get2DAValue("baseitems", uti.BaseItem, "Label");
Console.WriteLine($"Base Item: {baseItemLabel}");

// Resolve localized name from TLK if needed
uint strRef = uti.LocalizedName.StrRef;
if (strRef != 0xFFFFFFFF)
{
    string? tlkName = service.GetString(strRef);
    Console.WriteLine($"TLK Name: {tlkName}");
}
```

---

## Round-trip support

UTI reader/writer supports round-trip editing:

```csharp
// Read
var uti = UtiReader.Read("input.uti");

// Modify
uti.Cost = 1000;
uti.LocalizedName.SetString(0, "Modified Sword");
uti.Properties.Add(new ItemProperty { PropertyName = 6, CostValue = 2 });

// Write
byte[] buffer = UtiWriter.Write(uti);
File.WriteAllBytes("output.uti", buffer);
```

---

## Implementation notes

### BaseItem determines model type

The `BaseItem` field indexes into baseitems.2da. The `ModelType` column determines which model/color fields are used:

| ModelType | Description | Fields Used |
|-----------|-------------|-------------|
| 0 | Simple | ModelPart1 |
| 1 | Layered | ModelPart1, Colors |
| 2 | Composite | ModelPart1, ModelPart2, ModelPart3 |
| 3 | Armor | ArmorParts, Colors |

### Property resolution

Item property values require multiple 2DA lookups:
1. `PropertyName` → itempropdef.2da (get subtype and cost table names)
2. `Subtype` → subtype 2DA from itempropdef
3. `CostTable` → iprp_costtable.2da (get cost table name)
4. `CostValue` → cost table 2DA

### 16-character filename limit

TemplateResRef must be max 16 characters (Aurora Engine limitation). Longer names will work in Radoub but fail to load in-game.

---

*Page freshness: 2026-05-24* <!-- verified no Uti/ parser changes since 2026-04-22 -->
