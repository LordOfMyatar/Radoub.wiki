# Parley Developer: Testing Guide

Guide for writing and running tests in Parley.

---

## Table of Contents

- [Overview](#overview)
- [Running Tests](#running-tests)
- [Test Types](#test-types)
- [Controller Testing](#controller-testing)
- [Testing with DI and Mocks](#testing-with-di-and-mocks)
- [Writing New Tests](#writing-new-tests)
- [Common Patterns](#common-patterns)
- [Privacy and Security](#privacy-and-security)
- [Debugging Tests](#debugging-tests)
- [CI/CD Integration](#cicd-integration)
- [Best Practices](#best-practices)

---

## Overview

Parley uses **xUnit** for unit testing with **Avalonia.Headless** for GUI integration tests.

**Current Coverage** (as of 2026-06-07):
- **900 tests** (last verified in PR #2388 pre-merge sweep)
- Parser/GFF, Copy/Paste, Delete, Undo/Redo, Orphan Detection
- Controller unit tests (5 controller test classes)
- ScrapSerializationService tests (round-trip, persistence, migration)
- ScrapRestoreService tests (single/batch/subtree restore, validation)
- GameResourceService tests (graceful degradation, TLK handling, disposal)
- SoundFilterService tests (mono filter, text search, combined filters, edge cases)
- Plugin Security (sandbox, permissions, rate limiting)
- Settings, Logging, Script Services
- Flowchart conversion + FlowView/TreeView sync, reparent, panel viewmodel
- Drag/Drop validation (parity between TreeView and FlowView, validator unit tests)
- Tree management (refresh coordinator, navigation, selection, safe-node binding)
- Stress and edge-case tests (cascade delete, lazy loading, corruption, real-world round-trip)
- Property-panel integration tests (quest, script, speaker)
- GUI Headless tests

---

## Running Tests

### All Tests

```bash
cd Parley
dotnet test
```

### Specific Test Class

```bash
dotnet test --filter "FullyQualifiedName~DialogLoadingHeadlessTests"
```

### Specific Test Method

```bash
dotnet test --filter "FullyQualifiedName=Parley.Tests.GUI.DialogLoadingHeadlessTests.CreateDialog_InitializesCorrectly"
```

### With Verbose Output

```bash
dotnet test --logger "console;verbosity=detailed"
```

---

## Test Types

### Unit Tests (Service/Model Level)

**When to use**: Testing business logic, data models, services

**Attribute**: `[Fact]` or `[Theory]`

```csharp
[Fact]
public void SanitizePath_ReplacesUserProfileWithTilde()
{
    // Arrange
    var testPath = Path.Combine(_testUserProfile, "Parley", "Logs", "test.log");

    // Act
    var sanitized = UnifiedLogger.SanitizePath(testPath);

    // Assert
    Assert.StartsWith("~", sanitized);
    Assert.DoesNotContain(_testUserProfile, sanitized);
}
```

### Avalonia Headless Tests (GUI Integration)

**When to use**: Testing UI workflows, dialog loading, node creation

**Attribute**: `[AvaloniaFact]` or `[AvaloniaTheory]`

```csharp
[AvaloniaFact]
public void CreateDialog_InitializesCorrectly()
{
    var dialog = new Dialog();

    Assert.NotNull(dialog);
    Assert.NotNull(dialog.Entries);
    Assert.Empty(dialog.Entries);
}
```

**Key Differences**:
- Use `[AvaloniaFact]` instead of `[Fact]`
- Tests run in headless mode (no actual UI window)
- Avalonia application initialized automatically

#### Pumping dispatcher-posted work (auto-advance / TTS completion)

The Conversation Simulator posts follow-up work with `Dispatcher.UIThread.Post` (e.g. auto-advance after a `SpeakCompleted`). Under a plain `[Fact]` those callbacks never run. Use `[AvaloniaFact]` and pump them with `Dispatcher.UIThread.RunJobs()` after each step:

```csharp
[AvaloniaFact]
public void StopSpeaking_WhileSpeakingPcReply_DoesNotAdvance()
{
    var tts = new MockTtsService();                 // ctor-injectable ITtsService seam (#2523)
    var vm = new ConversationSimulatorViewModel(dialog, "t.dlg", tts);
    vm.StartConversation();
    vm.SelectReply(0); Dispatcher.UIThread.RunJobs();
    vm.StopSpeaking();  Dispatcher.UIThread.RunJobs();
    Assert.DoesNotContain("next entry", tts.SpokenTexts);
}
```

- `ConversationSimulatorViewModel` takes an optional `ITtsService? ttsService = null` so tests inject `MockTtsService` (DI otherwise resolves the real platform service).
- `MockTtsService.Stop()` fires `SpeakCompleted` like the Windows synthesizer; set `StopFiresCompleted = false` to model Piper's silent stop.
- See `ConversationSimulatorTtsStopTests`, `ConversationSimulatorBackNavigationTests`, `ConversationSimulatorAutoAdvanceTests` (#2523/#2524).

### Async Tests

**When to use**: Testing file I/O, async workflows

```csharp
[AvaloniaFact]
public async Task LoadDialog_SimpleFile_ParsesSuccessfully()
{
    var testFile = Path.Combine(_testFilesPath, "test1_link.dlg");
    var dialogService = new DialogFileService();

    var dialog = await dialogService.LoadFromFileAsync(testFile);

    Assert.NotNull(dialog);
    Assert.NotEmpty(dialog.Entries);
}
```

---

## Controller Testing

Controllers extracted during the Sprint 1-4 refactor have dedicated unit tests in `Parley.Tests/Controllers/`.

### Test Files

| Test Class | Controller Under Test |
|------------|----------------------|
| EditMenuControllerTests | EditMenuController |
| FileMenuControllerTests | FileMenuController |
| QuestUIControllerTests | QuestUIController |
| SpeakerVisualControllerTests | SpeakerVisualController |
| TreeViewUIControllerTests | TreeViewUIController |

### Controller Test Pattern

Controllers accept dependencies via constructor, making them testable with mocks:

```csharp
[Fact]
public void Constructor_ValidArgs_CreatesInstance()
{
    // Arrange
    var mockWindow = new MockWindow();
    var mockSettings = new MockSettingsService();

    // Act
    var controller = new SpeakerVisualController(
        mockWindow,
        mockSettings,
        () => false);  // isPopulatingProperties callback

    // Assert
    Assert.NotNull(controller);
}
```

### What Controllers Test

- Constructor validation (valid args, null args)
- Method behavior with mock dependencies
- State changes from UI interactions
- Edge cases (no TreeView control, null selection, etc.)

---

## Testing with DI and Mocks

### Mock Service Implementations

Mock implementations exist for DI-registered service interfaces, enabling controller and integration testing without real services:

| Mock | Interface |
|------|-----------|
| MockSettingsService | ISettingsService |
| MockDialogContextService | IDialogContextService |
| MockScriptService | IScriptService |
| MockPortraitService | IPortraitService |
| MockJournalService | IJournalService |
| MockGameDataService | IGameDataService |
| MockImageService | IImageService |
| MockTtsService | ITtsService |

### Creating Mock Services

Mock services implement the interface with minimal behavior:

```csharp
public class MockSettingsService : ISettingsService
{
    public string ModulePath { get; set; } = "";
    public string BaseGamePath { get; set; } = "";
    // ... minimal property implementations
}
```

### Testing Services with DI

For integration tests that need the full DI container:

```csharp
[Fact]
public void ServiceResolution_AllCoreServices_Resolve()
{
    var services = new ServiceCollection();
    services.AddSingleton<ISettingsService>(new MockSettingsService());
    // ... register test services
    var provider = services.BuildServiceProvider();

    var settings = provider.GetRequiredService<ISettingsService>();
    Assert.NotNull(settings);
}
```

---

## Writing New Tests

### Step 1: Choose Test Type

| Scenario | Test Type | Attribute |
|----------|-----------|-----------|
| Business logic | Unit Test | `[Fact]` |
| Controller behavior | Unit Test | `[Fact]` |
| Dialog loading | Headless Test | `[AvaloniaFact]` |
| File operations | Async Test | `[Fact]` + `async Task` |
| UI interaction | Headless Test | `[AvaloniaFact]` |

### Step 2: Create Test File

**Location**:
- `Parley.Tests/` - Standard service/model tests
- `Parley.Tests/Controllers/` - Controller tests
- `Parley.Tests/GUI/` - Headless tests
- `Parley.Tests/Integration/` - Property-panel integration tests
- `Parley.Tests/Services/` - Service-layer focused tests
- `Parley.Tests/Mocks/` - Mock service implementations

Plugin Security tests live alongside the standard tests (no dedicated `Security/` folder); search for `Security` in test class names.

**Naming Convention**:
- Class: `<Feature>Tests.cs`
- Method: `<Scenario>_<Expected>`

### Step 3: Write Test

```csharp
using Avalonia.Headless.XUnit;
using DialogEditor.Models;
using Xunit;

namespace Parley.Tests.GUI
{
    public class MyFeatureHeadlessTests
    {
        [AvaloniaFact]
        public void Scenario_ExpectedBehavior()
        {
            // Arrange
            // Act
            // Assert
        }
    }
}
```

---

## Common Patterns

### Dialog Creation

```csharp
private Dialog CreateSimpleDialog()
{
    var dialog = new Dialog();

    var entry = dialog.CreateNode(DialogNodeType.Entry);
    entry!.Text.Add(0, "Test Entry");
    dialog.AddNodeInternal(entry, DialogNodeType.Entry);

    var entryPtr = dialog.CreatePtr();
    entryPtr!.Type = DialogNodeType.Entry;
    entryPtr.Node = entry;
    entryPtr.Index = 0;
    dialog.Starts.Add(entryPtr);

    return dialog;
}
```

### Test Data Setup with Cleanup

```csharp
public class MyTests : IDisposable
{
    private readonly string _testDirectory;

    public MyTests()
    {
        _testDirectory = Path.Combine(
            Path.GetTempPath(),
            $"ParleyTests_{Guid.NewGuid()}"
        );
        Directory.CreateDirectory(_testDirectory);
    }

    public void Dispose()
    {
        if (Directory.Exists(_testDirectory))
        {
            try { Directory.Delete(_testDirectory, true); }
            catch { /* Ignore cleanup errors */ }
        }
    }
}
```

### Skip If File Missing

```csharp
[AvaloniaFact]
public async Task LoadDialog_File_ParsesCorrectly()
{
    var testFile = Path.Combine(_testFilesPath, "test.dlg");

    if (!File.Exists(testFile))
        return; // Skip if test file missing

    var dialog = await dialogService.LoadFromFileAsync(testFile);
    Assert.NotNull(dialog);
}
```

---

## Privacy and Security

### No Real Usernames

```csharp
// Bad
[InlineData("C:\\Users\\RealName\\Documents\\file.txt")]

// Good
[InlineData("~\\Documents\\file.txt")]
```

### Use Environment Variables

```csharp
var userProfile = Environment.GetFolderPath(Environment.SpecialFolder.UserProfile);
var testPath = Path.Combine(userProfile, "Parley", "test.dlg");
```

### Sanitize Path Assertions

```csharp
Assert.StartsWith("~", sanitized);
Assert.DoesNotContain(userProfile, sanitized);
```

---

## Debugging Tests

### Debug Single Test in IDE

1. Set breakpoint in test method
2. Right-click test in Test Explorer
3. Select "Debug Test"

### View Test Output

```bash
dotnet test --logger "console;verbosity=detailed"
```

### Common Issues

**TypeLoadException in Headless tests**
- Ensure `Avalonia.Headless.XUnit` version matches main Avalonia version

**Test file not found**
- Use robust path resolution with `Directory.GetCurrentDirectory()`
- Or skip test if file missing

---

## CI/CD Integration

Tests run automatically on PR creation via GitHub Actions:

```yaml
- name: Run Tests
  run: dotnet test --logger "console;verbosity=minimal"
```

**Requirements**:
- All tests must pass before PR merge
- Test execution time < 30s for full suite
- No flaky tests (tests that randomly fail)

---

## Best Practices

### DO

- Write tests before fixing bugs (TDD for bug fixes)
- Keep tests fast (< 2s per test)
- Use descriptive test names
- Test edge cases and error conditions
- Clean up test data in `Dispose()`
- Use Arrange/Act/Assert pattern
- Use mock services for controller tests
- Test controllers independently of UI

### DON'T

- Test implementation details (test behavior, not internals)
- Use real user paths/names in test data
- Create dependencies between tests
- Skip assertions (every test must assert something)
- Test framework code (test your logic, not xUnit/Avalonia)
- Instantiate real services when mocks suffice

---

## Test Categories

| Category | Files | Description |
|----------|-------|-------------|
| Parser/GFF | `GffParserTests`, `BasicParserTests` | Binary format parsing |
| Copy/Paste | `CopyPasteTests`, `DialogClipboardServiceTests` | Clipboard operations |
| Delete | `DeleteOperationTests`, `DeleteDeepTreeTests`, `CascadeDeleteStressTests` | Node deletion + stress |
| Orphan | `OrphanNodeTests`, `OrphanNodeCleanupTests` | Orphan detection |
| Undo/Redo | `UndoRedoTests`, `UndoStackLimitTests` | State management |
| Controllers | `Controllers/*ControllerTests` (5 files) | UI controller logic |
| Scrap | `ScrapSerializationServiceTests`, `ScrapRestoreServiceTests` | Scrap persistence, restoration |
| Game Resources | `GameResourceServiceTests` | Resource resolution, TLK, disposal |
| Security | Tests with `Security` in class name | Plugin sandbox, permissions, rate limiting |
| Flowchart | `Flowchart*Tests`, `DialogToFlowchartConverterTests`, `FlowViewTreeViewSyncTests`, `FlowchartReparentTests`, `FlowchartPanelViewModelTests`, `FlowchartNodeWidthViewModelTests` | Visual conversion + sync |
| Drag/Drop | `DragDropTests`, `DragDropValidationTests`, `DragDropParityIntegrationTests`, `DialogDragDropValidatorTests`, `DialogDragDropTopologyTests` (#2109), `DropZoneHeightTests` (#2382), `PropertyFlushGuardTests` (#2382) | Drop validation, TreeView/FlowView parity, topology helpers, expanded-thread drop zone, reparent flush guard |
| Tree | `TreeRefreshCoordinatorTests`, `TreeNavigationManagerTests`, `TreeSelectionKeyTests`, `TreeViewSafeNodeBindingTests` | Tree-state coordination |
| Stress / Edge | `DlgStressTests`, `DlgEdgeCaseTests`, `DlgCorruptionTests`, `DlgCrossToolTests`, `DlgRealWorldRoundTripTests`, `LazyLoadingPerformanceTests` | Hardening |
| Integration | `Integration/PropertyPanelIntegrationTests`, `QuestPropertiesTests`, `ScriptPropertiesTests`, `SpeakerPropertiesTests` | Property-panel integration |
| GUI | `GUI/*Tests` | Headless UI tests |
| Services | Various `*ServiceTests`, `Services/ModuleDirectoryResolverTests`, `CommandLineServiceTests`, `ScriptServiceCacheTests`, `DialogSaveServiceTests` | Service layer |
| Window/UI | `WindowLifecycleManagerTests`, `SafeControlFinderTests`, `PanelWidthClamperTests`, `UISettingsServiceNodeWidthTests` | Window/UI plumbing |

---

## See Also

- [Parley-Developer-Architecture](Parley-Developer-Architecture) - Code organization
- [Parley-Developer-Delete-Behavior](Parley-Developer-Delete-Behavior) - Delete operation details

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2026-07-08* <!-- PR #2652 (#2523/#2524): documented dispatcher-pumping pattern (RunJobs) for auto-advance/TTS-completion VM tests + ITtsService ctor seam + MockTtsService.StopFiresCompleted; added ConversationSimulator{TtsStop,BackNavigation,AutoAdvance}Tests (909 passed). Prior 2026-06-07: verified test count against PR #2388 pre-merge run (900 passed); added DialogDragDropTopologyTests/DropZoneHeightTests/PropertyFlushGuardTests/SettingsPathMigrationTests -->

