# Parley Developer: Scrap System

Scrap storage for deleted nodes with batch tracking for subtree restoration.

---

## Table of Contents

- [Overview](#overview)
- [Scrap Storage](#scrap-storage)
- [Batch Tracking](#batch-tracking)
- [Deletion Process](#deletion-process)
- [ScrapManager API](#scrapmanager-api)
- [Restoration Process](#restoration-process)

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

- **Visible entries**: Only `IsBatchRoot == true` entries shown
- **Child indicator**: `[+N]` suffix shows descendant count
- **Restore**: Clicking restore on batch root restores entire subtree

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

    // Restore entire batch (subtree)
    public RestoreResult RestoreBatchFromScrap(string entryId, Dialog dialog,
        TreeViewSafeNode? selectedParent, IndexManager indexManager);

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
    participant IM as IndexManager

    UI->>VM: RestoreFromScrap(entryId, parent)
    VM->>SM: GetNodeFromScrap(entryId)
    SM-->>VM: DialogNode
    VM->>VM: Validate type compatibility
    VM->>VM: Add to Entries/Replies
    VM->>VM: Create pointer from parent
    VM->>IM: RecalculatePointerIndices
    VM->>SM: RemoveFromScrap (after success)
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

## See Also

- [Parley-Developer-Architecture](Parley-Developer-Architecture) - Overall code organization
- [Parley-Developer-Delete-Behavior](Parley-Developer-Delete-Behavior) - Delete operations
- [Parley-Developer-CopyPaste](Parley-Developer-CopyPaste) - Clipboard operations

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2025-12-20*
