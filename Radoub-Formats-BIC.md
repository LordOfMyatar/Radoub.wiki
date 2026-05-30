# BIC Format

BIC files store player character data, extending the UTC format with player-specific fields.

---

## Overview

BIC (BioWare Identity Character) files define player characters for NWN. BIC extends the UTC (creature) format with additional fields for experience, gold, quickbar configuration, and faction reputation.

BIC files are saved to the `localvault` or `servervault` directories and contain the complete state of a player character.

---

## Structure

```mermaid
flowchart TB
    BIC[BIC File] --> UTC[UTC Fields]
    BIC --> Player[Player-Specific]
    UTC --> Identity[Name, Race, Class]
    UTC --> Stats[Abilities, HP, Skills]
    UTC --> Inventory[Items, Equipment]
    Player --> XP[Experience, Gold, Age]
    Player --> QB[QuickBar Slots]
    Player --> Rep[Reputation List]
```

### Inheritance from UTC

BIC inherits all UTC fields:
- Identity (name, tag, race, gender, appearance)
- Ability scores (Str, Dex, Con, Int, Wis, Cha)
- Combat stats (HP, AC, saves, CR)
- Alignment (GoodEvil, LawfulChaotic)
- Classes, feats, skills, special abilities
- Inventory and equipment
- Scripts (though usually empty for PCs)

See [UTC Format](Radoub-Formats-UTC) for full field documentation.

### Player-specific fields

| Property | Type | Description |
|----------|------|-------------|
| Age | int | Character age (from creation) |
| Experience | uint | Total XP earned |
| Gold | uint | Gold carried |
| QBList | List\<QuickBarSlot\> | QuickBar assignments (36 slots) |
| ReputationList | List\<int\> | Faction reputation values |

---

## QuickBar system

Player characters have 36 quickbar slots organized into 3 bars:
- Slots 0-11: Normal QuickBar
- Slots 12-23: Shift-QuickBar
- Slots 24-35: Control-QuickBar

### QuickBarSlot

| Property | Type | Description |
|----------|------|-------------|
| ObjectType | byte | Type of action/item (see constants) |
| ItemInvSlot | uint | Item object ID (for items) |
| ItemReposX/Y | byte | Item inventory position |
| ContReposX/Y | byte | Container position (0xFF if not in container) |
| CastPropIndex | byte | Cast property index (0xFF = none) |
| CastSubPropIdx | byte | Cast sub-property index |
| INTParam1 | int | Spell/skill/feat/mode index |
| MultiClass | byte | Class index for spells |
| MetaType | byte | Metamagic flags |
| DomainLevel | byte | Domain spell level |
| SecondaryItem | int | Secondary parameter |
| CommandSubType | int | Associate command subtype |
| CommandLabel | string | Associate command label |

### QuickBar object types

| Constant | Value | Description |
|----------|-------|-------------|
| Empty | 0 | Empty slot |
| Item | 1 | Inventory item |
| Spell | 2 | Known spell |
| Skill | 3 | Skill (Persuade, etc.) |
| Feat | 4 | Feat |
| Script | 5 | Script |
| Dialog | 6 | Dialog file |
| Attack | 7 | Attack action |
| Emote | 8 | Emote animation |
| CastSpell | 9 | Item cast property |
| ModeToggle | 10 | Combat mode toggle |
| PossessFamiliar | 38 | Possess familiar |
| AssociateCommand | 39 | Companion command |
| Examine | 40 | Examine action |
| Barter | 41 | Barter action |
| QuickChat | 42 | Quick chat message |
| CancelPolymorph | 43 | Cancel polymorph |
| SpellLikeAbility | 44 | Spell-like ability |

---

## Reputation system

`ReputationList` contains the player's standing with each faction, in the same order as the module's `repute.fac` FactionList.

Values range from 0 (hostile) to 100 (friendly). Default is typically 50 (neutral).

---

## GFF field mapping

BIC files extend UTC with these additional fields:

**Root struct** (in addition to UTC fields):
- `Age` (INT) - Character age
- `Experience` (DWORD) - Total XP
- `Gold` (DWORD) - Gold amount
- `QBList` (List) - QuickBar slots
- `RepList` (List) - Faction reputations

**QuickBar struct** (StructID 0):
- `QBObjectType` (BYTE) - Object type
- `QBItemInvSlot` (DWORD) - Item ID
- `QBItemReposX`, `QBItemReposY` (BYTE) - Item position
- `QBContReposX`, `QBContReposY` (BYTE) - Container position
- `QBCastPropIndex`, `QBCastSubPropIdx` (BYTE) - Cast indices
- `QBINTParam1` (INT) - Spell/skill/feat index
- `QBMultiClass` (BYTE) - Class index
- `QBMetaType` (BYTE) - Metamagic flags
- `QBDomainLevel` (BYTE) - Domain level
- `QBSecondaryItem` (INT) - Secondary param
- `QBCommandSubType` (INT) - Command subtype
- `QBCommandLabel` (CExoString) - Command label

**Reputation struct** (StructID 0):
- `Amount` (INT) - Reputation value (0-100)

---

## Usage in Radoub.Formats

### Reading

```csharp
using Radoub.Formats.Bic;

var bic = BicReader.Read("MyCharacter.bic");

// Player info (inherited from UTC)
Console.WriteLine($"Name: {bic.FirstName.GetDefault()} {bic.LastName.GetDefault()}");
Console.WriteLine($"Level: {bic.ClassList.Sum(c => c.ClassLevel)}");

// Player-specific fields
Console.WriteLine($"Age: {bic.Age}");
Console.WriteLine($"XP: {bic.Experience}");
Console.WriteLine($"Gold: {bic.Gold}");

// Classes
foreach (var cls in bic.ClassList)
{
    Console.WriteLine($"  Class {cls.Class}: Level {cls.ClassLevel}");
}

// QuickBar
Console.WriteLine($"\nQuickBar ({bic.QBList.Count} slots):");
for (int i = 0; i < bic.QBList.Count; i++)
{
    var slot = bic.QBList[i];
    if (!slot.IsEmpty)
    {
        string typeName = QuickBarObjectType.GetTypeName(slot.ObjectType);
        Console.WriteLine($"  Slot {i}: {typeName}");
    }
}

// Reputation
Console.WriteLine($"\nFaction Reputations ({bic.ReputationList.Count}):");
for (int i = 0; i < bic.ReputationList.Count; i++)
{
    Console.WriteLine($"  Faction {i}: {bic.ReputationList[i]}");
}
```

### Writing

```csharp
using Radoub.Formats.Bic;

var bic = new BicFile
{
    TemplateResRef = "player",
    Tag = "player_tag",
    Race = 0,  // Human
    Gender = 0,  // Male
    Str = 16, Dex = 14, Con = 14, Int = 10, Wis = 12, Cha = 8,

    // Player-specific
    Age = 25,
    Experience = 45000,
    Gold = 1500
};

// BicFile constructor sets IsPC = true and FileType = "BIC "

bic.FirstName.SetString(0, "Hero");
bic.LastName.SetString(0, "McHeroface");

// Add class
bic.ClassList.Add(new CreatureClass { Class = 0, ClassLevel = 10 });  // Fighter 10

// Initialize empty quickbar slots
for (int i = 0; i < 36; i++)
{
    bic.QBList.Add(new QuickBarSlot { ObjectType = QuickBarObjectType.Empty });
}

// Set slot 0 to Attack
bic.QBList[0].ObjectType = QuickBarObjectType.Attack;

// Set slot 1 to a feat
bic.QBList[1].ObjectType = QuickBarObjectType.Feat;
bic.QBList[1].INTParam1 = 2;  // Power Attack

// Initialize reputation list (default neutral with all factions)
for (int i = 0; i < 10; i++)  // Assuming 10 factions
{
    bic.ReputationList.Add(50);  // Neutral
}

// Write to file
byte[] buffer = BicWriter.Write(bic);
File.WriteAllBytes("NewCharacter.bic", buffer);
```

### Modifying existing character

```csharp
using Radoub.Formats.Bic;

// Read existing character
var bic = BicReader.Read("MyCharacter.bic");

// Grant XP and gold
bic.Experience += 5000;
bic.Gold += 1000;

// Improve reputation with faction 0
if (bic.ReputationList.Count > 0)
{
    bic.ReputationList[0] = Math.Min(100, bic.ReputationList[0] + 10);
}

// Add a quickbar spell
var emptySlot = bic.QBList.FirstOrDefault(s => s.IsEmpty);
if (emptySlot != null)
{
    emptySlot.ObjectType = QuickBarObjectType.Spell;
    emptySlot.INTParam1 = 42;  // Fireball (spells.2da index)
    emptySlot.MultiClass = 0;  // First class
}

// Write back
byte[] buffer = BicWriter.Write(bic);
File.WriteAllBytes("MyCharacter.bic", buffer);
```

---

## Round-trip support

BIC reader/writer supports round-trip editing:

```csharp
// Read
var bic = BicReader.Read("input.bic");

// Modify
bic.Experience = 100000;
bic.Gold = 50000;

// Write
byte[] buffer = BicWriter.Write(bic);
File.WriteAllBytes("output.bic", buffer);
```

---

## Implementation notes

### BIC vs UTC differences

| Aspect | UTC | BIC |
|--------|-----|-----|
| FileType | "UTC " | "BIC " |
| IsPC | Usually false | Always true |
| Scripts | Usually set | Usually empty |
| QuickBar | Not present | Present |
| Reputation | Not present | Present |
| Experience/Gold | Not present | Present |

### QuickBar initialization

New BIC files should initialize all 36 quickbar slots, even if empty. The game expects the full array.

### Vault locations

- **localvault** — Single-player characters (`~/Documents/Neverwinter Nights/localvault/`)
- **servervault** — Multiplayer characters (server-side storage)

### Backup before editing

BIC files represent significant player investment. Always backup before programmatic editing.

### CreatureCloning helper (#2249)

`Radoub.Formats.Utc.CreatureCloning` provides two helpers used by tools that copy or save creatures across the UTC/BIC boundary:

| Method | Behavior |
|--------|----------|
| `Clone(UtcFile source)` | Runtime-type-preserving deep clone. `BicFile` in → `BicFile` out with all player-only fields (Age, Gold, Experience, QBList, ReputationList, LvlStatList) intact. `UtcFile` in → `UtcFile` out. Round-trips through the matching writer/reader pair. |
| `Save(UtcFile creature, string filePath)` | Extension-dispatched write. `.bic` paths require the runtime type to be `BicFile` or it throws `InvalidOperationException`; any other extension writes via `UtcWriter`. |

Use these instead of hand-rolling `UtcWriter.Write` + `UtcReader.Read` round-trips when the source might be a `BicFile` — the UTC writer does not emit BIC-only GFF fields and the file would be saved with `FileType='UTC '` regardless of the path extension, which Aurora rejects on load.

For UTC → BIC promotion (e.g. user picks a `.bic` save path with a UTC source), call `BicFile.FromUtcFile(utc)` first, then `CreatureCloning.Save`. `FromUtcFile` initializes BIC-only fields with sensible defaults (Age=25, Experience computed from total level, QBList of 36 empty slots, LvlStatList generated from ClassList).

---

*Page freshness: 2026-05-27* <!-- updated by PR #2275 -->

