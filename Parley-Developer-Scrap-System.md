# Parley Developer: Scrap System

Scrap storage for deleted nodes with batch tracking for subtree restoration.

---

## Table of Contents

- [Overview](#overview)
- [Scrap Storage](#scrap-storage)
- [Batch Tracking](#batch-tracking)
- [Deletion Process](#deletion-process)
- [ScrapManager Decomposition](#scrapmanager-decomposition-v01149)
- [ScrapManager API](#scrapmanager-api)
- [Restoration Process](#restoration-process)
- [Role Swap](#role-swap)

---

## Overview

The Scrap System prevents accidental data loss in complex conversations. When users delete nodes, the entire subtree is saved to the Scrap Tab for potential restoration.

**Why this approach?**
Complex dialog trees have non-obvious dependencies. The scrap system gives users a safety net - deleted content can be reviewed and restored if needed.

### Ctrl+Z vs Scrap

| Feature | Undo (Ctrl+Z) | Scrap Tab |
|---------|---------------|-----------|
| Restores | Entire delete operation | Individual nodes |
| Scope | Most recent operations | Any past deletion |
| Structure | Exact original hierarchy | Choose target parent |
| Persistence | Session only | Across restarts |

---

## Scrap Storage

### Design Philosophy

Scrap is stored in user preferences (`~/Radoub/Parley/Cache/scrap.json`), not in `.dlg` files.

**Benefits**:
- Aurora-compatible - .dlg files remain clean
- Per-file scrap - Each dialog has own entries
- Persistent - Survives app restarts
- Metadata - Stores hierarchy info
- Batch tracking - Subtrees restore together

### Storage Format

**Location**: `~/Radoub/Parley/Cache/scrap.json`

```json
{
  "entries": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "filePath": "~/my_dialog.dlg",
      "timestamp": "2025-11-15T10:30:00Z",
      "operation": "deleted",
      "nodeType": "Entry",
      "nodeText": "[Owner] \"Hello there!\"",
      "speaker": "Owner",
      "originalIndex": 3,
      "nestingLevel": 2,
      "parentNodeText": "[Owner] \"Greetings!\"",
      "serializedNode": "{...full DialogNode JSON...}",
      "deletionBatchId": "batch-guid-here",
      "parentEntryId": null,
      "childCount": 2,
      "isBatchRoot": true
    }
  ]
}
```

---

## Batch Tracking

When deleting a node with children, all nodes are stored with a shared `DeletionBatchId`. This enables:

1. **Unified display**: Only batch roots shown in UI (child count displayed as `[+N]`)
2. **Subtree restoration**: Restoring batch root restores entire subtree
3. **Orphan consolidation**: Link-orphaned nodes added to same batch

### Batch Fields

| Field | Description |
|-------|-------------|
| `deletionBatchId` | Groups nodes deleted together |
| `parentEntryId` | Links to parent within batch (null for root) |
| `childCount` | Number of descendants in batch |
| `isBatchRoot` | True for the root of the deletion batch |

### UI Behavior

The Scrap Tab displays entries in a **TreeView** with expandable hierarchy:

- **TreeView display**: Batch roots shown at top level, children nested underneath
- **Expandable**: Click arrow to expand/collapse subtree
- **Selective restore**: Restore any node (not just batch root) along with its children
- **Child indicator**: `[+N]` suffix shows descendant count on collapsed nodes

| Button | Action |
|--------|--------|
| Restore | Restores selected node and its children to dialog tree |
| Swap Roles | Swaps NPC↔PC types for selected subtree |
| Clear All | Removes all scrap entries |

### Children Property

Each `ScrapEntry` has a runtime `Children` collection for TreeView binding:

```csharp
[JsonIgnore]
public ObservableCollection<ScrapEntry> Children { get; } = new();

[JsonIgnore]
public bool IsExpanded { get; set; } = false;
```

The hierarchy is built on file load by `BuildChildrenRecursive()` in ScrapManager.

---

## Deletion Process

```mermaid
sequenceDiagram
    participant VM as MainViewModel
    participant NOM as NodeOperationsManager
    participant SM as ScrapManager

    VM->>NOM: DeleteNode(X)
    NOM->>NOM: CollectNodeAndChildren
    NOM->>SM: AddToScrap (BEFORE delete)
    NOM->>NOM: DeleteNodeRecursive
    NOM->>NOM: RecalculatePointerIndices
```

### CollectNodeAndChildren

Recursively collects node and descendants for scrap:

```csharp
private void CollectNodeAndChildren(DialogNode node, List<DialogNode> collected, ...)
{
    collected.Add(node);

    // Recurse into children (skip links - they're terminal)
    foreach (var ptr in node.Pointers)
    {
        if (ptr.Node != null && !ptr.IsLink && !collected.Contains(ptr.Node))
            CollectNodeAndChildren(ptr.Node, collected, ...);
    }
}
```

**Key Point**: Links (`IsLink=true`) are NOT collected - they're back-references, not children.

---

## ScrapManager Decomposition (v0.1.149+)

ScrapManager was decomposed (#1271) into focused sub-services:

```mermaid
graph TD
    SM[ScrapManager] --> SSS[ScrapSerializationService]
    SM --> SRS[ScrapRestoreService]
    SRS --> SSS
```

| Component | Responsibility |
|-----------|----------------|
| **ScrapManager** | Coordinator - delegates to sub-services, manages ScrapEntries collection |
| **ScrapSerializationService** | JSON persistence, deserialization, migration of scrap data |
| **ScrapRestoreService** | Node restoration logic (single node and subtree) |

**ScrapSerializationService** handles:
- Reading/writing `scrap.json` with configured `JsonSerializerOptions`
- Data migration between scrap format versions
- `BuildChildrenRecursive()` hierarchy construction on load

**ScrapRestoreService** handles:
- `RestoreSingleNode()` - Restore one node to dialog tree
- `RestoreSubtreeFromScrap()` - Restore node and all children
- Type compatibility validation
- Pointer index recalculation after restoration

ScrapManager remains the public API - callers do not interact with sub-services directly.

---

## ScrapManager API

```csharp
public class ScrapManager
{
    // Add nodes to scrap (returns batchId for chaining)
    public string AddToScrap(string filePath, List<DialogNode> nodes,
        string operation = "deleted",
        Dictionary<DialogNode, (int level, DialogNode? parent)>? hierarchyInfo = null,
        string? existingBatchId = null);

    // Retrieve entry metadata
    public ScrapEntry? GetEntryById(string entryId);

    // Retrieve node without removing
    public DialogNode? GetNodeFromScrap(string entryId);

    // Restore single node
    public RestoreResult RestoreFromScrap(string entryId, Dialog dialog,
        TreeViewSafeNode? selectedParent, IndexManager indexManager);

    // Restore node and its children (subtree)
    public RestoreResult RestoreSubtreeFromScrap(string entryId, Dialog dialog,
        TreeViewSafeNode? selectedParent, IndexManager indexManager);

    // Swap NPC↔PC roles for entry and descendants
    public bool SwapRoles(ScrapEntry entry);

    // Remove after successful restoration
    public void RemoveFromScrap(string entryId);

    // Remove entire batch
    public void RemoveBatchFromScrap(string batchId);

    // Batch helpers
    public List<ScrapEntry> GetBatchEntries(string batchId);
    public ScrapEntry? GetBatchRoot(string batchId);

    // Clear all scrap for file
    public void ClearScrapForFile(string filePath);

    // Clear all scrap
    public void ClearAllScrap();

    // Get entries for file (filtered to batch roots only)
    public List<ScrapEntry> GetScrapForFile(string filePath);

    // Events
    public event EventHandler<int>? ScrapCountChanged;
}
```

---

## Restoration Process

```mermaid
sequenceDiagram
    participant UI as Scrap Tab
    participant VM as MainViewModel
    participant SM as ScrapManager
    participant SRS as ScrapRestoreService
    participant IM as IndexManager

    UI->>VM: RestoreFromScrap(entryId, parent)
    VM->>SM: RestoreSubtreeFromScrap(entryId, dialog, parent)
    SM->>SRS: RestoreSingleNode(entry, dialog, parent, indexManager)
    SRS->>SRS: Validate type compatibility
    SRS->>SRS: Add to Entries/Replies
    SRS->>SRS: Create pointer from parent
    SRS->>IM: RecalculatePointerIndices
    SRS-->>SM: RestoreResult
    SM->>SM: RemoveFromScrap (after success)
    SM-->>VM: RestoreResult
    VM->>VM: RefreshTreeView
```

### Validation

**Type Compatibility**:
```csharp
if (parentNode.Type == restoredNode.Type)
{
    StatusMessage = "Cannot restore {type} under {type}";
    return false;
}
```

**ROOT Restoration**:
```csharp
if (parent is TreeViewRootNode)
{
    if (restoredNode.Type != DialogNodeType.Entry)
    {
        StatusMessage = "Only Entry nodes can be restored to ROOT";
        return false;
    }
}
```

### Transaction Safety

Node only removed from scrap AFTER successful restoration:
1. Validation runs BEFORE changes
2. If validation fails, scrap entry preserved
3. Only on success: `RemoveFromScrap(entryId)`

---

## Role Swap

The Swap Roles feature allows converting NPC↔PC before restoring, useful when dialog roles were accidentally mixed up.

### How It Works

1. User selects a scrap entry in the TreeView
2. Clicks "Swap Roles" button
3. ScrapManager recursively swaps node types for selected entry and all descendants

```csharp
public bool SwapRoles(ScrapEntry entry)
{
    SwapEntryRole(entry);
    foreach (var child in entry.Children)
        SwapRoles(child);  // Recursive
    return true;
}

private void SwapEntryRole(ScrapEntry entry)
{
    var node = GetNodeFromScrap(entry.Id);
    if (node == null) return;

    // Swap Entry ↔ Reply
    node.Type = node.Type == DialogNodeType.Entry
        ? DialogNodeType.Reply
        : DialogNodeType.Entry;

    // Update display text prefix
    entry.NodeType = node.Type.ToString();
    entry.NodeText = UpdateTextPrefix(entry.NodeText, node.Type);

    // Re-serialize
    entry.SerializedNode = JsonSerializer.Serialize(node);
}
```

### Use Case

When building conversations, users sometimes accidentally:
- Create NPC dialog as PC responses
- Create PC responses as NPC dialog

Rather than manually recreating the content, swap roles fixes the node types while preserving the text and structure.

---

## See Also

- [Parley-Developer-Architecture](Parley-Developer-Architecture) - Overall code organization
- [Parley-Developer-Delete-Behavior](Parley-Developer-Delete-Behavior) - Delete operations
- [Parley-Developer-CopyPaste](Parley-Developer-CopyPaste) - Clipboard operations

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2026-06-24* <!-- re-verified (PR #2586 post-merge sweep): no changes to Scrap services since 2026-04-19 (git log empty) -->

