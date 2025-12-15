# Parley Developer: Scrap System

Orphan detection and scrap storage for deleted nodes.

---

## Table of Contents

- [Overview](#overview)
- [What Are Orphans](#what-are-orphans)
- [Scrap Storage](#scrap-storage)
- [Deletion Process](#deletion-process)
- [Orphan Detection](#orphan-detection)
- [Link Preservation](#link-preservation)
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

## What Are Orphans

**Orphaned Nodes** are nodes that become unreachable after deletion:

### Simple Orphan

```mermaid
graph TB
    subgraph Before
        A1[Entry A - START] --> B1[Reply B]
        B1 --> C1[Entry C]
    end

    subgraph After["After Delete Reply B"]
        A2[Entry A - START]
        C2[Entry C - ORPHANED]
    end
```

Entry C is still in `dialog.Entries` but has no incoming pointers → **ORPHANED**

### Shared Node (NOT Orphaned)

```mermaid
graph TB
    A[Entry A - START] --> B[Reply B]
    B --> C[Entry C]
    A --> D[Reply D]
    D --> C

    style C fill:#51cf66
```

Delete Reply B → Entry C preserved (still linked from Reply D)

---

## Scrap Storage

### Design Philosophy

Scrap is stored in user preferences (`~/Parley/scrap.json`), not in `.dlg` files.

**Benefits**:
- Aurora-compatible - .dlg files remain clean
- Per-file scrap - Each dialog has own entries
- Persistent - Survives app restarts
- Metadata - Stores hierarchy info

### Storage Format

**Location**: `~/Parley/scrap.json`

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
      "serializedNode": "{...full DialogNode JSON...}"
    }
  ]
}
```

---

## Deletion Process

```mermaid
sequenceDiagram
    participant VM as MainViewModel
    participant NOM as NodeOperationsManager
    participant SM as ScrapManager
    participant ONM as OrphanNodeManager

    VM->>NOM: DeleteNode(X)
    NOM->>NOM: CheckForIncomingLinks
    NOM->>NOM: CollectNodeAndChildren
    NOM->>SM: AddToScrap (BEFORE delete)
    NOM->>NOM: DeleteNodeRecursive
    NOM->>NOM: RecalculatePointerIndices
    NOM->>ONM: RemoveOrphanedPointers
    NOM->>ONM: RemoveOrphanedNodes
    ONM->>SM: AddToScrap (orphaned nodes)
```

### CollectNodeAndChildren

Recursively collects node and descendants:

```csharp
private void CollectNodeAndChildren(DialogNode node, List<DialogNode> collected,
    Dictionary<DialogNode, (int level, DialogNode? parent)>? hierarchyInfo)
{
    collected.Add(node);

    // Store hierarchy metadata for scrap display
    if (hierarchyInfo != null)
        hierarchyInfo[node] = (level, parent);

    // Recurse into children (skip links)
    foreach (var ptr in node.Pointers)
    {
        if (ptr.Node != null && !ptr.IsLink && !collected.Contains(ptr.Node))
            CollectNodeAndChildren(ptr.Node, collected, hierarchyInfo, level + 1, node);
    }
}
```

**Key Points**:
- Links (`IsLink=true`) are NOT collected
- Hierarchy info tracks nesting level and parent
- Prevents duplicates

---

## Orphan Detection

### DeleteNodeRecursive

```csharp
private void DeleteNodeRecursive(DialogNode node)
{
    foreach (var ptr in node.Pointers.ToList())
    {
        if (ptr.Node != null)
        {
            var incomingLinks = LinkRegistry.GetLinksTo(ptr.Node);

            // Count links from OTHER parents
            var otherIncomingLinks = incomingLinks
                .Where(link => FindParentNode(link) != node)
                .Count();

            // Check if child is parent in IsLink=true
            var hasChildLinks = incomingLinks.Any(link => link.IsLink);

            if (otherIncomingLinks == 0 && !hasChildLinks)
            {
                // Safe to delete
                DeleteNodeRecursive(ptr.Node);
            }
            else
            {
                // PRESERVE - becomes orphaned
            }
        }
    }

    // Remove node from dialog lists
    dialog.Entries.Remove(node);
    // or dialog.Replies.Remove(node);
}
```

### Preservation Rules

| Condition | Action |
|-----------|--------|
| Multiple incoming links | PRESERVE (shared) |
| Has `IsLink=true` pointing to it | PRESERVE (parent) |
| No other references | DELETE |

---

## Link Preservation

### Parent-Child Link Detection

```csharp
var hasChildLinks = incomingLinks.Any(link => link.IsLink);

if (hasChildLinks)
{
    // PRESERVE - this node is a parent in link relationship
}
```

**Why Preserve Parents?**

Parent-child links (`IsLink=true`) represent "this node exists elsewhere". The parent must remain intact.

### Example

```
Conversation 1:
  Entry A → Reply B → Entry C (original)

Conversation 2:
  Entry D → Reply E (IsLink=true → Entry C)
```

If user deletes Entry D:
- Reply E is deleted
- Entry C is PRESERVED (parent in link)
- Entry C becomes orphaned but exists for restoration

---

## ScrapManager API

```csharp
public class ScrapManager
{
    // Add nodes to scrap
    public void AddToScrap(string filePath, List<DialogNode> nodes,
        string operation = "deleted",
        Dictionary<DialogNode, (int level, DialogNode? parent)>? hierarchyInfo = null);

    // Retrieve node without removing
    public DialogNode? GetNodeFromScrap(string entryId);

    // Remove after successful restoration
    public void RemoveFromScrap(string entryId);

    // Clear all scrap for file
    public void ClearScrapForFile(string filePath);

    // Clear all scrap
    public void ClearAllScrap();

    // Get count for file
    public int GetScrapCount(string filePath);

    // Get entries for file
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

## RemoveOrphanedPointers

Cleanup step after deletion:

```csharp
private void RemoveOrphanedPointers()
{
    // Clean Start pointers
    foreach (var start in dialog.Starts.ToList())
    {
        if (start.Node != null && !dialog.Entries.Contains(start.Node))
        {
            dialog.Starts.Remove(start);
        }
    }

    // Clean Entry pointers
    foreach (var entry in dialog.Entries)
    {
        foreach (var ptr in entry.Pointers.ToList())
        {
            var list = ptr.Type == Entry ? dialog.Entries : dialog.Replies;
            if (!list.Contains(ptr.Node))
            {
                entry.Pointers.Remove(ptr);
            }
        }
    }

    // Same for Reply pointers...
}
```

**Why Separate Step?**

Deletion can create orphaned pointers when:
- Shared node deleted from one branch
- Link target is deleted
- Parent-child link child is deleted

---

## Known Issues

### Scrap Persists Across "Save As"

When you "Save As" over the same filename, old scrap entries remain.

**Why**: Scrap keyed by file path, not file content.

**Workaround**: Click "Clear All" in Scrap Tab.

**Impact**: Low - primarily affects testing workflows.

---

## See Also

- [Parley-Developer-Architecture](Parley-Developer-Architecture) - Overall code organization
- [Parley-Developer-Delete-Behavior](Parley-Developer-Delete-Behavior) - Delete operations
- [Parley-Developer-CopyPaste](Parley-Developer-CopyPaste) - Clipboard operations

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2025-12-15*
