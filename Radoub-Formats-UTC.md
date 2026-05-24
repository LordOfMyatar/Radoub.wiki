# UTC Format

UTC files store creature blueprints using the GFF format with a high-level API.

---

## Overview

UTC (Universal Template Creature) files define creature templates for NWN modules. While UTC is technically a GFF file, Radoub.Formats provides a high-level API specifically for creature data, making it easier to work with stats, classes, inventory, and scripts.

UTC is the base format for both NPC creatures and player characters (BIC files extend UTC).

---

## Structure

```mermaid
flowchart TB
    UTC[UTC File] --> Identity[Identity]
    UTC --> Stats[Stats & Combat]
    UTC --> Lists[Lists]
    UTC --> Scripts[Scripts]
    Identity --> Names[First/Last Name, Tag]
    Identity --> Appearance[Race, Gender, Appearance]
    Stats --> Abilities[Str/Dex/Con/Int/Wis/Cha]
    Stats --> HP[Hit Points]
    Stats --> Combat[AC, CR, Saves]
    Lists --> Classes[ClassList]
    Lists --> Feats[FeatList]
    Lists --> Skills[SkillList]
    Lists --> Items[ItemList, EquipItemList]
    Scripts --> S1[OnSpawn, OnDeath, etc.]
```

### Identity fields

| Property | Type | Description |
|----------|------|-------------|
| TemplateResRef | string | Blueprint filename (max 16 chars) |
| Tag | string | Creature tag (max 32 chars) |
| FirstName | CExoLocString | First name (localized) |
| LastName | CExoLocString | Last name (localized) |
| Description | CExoLocString | Examine text |
| Race | byte | Index into racialtypes.2da |
| Gender | byte | 0 = male, 1 = female |
| Subrace | string | Subrace (script-accessible) |
| Deity | string | Deity name |

### Appearance fields

| Property | Type | Description |
|----------|------|-------------|
| AppearanceType | ushort | Index into appearance.2da |
| Phenotype | int | Body type (0 = normal, 1 = fat) |
| PortraitId | ushort | Index into portraits.2da |
| Tail | byte | Index into tailmodel.2da |
| Wings | byte | Index into wingmodel.2da |
| BodyBag | byte | Index into bodybag.2da |

### Ability scores

| Property | Type | Description |
|----------|------|-------------|
| Str | byte | Strength (default 10) |
| Dex | byte | Dexterity (default 10) |
| Con | byte | Constitution (default 10) |
| Int | byte | Intelligence (default 10) |
| Wis | byte | Wisdom (default 10) |
| Cha | byte | Charisma (default 10) |

### Combat fields

| Property | Type | Description |
|----------|------|-------------|
| HitPoints | short | Base max HP |
| CurrentHitPoints | short | Current HP |
| MaxHitPoints | short | Calculated max HP |
| NaturalAC | byte | Natural armor bonus |
| ChallengeRating | float | Calculated CR |
| CRAdjust | int | CR adjustment |
| FortBonus | short | Fortitude save bonus |
| RefBonus | short | Reflex save bonus |
| WillBonus | short | Will save bonus |

### Alignment and flags

| Property | Type | Description |
|----------|------|-------------|
| GoodEvil | byte | 0 (evil) to 100 (good) |
| LawfulChaotic | byte | 0 (chaotic) to 100 (lawful) |
| Plot | bool | Plot creature (unkillable in normal combat) |
| IsImmortal | bool | Cannot die |
| NoPermDeath | bool | Cannot permanently die |
| IsPC | bool | Is player character |
| Disarmable | bool | Can be disarmed |
| Lootable | bool | Leaves lootable corpse |
| Interruptable | bool | Conversation can be interrupted |

### Behavior fields

| Property | Type | Description |
|----------|------|-------------|
| FactionID | ushort | Index into repute.fac FactionList |
| PerceptionRange | byte | Index into ranges.2da (9-13) |
| WalkRate | int | Index into creaturespeed.2da |
| SoundSetFile | ushort | Index into soundset.2da |
| DecayTime | uint | Corpse fade time (ms) |
| StartingPackage | byte | Index into packages.2da |
| Conversation | string | Dialog file ResRef |

---

## Lists

### ClassList

Creatures can have 1-3 classes:

| Property | Type | Description |
|----------|------|-------------|
| Class | int | Index into classes.2da |
| ClassLevel | short | Level in this class |
| Domain1 | byte | First cleric domain index into domains.2da |
| Domain2 | byte | Second cleric domain index into domains.2da |
| KnownSpells[10] | List[] | Known spells per level (0-9) |
| MemorizedSpells[10] | List[] | Memorized spells per level (0-9) |

#### Spell lists

Each class has two spell list arrays:

**KnownSpells** (KnownList0-9) — Spells the creature has learned. Used by:
- Sorcerers/Bards — All spells they can cast
- Wizards — Spells in their spellbook (must also memorize to prepare)

**MemorizedSpells** (MemorizedList0-9) — Spells prepared for casting. Used by:
- Wizards/Clerics/Druids — Daily prepared spells
- Sorcerers/Bards — Typically empty (spontaneous casters)

```csharp
// KnownSpell structure
public class KnownSpell
{
    public ushort Spell { get; set; }      // Index into spells.2da
    public byte SpellFlags { get; set; }    // 0x01 = readied
    public byte SpellMetaMagic { get; set; } // Metamagic flags
}

// MemorizedSpell structure (extends KnownSpell)
public class MemorizedSpell
{
    public ushort Spell { get; set; }
    public byte SpellFlags { get; set; }
    public byte SpellMetaMagic { get; set; }
    public int Ready { get; set; }          // 1 = spell available, 0 = used
}
```

**Spell list by caster type**:

| Caster Type | Uses KnownSpells | Uses MemorizedSpells |
|-------------|------------------|---------------------|
| Wizard | Spellbook | Daily preparation |
| Sorcerer | All known | Empty |
| Bard | All known | Empty |
| Cleric | Usually empty | Daily preparation |
| Druid | Usually empty | Daily preparation |
| Paladin | Usually empty | Daily preparation |
| Ranger | Usually empty | Daily preparation |

Check `classes.2da` column `MemorizesSpells` — 1 = prepared caster, 0 = spontaneous caster.

### FeatList

List of feat indices (into feat.2da).

### SkillList

List of skill ranks (one byte per row in skills.2da).

### SpecAbilityList

Special abilities (spell-like abilities):

| Property | Type | Description |
|----------|------|-------------|
| Spell | ushort | Index into spells.2da |
| SpellCasterLevel | byte | Caster level |
| SpellFlags | byte | 0x01=readied, 0x02=spontaneous, 0x04=unlimited |

### ItemList (inventory)

Backpack contents:

| Property | Type | Description |
|----------|------|-------------|
| InventoryRes | string | Item blueprint ResRef |
| Repos_PosX | ushort | X position in grid |
| Repos_PosY | ushort | Y position in grid |
| Dropable | bool | Drops on death |
| Pickpocketable | bool | Can be pickpocketed |

### EquipItemList (equipment)

Equipped items:

| Property | Type | Description |
|----------|------|-------------|
| Slot | int | Equipment slot bit flag |
| EquipRes | string | Item blueprint ResRef |

**Equipment slot constants**:
- `Head = 0x1`, `Chest = 0x2`, `Boots = 0x4`, `Arms = 0x8`
- `RightHand = 0x10`, `LeftHand = 0x20`, `Cloak = 0x40`
- `LeftRing = 0x80`, `RightRing = 0x100`, `Neck = 0x200`, `Belt = 0x400`
- `Arrows = 0x800`, `Bullets = 0x1000`, `Bolts = 0x2000`

### VarTable (local variables)

Creatures can store local variables for scripting via the GFF VarTable structure:

| Property | Type | Description |
|----------|------|-------------|
| Name | string | Variable name (from SetLocal*() functions) |
| Type | VariableType | Int (1), Float (2), String (3), Object (4), Location (5) |
| Value | varies | Type-specific value |

```csharp
// Read variables
var variables = utc.VarTable;
foreach (var v in variables)
    Console.WriteLine($"{v.Name} = {v.GetInt()}");

// Modify variables
utc.VarTable.Add(Variable.CreateInt("nw_health", 100));
utc.VarTable.Add(Variable.CreateString("nw_tag", "custom"));
```

VarTable is shared across GFF-based formats (UTC, UTI, UTM, ARE, IFO) via `VarTableHelper`.

---

## Scripts

| Property | Description |
|----------|-------------|
| ScriptAttacked | OnPhysicalAttacked event |
| ScriptDamaged | OnDamaged event |
| ScriptDeath | OnDeath event |
| ScriptDialogue | OnConversation event |
| ScriptDisturbed | OnInventoryDisturbed event |
| ScriptEndRound | OnEndCombatRound event |
| ScriptHeartbeat | OnHeartbeat event |
| ScriptOnBlocked | OnBlocked event |
| ScriptOnNotice | OnPerception event |
| ScriptRested | OnRested event |
| ScriptSpawn | OnSpawnIn event |
| ScriptSpellAt | OnSpellCastAt event |
| ScriptUserDefine | OnUserDefined event |

---

## Usage in Radoub.Formats

### Reading

```csharp
using Radoub.Formats.Utc;

var utc = UtcReader.Read("nw_bandit001.utc");

// Identity
Console.WriteLine($"Name: {utc.FirstName.GetDefault()} {utc.LastName.GetDefault()}");
Console.WriteLine($"Tag: {utc.Tag}");

// Stats
Console.WriteLine($"STR: {utc.Str}, DEX: {utc.Dex}, CON: {utc.Con}");
Console.WriteLine($"INT: {utc.Int}, WIS: {utc.Wis}, CHA: {utc.Cha}");
Console.WriteLine($"HP: {utc.CurrentHitPoints}/{utc.MaxHitPoints}");
Console.WriteLine($"CR: {utc.ChallengeRating}");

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

// Inventory
Console.WriteLine($"Inventory: {utc.ItemList.Count} items");
foreach (var item in utc.ItemList)
{
    Console.WriteLine($"  {item.InventoryRes} at ({item.Repos_PosX}, {item.Repos_PosY})");
}
```

### Writing

```csharp
using Radoub.Formats.Utc;

var utc = new UtcFile
{
    TemplateResRef = "my_creature",
    Tag = "my_creature_tag",
    Race = 0,  // Human
    Gender = 0,  // Male
    Str = 14, Dex = 12, Con = 14, Int = 10, Wis = 10, Cha = 10,
    HitPoints = 20,
    MaxHitPoints = 20,
    CurrentHitPoints = 20
};

// Set name
utc.FirstName.SetString(0, "Test");
utc.LastName.SetString(0, "Creature");

// Add a class
utc.ClassList.Add(new CreatureClass { Class = 0, ClassLevel = 2 });  // Fighter 2

// Add equipment
utc.EquipItemList.Add(new EquippedItem
{
    Slot = EquipmentSlots.RightHand,
    EquipRes = "nw_wswls001"  // Longsword
});

// Add inventory item
utc.ItemList.Add(new InventoryItem
{
    InventoryRes = "nw_it_gold001",
    Repos_PosX = 0,
    Repos_PosY = 0,
    Dropable = true
});

// Write to file
byte[] buffer = UtcWriter.Write(utc);
File.WriteAllBytes("my_creature.utc", buffer);
```

### Using GameDataService for 2DA lookups

```csharp
using Radoub.Formats.Services;
using Radoub.Formats.Utc;

using var service = new GameDataService();
var utc = UtcReader.Read("nw_bandit001.utc");

// Get race name from 2DA
string? raceName = service.Get2DAValue("racialtypes", utc.Race, "Label");

// Get class names
foreach (var cls in utc.ClassList)
{
    string? className = service.Get2DAValue("classes", cls.Class, "Label");
    Console.WriteLine($"{className} Level {cls.ClassLevel}");
}

// Resolve name from TLK
string? firstName = utc.FirstName.StrRef != 0xFFFFFFFF
    ? service.GetString(utc.FirstName.StrRef)
    : utc.FirstName.GetDefault();
```

---

## Round-trip support

UTC reader/writer supports round-trip editing:

```csharp
// Read
var utc = UtcReader.Read("input.utc");

// Modify
utc.HitPoints = 50;
utc.MaxHitPoints = 50;
utc.ClassList[0].ClassLevel = 5;
utc.FeatList.Add(1);  // Add Alertness feat

// Write
byte[] buffer = UtcWriter.Write(utc);
File.WriteAllBytes("output.utc", buffer);
```

---

## Implementation notes

### Equipment slot structure

Equipment slots use struct ID as the slot bit flag. When reading, the slot value comes from `GffStruct.Type`:

```csharp
foreach (var equipStruct in equipList.Elements)
{
    var item = new EquippedItem
    {
        Slot = (int)equipStruct.Type,  // Struct type IS the slot
        EquipRes = equipStruct.GetFieldValue<string>("EquipRes", "")
    };
}
```

### Class order

ClassList order matters for multiclass characters. The first class is the "primary" class for various game calculations.

### Skill array

SkillList is a fixed-size array matching skills.2da row count. Index 0 = Animal Empathy, Index 1 = Concentration, etc.

---

*Page freshness: 2026-05-24* <!-- verified no Utc/ parser changes since 2026-04-22 -->
