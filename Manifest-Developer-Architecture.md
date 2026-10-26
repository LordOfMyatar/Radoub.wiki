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
- [Undo/Redo](#undoredo)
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

### SpellCheckService (shared — not Manifest-local)

Lives in `Radoub.UI/Services/SpellCheckService.cs`, with its editor control at
`Radoub.UI/Controls/SpellCheckTextBox.cs`. Manifest consumes both; it holds no local copy.
The Manifest and Parley duplicates were removed in PR #2593 (#2551), leaving the single
`Radoub.UI` implementation. `Manifest.Tests/SpellCheckServiceTests.cs` still covers the
behavior Manifest depends on.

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

### JournalFieldEditor / JournalStructuralCommands

Added by the undo/redo sprint (#2231 S3, PR #2469). `JournalFieldEditor` handles
field-level edits and the focused-edit revert path; `JournalStructuralCommands` supplies the
undoable add, delete, and reorder operations for categories and entries. Both sit in
`Manifest/Services/` and feed the shared `Radoub.UI.Undo` `UndoRedoManager` — see the
Undo/Redo section below.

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
    MW->>MW: CommitFocusedEdit() (push focused text edit to model, #2461)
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
    MW->>MW: ExecuteStructural(AddCategoryCommand)
    MW->>JRL: Categories.Add(newCategory)
    MW->>MW: UpdateTree() (via wrapper)
    Note over MW: If UpdateTree throws,<br/>command is undone (model rolled back)<br/>and not recorded (#2254 preserved)
    MW->>MW: MarkDirty()
    MW->>MW: SelectNewCategory()
    MW->>MW: Focus CategoryNameBox
```

**Undo + rollback (#2231, #2254)**: Add routes through `AddCategoryCommand` via `ExecuteStructural`, which wraps it in a `RefreshingCommand`. That wrapper preserves the #2254 discipline: if `UpdateTree` throws on Do(), the add is undone (model rolled back) and the command returns false so it is not recorded — a failed refresh can never leave the model dirty behind a half-rendered tree. (`TryMutateWithRollback<T>` remains as a tested helper but is no longer on the add path.)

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
    MW->>MW: ExecuteStructural(AddEntryCommand)
    MW->>Cat: Entries.Add(newEntry)
    MW->>MW: UpdateTree() (via wrapper)
    Note over MW: Undone + not recorded<br/>if UpdateTree throws (#2254 preserved)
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
    MW->>MW: _selectedItem = null
    alt Category selected
        MW->>MW: ExecuteStructural(DeleteCategoryCommand)
    else Entry selected
        MW->>MW: ExecuteStructural(DeleteEntryCommand)
    end
    Note over MW: command removes item (records index),<br/>wrapper rebuilds tree + panel
    MW->>MW: MarkDirty()
```

Add and delete are routed through undoable commands (#2231): `ExecuteStructural` wraps the command so Do/Undo/Redo rebuild the tree and panel. Delete records the original index so undo restores the item to its prior position.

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
2. Text fields commit on LostFocus / save; combos, numerics, and the End checkbox commit on their change event
3. Check `_isUpdatingPanel` to prevent feedback loops
4. Compare old vs new value
5. Update model if changed via the pure `JournalFieldEditor` kernel (returns whether it changed)
6. Mark dirty, update tree display, and record a whole-field undo step

**Commit kernel (#2461)**: text-field commits route through `Manifest.Services.JournalFieldEditor` (`ApplyEntryText`/`ApplyCategoryName`/`ApplyCategoryTag`/`ApplyCategoryComment`) — pure functions that write the value and return whether it changed. The same kernel runs on LostFocus AND on `CommitFocusedEdit()` (called at the top of `SaveFile`), so saving while a text box still has focus persists the visible value instead of reverting (the #2461 data-loss bug). Typing also marks the document dirty immediately (TextChanged) so the close guard sees unsaved edits before focus leaves.

**Duplicate entry-ID handling (#2253)**: `OnEntryIdChanged` resolves a collision by bumping to the next free ID rather than reverting the edit. Two pure helpers (static, unit-tested via `MainWindow.X`):

- `IsEntryIdDuplicate(category, editing, proposedId)` — true if another entry in the same category already uses `proposedId` (the entry being edited never counts against itself).
- `NextFreeEntryId(category, editing, proposedId)` — increments `proposedId` by 1 until free.

Entries are spaced by 100 on add, so a +1 bump drops the moved entry just after the colliding one (or fills a gap) — better UX than rejecting the input. The box is updated to the resolved ID with `_isUpdatingPanel` guarded, and the status bar reports the substitution.

---

## Undo/Redo

Wired in #2231 Sprint 3 (#2253). Lives in `MainWindow.Undo.cs`. Uses the shared `Radoub.UI.Undo.UndoRedoManager` + `RecordedFieldEditCommand<T>` plus Manifest-local structural commands.

**Policy**: Manifest is a writing tool, but every editable field records **one whole-field document undo step per focus session** — matching what Parley already does for dialogue prose. There is no native per-character undo: Ctrl+Z reverts the whole previous committed value of a field, not character-by-character.

| Edit | Undo mechanism |
|------|----------------|
| Category name / tag / comment, entry text | Whole-field via `RecordedFieldEditCommand<string>`; baseline snapshotted on GotFocus (from the box's displayed text), recorded on LostFocus / `CommitFocusedEdit` |
| Category priority / XP, entry ID / End | `RecordedFieldEditCommand<T>`; old value captured before the model mutation in the change handler |
| Add / delete category or entry | `AddCategoryCommand` / `DeleteCategoryCommand` / `AddEntryCommand` / `DeleteEntryCommand` (`Manifest.Services.JournalStructuralCommands`) — delete records the original index for restore; returns false from `Do()` when the target is absent (refuse-to-push) |

**Key implementation points (and the UAT bugs they fix)**:

- **Tunnel key handler.** Ctrl+Z/Y is attached via `AddHandler(KeyDownEvent, OnWindowKeyDown, RoutingStrategies.Tunnel, handledEventsToo: true)`, NOT a bubbling AXAML `KeyDown=`. A focused `ComboBox`/`NumericUpDown` consumes Ctrl+Z on the bubbling route, so priority/XP/ID/End undo silently did nothing until the handler tunneled.
- **Baseline from the box, not the model.** Text-field undo snapshots `box.Text` on GotFocus. Reading `model.GetDefault()` is wrong for TLK-resolved names (GetDefault is empty while the box shows resolved text), which made undo blank the field.
- **Field undo repaints the panel only.** `OnUndoClick`/`OnRedoClick` do not rebuild the tree; the field command setter calls `UpdatePropertyPanel()` (skipped on the initial Execute via a `firstDo` flag so it doesn't reset the caret mid-edit). A blanket `UpdateTree()` cleared the TreeView selection and blanked the panel. Structural commands DO rebuild the tree (selection legitimately changes).
- **Per-document history.** `ClearUndo()` is called on file open and new-journal so undo never crosses documents.
- **Refresh-rollback preserved.** `RefreshingCommand` wraps structural commands: if the tree refresh throws on Do(), the inner command is undone and Do() returns false (not recorded) — the #2254 mutate→refresh→rollback discipline.
- **Re-entrancy / bind-time guards.** `_suppressUndo` stops undo-driven setters from re-recording; `_isUpdatingPanel` stops bind-time change events (during repopulate) from recording.

```mermaid
sequenceDiagram
    participant User
    participant MW as MainWindow (tunnel KeyDown)
    participant UM as UndoRedoManager
    participant Cmd as RecordedFieldEditCommand / structural cmd

    User->>MW: Ctrl+Z
    MW->>MW: CommitFocusedEdit() (commit in-progress text)
    MW->>UM: Undo()
    UM->>Cmd: Undo() (restore old value / re-insert at index)
    Cmd->>MW: field cmd → UpdatePropertyPanel() (keep selection)<br/>structural cmd → UpdateTree()
    MW->>MW: MarkDirty(); RefreshUndoMenu()
```

The Undo/Redo menu items (`UndoMenuItem`/`RedoMenuItem`) have no static `IsEnabled` — `RefreshUndoMenu()` sets enablement + "Undo {description}" hint text on every `StateChanged`. (Static `IsEnabled="False"` would trip the repo dead-stub lint, #2362.)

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
| Ctrl+S | Save file (commits the focused text edit first, #2461) |
| Ctrl+Z | Undo (whole-field / structural; tunnel handler) |
| Ctrl+Y | Redo |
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
| **JournalFieldEditorTests** | 9 | Pure text-commit kernel (apply name/tag/comment/entry-text, change detection) (#2461) |
| **JournalStructuralCommandTests** | 7 | Add/delete category+entry undo commands: Do/Undo/Redo, index preservation, refuse-to-push (#2253/#2231) |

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

*Page freshness: 2026-07-20* <!-- reviewed against source in PR #2669 post-merge. Two corrections: (1) the SpellCheckService section presented it as a Manifest service, but PR #2593 (#2551) consolidated the Manifest and Parley copies into the single Radoub.UI implementation — Manifest holds none; (2) added JournalFieldEditor and JournalStructuralCommands, present in Manifest/Services since PR #2469 but undocumented. PR #2663 changed Manifest's title bar (shared GetTitle now emits "ToolName - filename.ext") and added Help > Documentation, but this page never described either surface, so nothing there went stale. | prior: PR #2469 (#2231 Sprint 3, #2253, #2461): Undo/Redo wired (whole-field per focus session via RecordedFieldEditCommand + structural Add/Delete commands; tunnel KeyDown; baseline from box.Text; field undo repaints panel only; per-document Clear; RefreshingCommand preserves #2254 rollback). #2461 focus-commit revert + dirty-on-type fixed via JournalFieldEditor kernel. #2253 closed (all parts). New tests: JournalFieldEditorTests (9), JournalStructuralCommandTests (7). Relique has same tunnel-key bug (#2470). Prior PR #2410 (#2253): atomic JRL save + dup-ID bump + Save As stub removed (Manifest has no Save As) -->

