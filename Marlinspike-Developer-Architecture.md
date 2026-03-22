# Marlinspike Developer: Architecture

Technical architecture for the Marlinspike search and replace engine.

---

## Table of Contents

- [Overview](#overview)
- [Component Structure](#component-structure)
- [Layer Architecture](#layer-architecture)
  - [Radoub.Formats Search Layer](#radoubformats-search-layer)
  - [Radoub.UI Orchestration Layer](#radoubui-orchestration-layer)
  - [Tool Integration Layer](#tool-integration-layer)
- [Data Flow: Single-File Search](#data-flow-single-file-search)
- [Data Flow: Module-Wide Search](#data-flow-module-wide-search)
- [Search Field Registry](#search-field-registry)
- [Search Providers](#search-providers)
- [Models](#models)
- [Phased Delivery](#phased-delivery)
- [Usage Guidelines](#usage-guidelines)

---

## Overview

Marlinspike is the cross-tool search and replace engine for the Radoub toolset. It provides find/replace across Aurora Engine GFF file types with per-tool search providers, field-level filtering, and module-wide scanning. Part of Epic #42.

The engine spans three layers:
1. **Radoub.Formats** — Search providers, field registry, match models
2. **Radoub.UI** — Module search orchestration, progress, tool dispatch
3. **Tool-specific** — UI integration (SearchBar, ModuleSearchWindow, keyboard shortcuts)

---

## Component Structure

```mermaid
graph TB
    subgraph Formats["Radoub.Formats / Search"]
        SPF[SearchProviderFactory]
        SFR[SearchFieldRegistry]
        DSP[DlgSearchProvider]
        GSP[GenericGffSearchProvider]
        SM[SearchMatch / SearchCriteria]
    end

    subgraph UI["Radoub.UI / Services / Search"]
        MSS[ModuleSearchService]
        FSR[FileSearchResult]
        MSR[ModuleSearchResults]
        SP[ScanProgress]
    end

    subgraph Parley["Parley (Tool Integration)"]
        DSS[DialogSearchService]
        SB[SearchBar Control]
        MSW[ModuleSearchWindow]
        KSM[KeyboardShortcutManager]
    end

    KSM --> SB
    KSM --> MSW
    SB --> DSS
    DSS --> DSP
    MSW --> MSS
    MSS --> SPF
    SPF --> DSP
    SPF --> GSP
    DSP --> SFR
    GSP --> SFR
    MSS --> FSR
    MSS --> MSR
```

---

## Layer Architecture

### Radoub.Formats Search Layer

```
Radoub.Formats/Search/
├── Models/
│   ├── SearchCriteria.cs          # Pattern, options, field type filter
│   ├── SearchMatch.cs             # Match result with location context
│   ├── FieldDefinition.cs         # Field name, type, category
│   ├── DlgMatchLocation.cs        # DLG-specific: node type, index, display path
│   └── Enums.cs                   # SearchFieldType, SearchFieldCategory
├── Registry/
│   ├── SearchFieldRegistry.cs     # Central registry of searchable fields per resource type
│   └── FieldRegistrations.cs      # DLG, UTC, UTI, UTM, JRL, IFO field definitions
└── Providers/
    ├── IFileSearchProvider.cs     # Provider interface
    ├── SearchProviderFactory.cs   # Maps ResourceType → provider
    ├── DlgSearchProvider.cs       # Dialog tree search (entries, replies, links, starting list)
    └── GenericGffSearchProvider.cs # Fallback: walks any GFF tree
```

**SearchProviderFactory**: `CreateDefault()` returns factory with all registered providers. `GetProvider(resourceType)` dispatches to the correct implementation.

### Radoub.UI Orchestration Layer

```
Radoub.UI/Services/Search/
├── ModuleSearchService.cs         # Multi-file scan with progress and cancellation
└── Models/
    ├── FileSearchResult.cs        # Per-file result envelope
    ├── ModuleSearchResults.cs     # Aggregated module results
    └── ScanProgress.cs            # Progress reporting DTO
```

See [Radoub-UI-Developer](Radoub-UI-Developer#modulesearchservice) for details.

### Tool Integration Layer

Each tool provides its own UI integration. Parley's implementation:

| Component | Purpose |
|-----------|---------|
| `DialogSearchService` | Single-file search wrapper around `DlgSearchProvider` |
| `SearchBar` (UserControl) | Inline search UI with debounce, field filtering, navigation |
| `ModuleSearchWindow` | Module-wide search UI with progress and result tree |
| `KeyboardShortcutManager` | Registers Ctrl+F, F3, Shift+F3, Ctrl+Shift+F |

See [Parley-Developer-Architecture](Parley-Developer-Architecture#search-system-v01155) for Parley-specific details.

---

## Data Flow: Single-File Search

```mermaid
sequenceDiagram
    participant U as User
    participant SB as SearchBar
    participant DSS as DialogSearchService
    participant GR as GffReader
    participant DSP as DlgSearchProvider

    U->>SB: Type query (300ms debounce)
    SB->>DSS: Search(filePath, criteria)
    DSS->>GR: Read(filePath)
    GR-->>DSS: GffFile
    DSS->>DSP: Search(gff, criteria)
    DSP->>DSP: Walk entries, replies, starting list
    DSP->>DSP: Match against registered fields
    DSP-->>DSS: SearchMatch[]
    DSS-->>SB: Match count
    SB-->>U: "3 of 12 matches"
```

---

## Data Flow: Module-Wide Search

```mermaid
sequenceDiagram
    participant U as User
    participant MSW as ModuleSearchWindow
    participant MSS as ModuleSearchService
    participant SPF as SearchProviderFactory
    participant GR as GffReader

    U->>MSW: Enter query, click Search
    MSW->>MSS: ScanModuleAsync(path, criteria, progress, token)
    MSS->>MSS: DiscoverFiles(fileTypeFilter)
    MSS-->>MSW: Progress: "Discovering files"
    loop Each file (Task.Run)
        MSS->>GR: Read(filePath)
        MSS->>SPF: GetProvider(resourceType)
        MSS->>MSS: provider.Search(gff, criteria)
        MSS-->>MSW: Progress: "Searching file.dlg (5/47)"
    end
    MSS-->>MSW: ModuleSearchResults
    MSW->>MSW: Build TreeView (File → Match nodes)
    U->>MSW: Double-click match
    MSW->>MSW: Launch tool instance (--file argument)
```

---

## Search Field Registry

Central registry maps resource types to searchable fields with categories for UI filtering.

### DLG Fields

| Category | Fields |
|----------|--------|
| Content | Text (LocString entries/replies) |
| Identity | Speaker, Quest, Comment |
| Script | ActionScript, ConditionScript |
| Metadata | Sound, ScriptParams |

### Other Resource Types (Phase 2)

| Type | Fields |
|------|--------|
| UTC | FirstName, LastName, Tag, 13 event scripts, Variables |
| UTI | LocalizedName, Description, Tag |
| UTM | LocName, Tag, OnOpenStore/OnClose scripts, Variables |
| JRL | Category Name/Tag, Entry Text |
| IFO | Module Name/Description, Tag |

---

## Search Providers

### DlgSearchProvider

Walks the dialog tree structure: `StartingList` → `EntryList` → `ReplyList`. Each node's fields are checked against `SearchFieldRegistry` DLG definitions. Returns `SearchMatch` with `DlgMatchLocation` (node type, index, display path like "Entry #3").

### GenericGffSearchProvider

Fallback provider that recursively walks any GFF struct tree. Matches string-typed fields against criteria. Used for resource types without a specialized provider.

---

## Models

### SearchCriteria

| Property | Type | Purpose |
|----------|------|---------|
| `Pattern` | `string` | Search text or regex |
| `CaseSensitive` | `bool` | Case-sensitive matching |
| `WholeWord` | `bool` | Whole word matching |
| `UseRegex` | `bool` | Interpret pattern as regex |
| `FieldTypeFilter` | `SearchFieldType[]?` | Restrict to field types (LocString, Text, ResRef, etc.) |
| `FileTypeFilter` | `string[]?` | Restrict to file extensions (.dlg, .utc, etc.) |

### SearchMatch

| Property | Type | Purpose |
|----------|------|---------|
| `FieldName` | `string` | Field that matched |
| `MatchedText` | `string` | Matched text content |
| `Location` | `IMatchLocation` | Provider-specific location context |

### SearchFieldType

`LocString`, `Text`, `ResRef`, `Tag`, `Script`, `ScriptParam`, `Variable`

---

## Phased Delivery

| Phase | Status | Content |
|-------|--------|---------|
| 0 | Done | Search engine foundation (models, registry, DLG + generic providers) |
| 1 | Done | Parley integration (ModuleSearchService, Ctrl+F, Ctrl+Shift+F) |
| 2 | Planned | Multi-type providers (UTC, UTI, UTM, JRL, GIT) |
| 3 | Planned | Replace engine, backup, tool dispatch |

---

## Usage Guidelines

### Adding a New Search Provider

1. Create provider class implementing `IFileSearchProvider` in `Radoub.Formats/Search/Providers/`
2. Register fields in `SearchFieldRegistry` via `FieldRegistrations`
3. Register provider in `SearchProviderFactory` for the resource type
4. `ModuleSearchService` will automatically use it via `SearchProviderFactory`

### Adding Search to a New Tool

1. Create tool-specific search service (wraps provider for single-file use)
2. Create search UI (can reuse `SearchBar` pattern or build custom)
3. Register keyboard shortcuts in tool's `KeyboardShortcutManager`
4. For module search, use `ModuleSearchService` directly — it handles tool dispatch via `ToolIdMap`

---

## See Also

- [Parley-Developer-Architecture](Parley-Developer-Architecture#search-system-v01155) - Parley search integration
- [Radoub-UI-Developer](Radoub-UI-Developer#modulesearchservice) - ModuleSearchService details
- [Radoub-Formats](Radoub-Formats#search-engine-marlinspike) - Search engine overview

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2026-03-22*
