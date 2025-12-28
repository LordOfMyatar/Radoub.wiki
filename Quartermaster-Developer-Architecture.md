# Quartermaster Developer Architecture

Technical documentation for Quartermaster (Creature Editor) development.

---

## Overview

Quartermaster is a creature and inventory editor for Neverwinter Nights. It edits UTC (creature blueprint) and BIC (player character) files.

**Status**: Alpha (MVP complete)
**Current Version**: 0.9.14
**Dependencies**: Radoub.Formats, Radoub.UI

---

## Project Structure

```
CreatureEditor/
├── CHANGELOG.md
├── CLAUDE.md (tool-specific guidance)
├── CreatureEditor/
│   ├── App.axaml(.cs)
│   ├── Views/
│   │   ├── MainWindow.axaml(.cs)
│   │   ├── MainWindow.FileOps.cs      # File operations partial
│   │   ├── MainWindow.Inventory.cs    # Inventory population partial
│   │   └── Helpers/
│   │       └── DialogHelper.cs        # Common dialog helper
│   └── Services/
│       ├── CommandLineService.cs      # CLI argument parsing
│       ├── SettingsService.cs         # User preferences
│       └── ThemeManager.cs            # Theme switching
└── CreatureEditor.Tests/
    ├── CommandLineServiceTests.cs
    └── SettingsServiceTests.cs
```

---

## Architecture Patterns

### Partial Classes

MainWindow uses partial classes to keep code manageable:

| File | Lines | Purpose |
|------|-------|---------|
| MainWindow.axaml.cs | ~466 | Core window logic, event handlers |
| MainWindow.FileOps.cs | ~221 | Open/Save/Recent files |
| MainWindow.Inventory.cs | ~130 | Populate inventory from creature data |

**Pattern**: When MainWindow grows, extract focused functionality into new partials.

### Service Singleton Pattern

All services follow the same pattern:

```csharp
public class SettingsService : INotifyPropertyChanged
{
    private static readonly Lazy<SettingsService> _instance =
        new(() => new SettingsService());

    public static SettingsService Instance => _instance.Value;

    private SettingsService() { Load(); }
}
```

**Environment Override** for testing:
```csharp
// In test setup
Environment.SetEnvironmentVariable("CREATUREEDITOR_SETTINGS_DIR", testDir);
```

---

## Item Resolution Order

When loading creature inventory, items are resolved in this order:

```mermaid
flowchart TB
    Request[Find Item UTI] --> Module
    Module{Module Directory} -->|Found| Return[Load UTI]
    Module -->|Not Found| Override
    Override{Override Folder} -->|Found| Return
    Override -->|Not Found| HAK
    HAK{HAK Files} -->|Found| Return
    HAK -->|Not Found| BIF
    BIF{BIF via KEY} -->|Found| Return
    BIF -->|Not Found| Placeholder[Create Placeholder]
```

**Implementation** (MainWindow.Inventory.cs):

```csharp
private ItemViewModel CreateItemViewModel(InventoryItem item)
{
    // 1. Try module directory
    var localPath = Path.Combine(_moduleDirectory, item.InventoryRes + ".uti");
    if (File.Exists(localPath))
        return LoadFromFile(localPath);

    // 2-4. Try GameDataService (Override → HAK → BIF)
    var data = _gameDataService.FindResource(item.InventoryRes, ResourceTypes.Uti);
    if (data != null)
        return LoadFromData(data);

    // 5. Placeholder
    return CreatePlaceholder(item.InventoryRes);
}
```

---

## Shared Dependencies

### Radoub.Formats

| Component | Usage |
|-----------|-------|
| `UtcReader` / `UtcWriter` | Read/write creature files |
| `BicReader` / `BicWriter` | Read/write player character files |
| `UtiReader` / `UtiWriter` | Read/write item files |
| `GameDataService` | BIF/TLK/2DA lookups |
| `EquipmentSlots` | Slot ID constants |

### Radoub.UI

| Component | Usage |
|-----------|-------|
| `ItemListView` | Backpack DataGrid |
| `EquipmentSlotsPanel` | Equipment slot display |
| `ItemFilterPanel` | Backpack filtering |
| `ItemViewModelFactory` | Create ItemViewModels with resolved names |

---

## UI Layout

MainWindow 3-panel layout:

```
┌─────────────────────────────────────────────────────┐
│ Menu Bar                                             │
├─────────────────────────────────────────────────────┤
│ ┌─────────────┐ ┌─────────────────┐ ┌─────────────┐ │
│ │ Equipment   │ │ Backpack        │ │ Palette     │ │
│ │ Slots       │ │ (ItemListView)  │ │ (Future)    │ │
│ │             │ │                 │ │             │ │
│ │ [Head]      │ │ [Filter Panel]  │ │ [Categories]│ │
│ │ [Chest]     │ │ ┌─────────────┐ │ │ [Items]     │ │
│ │ [Boots]     │ │ │ Item Grid   │ │ │             │ │
│ │ ...         │ │ │             │ │ │             │ │
│ │             │ │ └─────────────┘ │ │             │ │
│ └─────────────┘ └─────────────────┘ └─────────────┘ │
├─────────────────────────────────────────────────────┤
│ Status Bar                                          │
└─────────────────────────────────────────────────────┘
```

---

## File Operations (MainWindow.FileOps.cs)

### Opening Files

```csharp
public async Task OpenFileAsync(string path)
{
    if (!await CheckUnsavedChangesAsync()) return;

    var extension = Path.GetExtension(path).ToLower();
    _currentCreature = extension switch
    {
        ".utc" => UtcReader.Read(path),
        ".bic" => BicReader.Read(path),
        _ => throw new NotSupportedException($"Unknown format: {extension}")
    };

    _currentFilePath = path;
    _moduleDirectory = Path.GetDirectoryName(path)!;
    PopulateFromCreature();
    UpdateRecentFiles(path);
}
```

### Saving Files

```csharp
public async Task SaveFileAsync()
{
    UpdateCreatureFromUI();

    var data = _currentCreature is BicFile bic
        ? BicWriter.Write(bic)
        : UtcWriter.Write(_currentCreature);

    await File.WriteAllBytesAsync(_currentFilePath, data);
    _hasUnsavedChanges = false;
}
```

---

## Testing

### Unit Tests (CreatureEditor.Tests)

```bash
dotnet test CreatureEditor/CreatureEditor.Tests
```

| Test Class | Tests | Coverage |
|------------|-------|----------|
| CommandLineServiceTests | 9 | Argument parsing |
| SettingsServiceTests | 12 | Property constraints, defaults |

### Integration Tests (Radoub.IntegrationTests)

```bash
dotnet test Radoub.IntegrationTests --filter "Category=Smoke&FullyQualifiedName~Quartermaster"
```

| Test | Purpose |
|------|---------|
| Launch_ShowsMainWindow | App starts without crash |
| OpenFile_DisplaysCreature | File loading works |
| Exit_Closes | Clean shutdown |

---

## Known Limitations

Current alpha limitations:

| Feature | Status | Issue |
|---------|--------|-------|
| Equipment slot display | Partial | Visual population incomplete |
| Item palette | Not implemented | #580 |
| Item editing | View-only | Future epic |
| Drag-drop equipment ↔ backpack | Not implemented | #580 |
| Creature stat editing | Not implemented | Future epic |

---

## Development Checklist

When adding features:

- [ ] Add to appropriate partial class or create new partial
- [ ] Follow existing service singleton pattern
- [ ] Add unit tests for services/logic
- [ ] Update CHANGELOG (Radoub level)
- [ ] Use Radoub.UI components for inventory UI

---

## Commit Conventions

Use `[Radoub]` prefix (changes tracked in Radoub CHANGELOG):

```bash
[Radoub] feat: Add equipment drag-drop (#XXX)
[Radoub] fix: Correct BIC corruption on save (#XXX)
```

---

## Related Documentation

- [Radoub.Formats](Radoub-Formats) - UTC, BIC, UTI parsers
- [Radoub.UI](Radoub-UI-Developer) - Shared inventory components
- [Radoub-Formats-UTC](Radoub-Formats-UTC) - UTC format details
- [Radoub-Formats-BIC](Radoub-Formats-BIC) - BIC format details

---

*Page freshness: 2025-12-27*
