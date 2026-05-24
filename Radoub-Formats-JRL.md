# JRL Format

JRL files store journal (quest) data using the GFF format with a high-level API.

---

## Overview

JRL (Journal) files contain quest definitions for NWN modules. While JRL is technically a GFF file, Radoub.Formats provides a high-level API specifically for journal data, making it easier to work with quest categories and entries.

---

## Structure

```mermaid
flowchart TB
    JRL[JRL File] --> Categories[Categories List]
    Categories --> Cat1[Category: Quest 1]
    Categories --> Cat2[Category: Quest 2]
    Cat1 --> E1[Entry: Stage 1]
    Cat1 --> E2[Entry: Stage 2]
    Cat1 --> E3[Entry: Complete]
    Cat2 --> E4[Entry: Start]
    Cat2 --> E5[Entry: Finish]
```

### JournalCategory

| Property | Type | Description |
|----------|------|-------------|
| Tag | string | Quest identifier (max 32 chars) |
| Name | JrlLocString | Quest name (localized) |
| Priority | uint | Sort priority (lower = higher) |
| XP | uint | Experience reward |
| Comment | string | Editor comment |
| Picture | string | Optional picture ResRef |
| Entries | List | Journal entries |

### JournalEntry

| Property | Type | Description |
|----------|------|-------------|
| ID | uint | Entry ID (unique within category) |
| Text | JrlLocString | Entry text (localized) |
| End | bool | True if this completes the quest |

---

## GFF field mapping

JRL files use these GFF fields:

**Root struct**:
- `Categories` (List) - List of category structs

**Category struct** (Type 0):
- `Tag` (CExoString) - Quest tag
- `Name` (CExoLocString) - Quest name
- `Priority` (DWORD) - Sort priority
- `XP` (DWORD) - XP reward
- `Comment` (CExoString) - Editor note
- `Picture` (CResRef) - Picture resource
- `EntryList` (List) - Journal entries

**Entry struct** (Type 1):
- `ID` (DWORD) - Entry ID
- `Text` (CExoLocString) - Entry text
- `End` (WORD) - Completion flag

---

## Usage in Radoub.Formats

### Reading

```csharp
using Radoub.Formats.Jrl;

var jrl = JrlReader.Read("module.jrl");

Console.WriteLine($"Quests: {jrl.Categories.Count}");

// Iterate quests
foreach (var quest in jrl.Categories)
{
    Console.WriteLine($"\nQuest: {quest.Tag}");
    Console.WriteLine($"  Name: {quest.Name.GetDefault()}");
    Console.WriteLine($"  XP: {quest.XP}");
    Console.WriteLine($"  Priority: {quest.Priority}");

    foreach (var entry in quest.Entries)
    {
        string endMarker = entry.End ? " [END]" : "";
        Console.WriteLine($"  [{entry.ID}]{endMarker} {entry.Text.GetDefault()}");
    }
}

// Find a quest by tag
var mainQuest = jrl.FindCategory("q_main");
if (mainQuest != null)
{
    // Find specific entry
    var entry = mainQuest.FindEntry(100);
}

// Get all quest tags
foreach (var tag in jrl.GetQuestTags())
{
    Console.WriteLine(tag);
}
```

### Writing

```csharp
using Radoub.Formats.Jrl;

var jrl = new JrlFile();

// Create a quest
var quest = new JournalCategory
{
    Tag = "q_myquest",
    Priority = 10,
    XP = 100
};
quest.Name.SetString(0, "My Quest"); // English

// Add entries
quest.Entries.Add(new JournalEntry
{
    ID = 1,
    Text = new JrlLocString { Strings = { [0] = "You received a quest." } }
});

quest.Entries.Add(new JournalEntry
{
    ID = 100,
    End = true,
    Text = new JrlLocString { Strings = { [0] = "Quest completed!" } }
});

jrl.Categories.Add(quest);

// Write to file
JrlWriter.Write(jrl, "output.jrl");
```

---

## Localized strings

JRL uses `JrlLocString` for localized text:

```csharp
var locString = new JrlLocString();

// Set strings by language ID
locString.SetString(0, "English text");  // English
locString.SetString(2, "German text");   // German

// Get strings
string english = locString.GetString(0);
string fallback = locString.GetDefault(); // First available

// Check for TLK reference
if (locString.StrRef != 0xFFFFFFFF)
{
    // String is in TLK file
    uint strRef = locString.StrRef;
}

// Check if empty
if (locString.IsEmpty)
{
    // No strings and no TLK reference
}
```

**Language IDs** (Language * 2 + Gender):
- 0 = English Male
- 1 = English Female
- 2 = French Male
- etc.

---

## Round-trip support

JRL reader/writer supports round-trip editing:

```csharp
// Read
var jrl = JrlReader.Read("input.jrl");

// Modify
var quest = jrl.FindCategory("q_main");
quest.XP = 200;
quest.Entries[0].Text.SetString(0, "Updated text");

// Write
JrlWriter.Write(jrl, "output.jrl");
```

---

## Implementation notes

### Struct types

JRL uses specific struct type values:
- Category struct — Type 0
- Entry struct — Type 1

These are preserved during round-trip.

### Entry ID uniqueness

Entry IDs should be unique within a category. The game uses these IDs for scripting:
```nwscript
AddJournalQuestEntry("q_main", 100, oPC); // Set to entry 100
```

### End flag

When `End = true`, setting this journal entry marks the quest as complete in the player's journal.

---

*Page freshness: 2026-05-24*
