# Script Parameters

Parley's parameter system for NWScript condition and action scripts.

---

## Table of Contents

- [Overview](#overview)
- [Parameter Browser](#parameter-browser)
- [Parameter Caching](#parameter-caching)
- [Script Declarations](#script-declarations)
- [Dynamic Values](#dynamic-values)

---

## Overview

NWN dialog scripts often use parameters stored in `ConditionParams` (for conditions) or `ActionParams` (for actions). These are key-value pairs that control script behavior.

Parley provides:
- **Parameter Browser** - Visual interface to select keys and values
- **Parameter Caching** - Remembers previously used values (MRU ordering)
- **Script Declarations** - Scripts can declare valid keys/values in comments
- **Dynamic Values** - Integration with journal data for quest-related parameters

---

## Parameter Browser

Access via the **[...]** button next to condition/action parameter fields in the Properties Panel.

### Features

- **Keys List** - Shows available parameter keys
- **Values List** - Shows valid values for selected key
- **MRU Ordering** - Most recently used values appear first
- **Merged Sources** - Combines script declarations with cached values
- **Double-Click** - Select and close in one action

### Usage

1. Select a node with a condition or action script
2. Click **[...]** button next to parameters
3. Select a key from the left list
4. Select a value from the right list
5. Click **Select** or double-click value

---

## Parameter Caching

Parley remembers parameter values you've used before.

### How It Works

- **Storage**: `~/Parley/parameter_cache.json`
- **Per-Script**: Each script maintains its own cache
- **MRU Ordering**: Most recently used values appear first
- **Auto-Save**: Values saved automatically on use
- **Limits**: 10 values per parameter, 1000 scripts max

### Cache Settings

In Parameter Browser window:
- **Enable Caching** checkbox - Toggle caching on/off
- **Clear Cache** - Remove cached values for current script

### Benefits

- No need to remember exact parameter values
- Faster data entry for repetitive tasks
- Values persist across sessions

---

## Script Declarations

Script authors can declare valid parameters in NWScript comments.

### KeyList Format

Declare valid parameter keys:

```c
/*
----KeyList----
sQuest
iNPCState
bShowOption
----
*/
```

### ValueList Format

Declare valid values for a specific key:

```c
/*
----ValueList-sQuest----
q_main_story
q_side_merchant
q_guild_initiation
----
*/
```

### Legacy Format

Single ValueList (for scripts with one parameter):

```c
/*
----ValueList----
VALUE_A
VALUE_B
VALUE_C
----
*/
```

### Complete Example

```c
/*
    Script: gc_quest_check
    Purpose: Check quest state for dialog conditions

    ----KeyList----
    sQuest
    iState
    ----

    ----ValueList-sQuest----
    q_main
    q_merchant
    q_guild
    ----

    ----ValueList-iState----
    0
    1
    2
    10
    100
    ----
*/
int StartingConditional()
{
    string sQuest = GetScriptParam("sQuest");
    int iState = StringToInt(GetScriptParam("iState"));
    // ... implementation
}
```

---

## Dynamic Values

Parameters can pull values from game data dynamically.

### FROM_JOURNAL_TAGS

Populates values with quest tags from the journal cache:

```c
/*
----ValueList-sQuest----
FROM_JOURNAL_TAGS
----
*/
```

Shows all quest tags from the module's journal file.

### FROM_JOURNAL_ENTRIES

Populates values with entry IDs, filtered by selected quest:

```c
/*
----ValueList-iState----
FROM_JOURNAL_ENTRIES(sQuest)
----
*/
```

When user selects a quest in `sQuest`, the `iState` values update to show only entry IDs for that quest.

### Requirements

Dynamic values require the journal cache to be populated:
1. Open any dialog from the module
2. Parley reads the module's `.jrl` file
3. Quest tags and entries cached to `~/Parley/journal_cache.json`

---

## Implementation Details

### Key Components

| File | Purpose |
|------|---------|
| `ParameterCacheService.cs` | MRU cache management (DI-injected) |
| `ScriptParameterParser.cs` | Parse script declarations |
| `ScriptParameterDeclarations.cs` | Declaration data model |
| `ParameterBrowserWindow.axaml` | Browser UI |
| `ParameterBrowserController.cs` | Browser lifecycle and declaration loading |
| `ScriptParameterUIManager.cs` | UI synchronization |
| `ParameterValidationService.cs` | Parameter validation logic |
| `ParameterPersistenceService.cs` | Cache persistence |

### Cache File Format

```json
{
  "Scripts": {
    "gc_quest_check": {
      "Parameters": {
        "sQuest": {
          "Values": ["q_main", "q_merchant"]
        },
        "iState": {
          "Values": ["100", "10", "1"]
        }
      },
      "LastUsed": "2025-12-15T10:30:00Z"
    }
  }
}
```

---

## See Also

- [Script Browser](Parley-Script-Browser) - Find and select scripts
- [Properties Panel](Parley-Properties-Panel) - Where parameters are edited

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2026-02-25*
