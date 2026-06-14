# Manifest Developer: Architecture

Code organization and data flow for the Manifest journal editor.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Services](#services)
- [Data Flow: Open JRL](#data-flow-open-jrl)
- [Data Flow: Save JRL](#data-flow-save-jrl)
- [Data Flow: Add Category](#data-flow-add-category)
- [Data Flow: Add Entry](#data-flow-add-entry)
- [Data Flow: Delete](#data-flow-delete)
- [Data Flow: Property Edit](#data-flow-property-edit)
- [TLK Resolution](#tlk-resolution)
- [Unit Tests](#unit-tests)

---

## Overview

Manifest is a journal editor for Neverwinter Nights `.jrl` files. It uses the Radoub.Formats library for JRL parsing and TLK resolution.

**Key Characteristics**:
- Single-window application (no ViewModel separation)
- Direct data binding to JrlFile model
- TLK integration for StrRef resolution
- Theme support via shared ThemeManager
- Trebuchet integration (auto-load journal from module path)
- Token support for NWN color tokens in entry text

---

## Architecture

```mermaid
graph TB
    subgraph UI["UI Layer"]
        MW[MainWindow.axaml.cs]
        SW[SettingsWindow.axaml.cs]
    end

    subgraph Services["Service Layer"]
        TS[TlkService]
        TM[ThemeManager]
        SS[SettingsService]
        SCS[SpellCheckService]
        CLS[CommandLineService]
        MBC[ManifestBrowserContext]
        UL[UnifiedLogger]
    end

    subgraph Formats["Radoub.Formats"]
        JR[JrlReader]
        JW[JrlWriter]
        JF[JrlFile]
        TR[TlkReader]
        TF[TlkFile]
    end

    MW --> TS
    MW --> TM
    MW --> SS
    MW --> SCS
    MW --> UL
    MW --> JR
    MW --> JW
    TS --> TR
    SW --> SS
    SW --> TM
```

---

## Services

| Service | Purpose |
|---------|---------|
| **TlkService** | TLK loading and StrRef resolution (singleton) — shared in `Radoub.UI` |
| **ThemeManager** | Theme loading and application; MainWindow subscribes to `ThemeApplied` to refresh module indicator on theme change |
| **SettingsService** | Application settings persistence (Manifest-local) |
| **SpellCheckService** | Spell-checking with Hunspell dictionaries (singleton) — lives in `Radoub.UI.Services`, backed by `Radoub.Dictionary` |
| **FileSessionLockService** | File locking to prevent concurrent edits across tools |
| **UnifiedLogger** | Session-based logging with path sanitization |
| **CommandLineService** | Command-line argument parsing (guarded Options access) — Manifest-local |
| **ManifestBrowserContext** | `IScriptBrowserContext` adapter for journal file browsing — Manifest-local |

### TlkService

Singleton service for TLK string resolution:

```csharp
// Resolve StrRef to text
string? text = TlkService.Instance.ResolveStrRef(strRef);

// Resolve JrlLocString (embedded + StrRef fallback)
string display = TlkService.Instance.ResolveLocString(locString, language);

// Get all translations
var translations = TlkService.Instance.GetAllTranslations(locString);

// Get source info (Embedded, TLK, Custom TLK)
var info = TlkService.Instance.GetLocStringInfo(locString);
```

**Resolution Order**:
1. Exact match (language + gender)
2. Language without gender preference
3. StrRef from TLK
4. Fallback languages in embedded strings
5. Any embedded string

### SettingsService

Persists user preferences to `~/Radoub/Manifest/ManifestSettings.json`:
- Window position and size
- Logging settings (retention, log level)
- Spell-check enabled state
- Recent files list

**Theme/font** (#2006): Font size, font family, and theme ID are no longer stored in per-tool settings. These are read from `RadoubSettings.SharedFontSize`, `SharedFontFamily`, and `SharedThemeId` (managed by Trebuchet).

### SpellCheckService

Singleton service wrapping `Radoub.Dictionary` for theme-aware spell-checking:

```csharp
// Load dictionaries
SpellCheckService.Instance.LoadDictionaries(settings.DictionaryPath);

// Check spelling
bool isCorrect = SpellCheckService.Instance.CheckWord("word");

// Get suggestions
var suggestions = SpellCheckService.Instance.GetSuggestions("mispeled");

// Add to custom dictionary
SpellCheckService.Instance.AddToCustomDictionary("customword");
```

**Features**:
- Hunspell dictionary support
- Shared custom dictionary at `~/Radoub/Dictionaries/custom.dic`
- Hot-swapping when settings change
- Session-based word ignoring

### CommandLineService

Static service for command-line argument parsing:

```csharp
var options = CommandLineService.Parse(args);
if (options.HelpRequested) { /* show help */ }
if (options.FilePath != null) { /* open file */ }
if (options.QuestTag != null) { /* navigate to quest */ }
```

**Supported Arguments**:
- `--help`, `-h`, `-?` - Show help
- `--safemode` - Start in safe mode
- `--file <path>`, `-f <path>` - Open file
- `--quest <tag>` - Navigate to quest by tag
- `--entry <id>` - Navigate to entry by ID

---

## Data Flow: Startup (Trebuchet Integration)

When launched without a `--file` argument, Manifest checks `RadoubSettings.CurrentModulePath` (set by Trebuchet). If a single `.jrl` file exists in the module directory, it auto-loads. Multiple `.jrl` files skip auto-load (logged at DEBUG).

---

## Data Flow: Open JRL

```mermaid
sequenceDiagram
    participant User
    participant MW as MainWindow
    participant JR as JrlReader
    participant TS as TlkService

    User->>MW: File → Open
    MW->>MW: OpenFilePickerAsync
    MW->>JR: JrlReader.Read(filePath)
    JR-->>MW: JrlFile
    MW->>MW: _currentJrl = jrlFile
    MW->>MW: UpdateTree()
    MW->>TS: ResolveLocString (for display)
    MW->>MW: UpdatePropertyPanel()
    MW->>MW: UpdateTlkStatus()
```

**Key Steps**:
1. User selects .jrl file via file picker (or auto-loaded from module)
2. `FileSessionLockService.AcquireLock()` — if lock fails, file opens read-only (WARN logged)
3. `JrlReader.Read()` parses binary JRL
4. Tree populated with CategoryTreeItem/EntryTreeItem wrappers
5. Display text resolved via TlkService

---

## Data Flow: Save JRL

```mermaid
sequenceDiagram
    participant User
    participant MW as MainWindow
    participant BS as BackupService
    participant JW as JrlWriter
    participant AF as AtomicFile

    User->>MW: File → Save (Ctrl+S)
    MW->>MW: Check _currentJrl not null, not read-only
    alt First save of this file this session
        MW->>BS: BackupFilesAsync([path], moduleName)
        BS-->>MW: snapshot in ~/Radoub/Backups/
        MW->>MW: _backedUpThisSession.Add(path)
    end
    MW->>JW: JrlWriter.Write(jrl, path + ".tmp")
    MW->>AF: AtomicFile.Replace(tmp, path, backupPath: null)
    AF-->>MW: single File.Move(overwrite:true)
    MW->>MW: ClearDirty(), UpdateTitle(), UpdateStatus("Saved")
```

**Atomic save + backup (#2253)**:
- Save blocked when file is read-only (lock not held)
- Writes to a sibling temp file (`path + ".tmp"`, same volume) then swaps via `Radoub.Formats.Common.AtomicFile.Replace` (single `File.Move(overwrite:true)`) — the original is never missing mid-write. The previous direct write to `_currentFilePath` could corrupt the journal if `JrlWriter.Write` failed partway.
- **No in-module `.bak`** (`backupPath: null`): a journal module holds exactly one `.jrl`, so backups must not clutter the module folder.
- Instead, a **once-per-session** snapshot goes to the shared `~/Radoub/Backups/{module}/{timestamp}/` (under `BackupCleanupService` retention) via `BackupService.BackupFilesAsync`, gated by `_backedUpThisSession`. Atomic write protects every save; the backup is a per-file-per-session safety net, not a per-save copy.
- Backup is best-effort — a failed snapshot logs WARN but does not block the save.
- Dirty flag cleared on success; title asterisk removed.

The dead unwired `Ctrl+Shift+S` "Save As - future feature" stub was removed (#2253) — Manifest has no Save As.

---

## Data Flow: Add Category

```mermaid
sequenceDiagram
    participant User
    participant MW as MainWindow
    participant JRL as JrlFile

    User->>MW: Edit → Add Category
    MW->>MW: Generate unique tag
    MW->>MW: Create JournalCategory
    MW->>MW: TryMutateWithRollback(Categories, newCategory, UpdateTree)
    MW->>JRL: Categories.Add(newCategory)
    MW->>MW: UpdateTree()
    Note over MW: If UpdateTree throws,<br/>Categories.Remove(newCategory)<br/>and abort (#2254)
    MW->>MW: MarkDirty()
    MW->>MW: SelectNewCategory()
    MW->>MW: Focus CategoryNameBox
```

**Rollback guard (#2254)**: `TryMutateWithRollback<T>(IList<T>, T item, Action refresh)` adds the item, runs the refresh, and removes the item (rolling the model back) if the refresh throws — the canonical #2166 pattern. `MarkDirty()` only fires after a successful refresh, so a failed `UpdateTree` can never leave the model dirty behind a half-rendered tree.

**Tag Generation**:
```csharp
// Try base tag first
if (!existingTags.Contains("new_category"))
    return "new_category";

// Find next available suffix
for (int i = 1; i < 1000; i++)
{
    var candidate = $"new_category_{i:D3}";
    if (!existingTags.Contains(candidate))
        return candidate;
}
```

---

## Data Flow: Add Entry

```mermaid
sequenceDiagram
    participant User
    participant MW as MainWindow
    participant Cat as JournalCategory

    User->>MW: Edit → Add Entry
    MW->>MW: Get selected category
    MW->>MW: Calculate next ID (auto-increment by 100)
    MW->>MW: Create JournalEntry
    MW->>MW: TryMutateWithRollback(Entries, newEntry, UpdateTree)
    MW->>Cat: Entries.Add(newEntry)
    MW->>MW: UpdateTree()
    Note over MW: Rolls back Entries.Remove(newEntry)<br/>if UpdateTree throws (#2254)
    MW->>MW: MarkDirty()
    MW->>MW: SelectNewEntry()
    MW->>MW: Focus EntryTextBox
```

**ID Auto-Increment**:
```csharp
// Auto-increment by 100 (allows inserting entries between)
uint nextId = category.Entries.Count > 0
    ? ((category.Entries.Max(e => e.ID) / 100) + 1) * 100
    : 100;
```

---

## Data Flow: Delete

```mermaid
sequenceDiagram
    participant User
    participant MW as MainWindow
    participant JRL as JrlFile

    User->>MW: Delete key or Edit → Delete
    MW->>MW: Check _selectedItem type
    alt Category selected
        MW->>JRL: Categories.Remove(category)
    else Entry selected
        MW->>MW: Get parent category
        MW->>MW: ParentCategory.Entries.Remove(entry)
    end
    MW->>MW: _selectedItem = null
    MW->>MW: MarkDirty()
    MW->>MW: UpdateTree()
    MW->>MW: UpdatePropertyPanel()
```

---

## Data Flow: Property Edit

```mermaid
sequenceDiagram
    participant User
    participant MW as MainWindow
    participant Item as TreeItem

    User->>MW: Edit property field
    MW->>MW: OnPropertyChanged (LostFocus)
    MW->>MW: Check _isUpdatingPanel (prevent loops)
    MW->>Item: Update property value
    MW->>MW: MarkDirty()
    MW->>MW: UpdateTreeItemHeader() (if display changed)
```

**Property Change Flow**:
1. User edits field in property panel
2. LostFocus event fires
3. Check `_isUpdatingPanel` to prevent feedback loops
4. Compare old vs new value
5. Update model if changed
6. Mark dirty and update tree display

**Handler Example**:
```csharp
private void OnCategoryNameChanged(object? sender, RoutedEventArgs e)
{
    if (_isUpdatingPanel || _selectedItem is not CategoryTreeItem catItem)
        return;

    var newName = CategoryNameBox.Text ?? "";
    if (catItem.Category.Name.GetDefault() != newName)
    {
        catItem.Category.Name.SetString(0, newName);
        MarkDirty();
        UpdateTreeItemHeader(catItem);
    }
}
```

**Duplicate entry-ID handling (#2253)**: `OnEntryIdChanged` resolves a collision by bumping to the next free ID rather than reverting the edit. Two pure helpers (static, unit-tested via `MainWindow.X`):

- `IsEntryIdDuplicate(category, editing, proposedId)` — true if another entry in the same category already uses `proposedId` (the entry being edited never counts against itself).
- `NextFreeEntryId(category, editing, proposedId)` — increments `proposedId` by 1 until free.

Entries are spaced by 100 on add, so a +1 bump drops the moved entry just after the colliding one (or fills a gap) — better UX than rejecting the input. The box is updated to the resolved ID with `_isUpdatingPanel` guarded, and the status bar reports the substitution.

---

## TLK Resolution

### Resolution Flow

```mermaid
graph TD
    LS[JrlLocString] --> E{Has Embedded?}
    E -->|Yes| EM[Check exact language+gender]
    E -->|No| SR{Has StrRef?}
    EM -->|Found| RET[Return text]
    EM -->|Not found| DG[Check language only]
    DG -->|Found| RET
    DG -->|Not found| SR
    SR -->|Yes| TLK[Query TlkService]
    SR -->|No| FB[Fallback languages]
    TLK -->|Found| RET
    TLK -->|Not found| FB
    FB -->|Found| RET
    FB -->|Not found| ANY[Any embedded string]
    ANY -->|Found| RET
    ANY -->|Not found| EMPTY[Return empty]
```

### LocStringInfo

```csharp
public class LocStringInfo
{
    public bool HasEmbeddedStrings { get; }
    public bool HasStrRef { get; }
    public uint StrRef { get; }
    public bool IsCustomTlkRef { get; }
    public IReadOnlyList<Language> EmbeddedLanguages { get; }
    public string SourceDescription { get; }
}
```

**Source Descriptions**:
- `"Embedded"` - Text stored in JRL file
- `"TLK:12345"` - Text from base TLK
- `"Custom TLK:5678"` - Text from module TLK (StrRef >= 0x1000000)
- `"Embedded + TLK:12345"` - Both embedded and StrRef

---

## Tree Item Models

### CategoryTreeItem

```csharp
internal class CategoryTreeItem
{
    public JournalCategory Category { get; }
    public string DisplayName => $"[{Category.Tag}] {resolvedName}";
}
```

### EntryTreeItem

```csharp
internal class EntryTreeItem
{
    public JournalEntry Entry { get; }
    public JournalCategory ParentCategory { get; }
    public string DisplayName => $"[{Entry.ID}] {(Entry.End ? "(END) " : "")}{truncatedText}";
}
```

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl+O | Open file |
| Ctrl+S | Save file |
| Ctrl+N | New journal (releases current file lock) |
| Ctrl+Shift+N | Add category |
| Ctrl+E | Add entry |
| Ctrl+T | Insert token |
| Ctrl+F | Find |
| Ctrl+H | Replace |
| Delete | Delete selected |
| F1 | About dialog |

---

## Unit Tests

Located in `Manifest.Tests/` (xUnit framework):

| Test Class | Tests | Coverage |
|------------|-------|----------|
| **SettingsServiceTests** | 13 | Singleton, persistence, property validation, recent files |
| **TlkServiceTests** | 16 | StrRef resolution, language fallback, cache invalidation |
| **SpellCheckServiceTests** | 13 | Dictionary loading, word checking, suggestions |
| **CommandLineServiceTests** | 15 | Argument parsing, help/safemode/file/quest/entry flags |
| **EditOpsTests** | 9 | Edit operations (tag generation + TryMutateWithRollback guard #2254) |
| **PropertyPanelTests** | 13 | FormatStrRef + IsEntryIdDuplicate/NextFreeEntryId duplicate-ID logic (#2253) |

**Running Tests**:
```bash
dotnet test Manifest/Manifest.Tests/
```

**Key Test Patterns**:
- Singleton instantiation verification
- Settings round-trip (save → load → compare)
- Corrupted JSON recovery
- Property range enforcement
- Cache invalidation on settings change

---

## See Also

- [Manifest](Manifest) - User documentation
- [Parley-Developer-Architecture](Parley-Developer-Architecture) - Parley architecture

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2026-06-07* <!-- PR #2410 (#2383 sprint, #2253): atomic JRL save (temp + AtomicFile.Replace) with once-per-session backup to ~/Radoub/Backups/ (no in-module .bak); OnEntryIdChanged bumps duplicate IDs to next free via IsEntryIdDuplicate/NextFreeEntryId; dead Ctrl+Shift+S stub removed; PropertyPanelTests 5→13. Undo/Redo deferred to Epic #2231. Prior PR #2316 (#2254 TryMutateWithRollback) -->

