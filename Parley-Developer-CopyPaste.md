# Parley Developer: Copy/Paste System

Clipboard operations architecture for dialog nodes.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Copy vs Cut](#copy-vs-cut)
- [Paste Operations](#paste-operations)
- [Deep Cloning](#deep-cloning)
- [Link Handling](#link-handling)
- [Type Validation](#type-validation)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

The Copy/Paste system manages clipboard operations for dialog nodes:

1. **Copy** - Clone node and descendants to clipboard
2. **Cut** - Copy + mark source for deletion
3. **Paste as Duplicate** - Create new nodes from clipboard
4. **Paste as Link** - Create pointer to existing node

**Key Services**:
- `DialogClipboardService` - Clipboard state and cloning
- `PasteOperationsManager` - Paste logic and validation
- `NodeCloningService` - Deep cloning with circular reference detection

---

## Architecture

```mermaid
graph TB
    subgraph Clipboard["DialogClipboardService"]
        ON[_originalNode]
        CN[_copiedNode]
        WC[_wasCut]
        SD[_sourceDialog]
    end

    subgraph Operations
        Copy[CopyNode]
        Cut[CutNode]
        PAD[PasteAsDuplicate]
        PAL[PasteAsLink]
    end

    Copy --> ON
    Copy --> CN
    Cut --> ON
    Cut --> CN
    Cut --> WC

    PAD --> CN
    PAL --> ON
```

### Service Responsibilities

**DialogClipboardService**:
- `_originalNode` - Reference to original for PasteAsLink
- `_copiedNode` - Cloned node for PasteAsDuplicate
- `_wasCut` - Deletion flag
- `_sourceDialog` - Source dialog reference

**PasteOperationsManager**:
- Type validation (Entry↔Reply alternation)
- ROOT handling (NPC Reply → Entry conversion)
- Index recalculation after paste

---

## Copy vs Cut

Both operations create clones:

```csharp
// Copy
_originalNode = node;           // For PasteAsLink
_copiedNode = CloneNode(node);  // For PasteAsDuplicate
_wasCut = false;

// Cut
_originalNode = node;
_copiedNode = CloneNode(node);
_wasCut = true;                 // Marks source for deletion
```

**Benefits**:
- Consistent behavior
- PasteAsLink works with Copy
- PasteAsLink blocked after Cut (source deleted)

---

## Paste Operations

### Paste as Duplicate (Ctrl+V)

Creates **new nodes** from `_copiedNode`:

```mermaid
sequenceDiagram
    participant VM as MainViewModel
    participant POM as PasteOperationsManager
    participant IM as IndexManager

    VM->>POM: PasteAsDuplicate(parent)
    POM->>POM: Validate type compatibility
    alt ROOT
        POM->>POM: Convert NPC Reply → Entry
        POM->>POM: Add to dialog.Entries
        POM->>POM: Create start pointer
    else Parent Node
        POM->>POM: Add to Entries/Replies
        POM->>POM: Create pointer from parent
    end
    POM->>IM: RecalculatePointerIndices
    POM-->>VM: PasteResult
```

### Paste as Link (Ctrl+Shift+V)

Creates **pointer to existing node**:

**Validation**:
1. Cannot link after Cut (source deleted)
2. Same dialog only (different node lists across dialogs)
3. Original node must exist in dialog

```csharp
var linkPtr = new DialogPtr
{
    Type = _originalNode.Type,
    Index = (uint)index,    // Index of ORIGINAL node
    IsLink = true,          // Critical flag
    Node = _originalNode    // Reference to original
};

parentNode.Pointers.Add(linkPtr);
dialog.LinkRegistry.RegisterLink(linkPtr);
```

---

## Deep Cloning

### Two-Phase Approach

**Phase 1: Shallow clone WITHOUT Pointers**

```csharp
var shallowClone = new DialogNode
{
    Type = original.Type,
    Text = CloneLocString(original.Text),
    Speaker = original.Speaker ?? string.Empty,
    Sound = original.Sound ?? string.Empty,
    ScriptAction = original.ScriptAction ?? string.Empty,
    // ... other properties
    Pointers = new List<DialogPtr>()  // Empty - Phase 2
};
```

**Phase 2: Recursively rebuild Pointers**

```csharp
CloneChildNodes(original, shallowClone, cloneMap, depth: 0);
```

### Circular Reference Handling

```mermaid
graph LR
    A[Original A] --> B[Original B]
    B --> C[Original C]
    C --> A

    A2[Clone A] --> B2[Clone B]
    B2 --> C2[Clone C]
    C2 --> A2
```

**CloneMap Pattern**:

```csharp
private void CloneChildNodes(DialogNode original, DialogNode clone,
    Dictionary<DialogNode, DialogNode> cloneMap, int depth)
{
    if (depth >= 100) return; // Depth protection

    foreach (var ptr in original.Pointers)
    {
        DialogNode clonedChild;

        if (cloneMap.ContainsKey(ptr.Node))
        {
            // Already cloned - reuse
            clonedChild = cloneMap[ptr.Node];
        }
        else
        {
            // Create new clone
            clonedChild = new DialogNode { /* ... */ };
            cloneMap[ptr.Node] = clonedChild;
            CloneChildNodes(ptr.Node, clonedChild, cloneMap, depth + 1);
        }

        clone.Pointers.Add(new DialogPtr { Node = clonedChild, /* ... */ });
    }
}
```

**Key Points**:
- `cloneMap` prevents infinite loops
- Each unique node cloned exactly once
- Nodes referenced multiple times share cloned instance
- MAX_DEPTH=100 prevents stack overflow

---

## Link Handling

### Display in Tree View

Links display differently from regular nodes:

```csharp
foreach (var pointer in node.Pointers)
{
    if (pointer.IsLink)
    {
        // Gray, no expansion
        var linkNode = new TreeViewSafeLinkNode(pointer.Node, depth, "Link", pointer);
    }
    else if (ancestorNodes.Contains(pointer.Node))
    {
        // Circular reference
        var linkNode = new TreeViewSafeLinkNode(pointer.Node, depth, "Circular");
    }
    else
    {
        // Regular child - expand fully
        var childNode = new TreeViewSafeNode(pointer.Node, ancestors, depth, pointer);
    }
}
```

**Link Characteristics**:
- Gray color
- No expansion (Children = null)
- No expand arrow

### Link vs Circular Reference

| Type | Description |
|------|-------------|
| **Link** (`IsLink=true`) | User-created via Paste as Link |
| **Circular Reference** | Detected via ancestor chain tracking |

---

## Type Validation

### Aurora Engine Constraints

Conversations must alternate NPC ↔ PC:

```
Entry (NPC)
  └─→ Reply (PC)
        └─→ Entry (NPC)
              └─→ Reply (PC)
```

**Invalid Patterns**:
- Entry → Entry (NPC talking to themselves)
- Reply → Reply (PC talking to themselves)

### Speaker Tag Interpretation

| Node Type | Speaker = "" | Speaker = "NPC_NAME" |
|-----------|--------------|---------------------|
| Entry | Owner (default NPC) | Specific NPC |
| Reply | PC (player character) | NPC (multi-NPC convos) |

### ROOT Node Rules

Only Entry nodes can be at ROOT:

| Node | Valid at ROOT? |
|------|---------------|
| Entry + Speaker="" | Yes - Owner starter |
| Entry + Speaker="NPC" | Yes - Specific NPC starter |
| Reply + Speaker="" | No - PC cannot start convos |
| Reply + Speaker="NPC" | Auto-converted to Entry |

---

## Common Pitfalls

### 1. Forgetting Index Recalculation

```csharp
// BAD
dialog.Entries.Add(newNode);
var ptr = new DialogPtr { Index = 0, Node = newNode };

// GOOD
dialog.Entries.Add(newNode);
var index = (uint)dialog.Entries.IndexOf(newNode);
var ptr = new DialogPtr { Index = index, Node = newNode };
RecalculatePointerIndices();
```

### 2. Using CopiedNode Instead of OriginalNode

```csharp
// BAD - for PasteAsLink
int index = dialog.Entries.IndexOf(_copiedNode);  // Returns -1

// GOOD
int index = dialog.Entries.IndexOf(_originalNode);  // Found
```

### 3. Not Checking IsLink Before Expanding

```csharp
// BAD
if (ancestorNodes.Contains(pointer.Node)) { /* circular */ }
else { /* expand as child */ }  // Links get expanded!

// GOOD
if (pointer.IsLink) { /* show as link */ }
else if (ancestorNodes.Contains(pointer.Node)) { /* circular */ }
else { /* expand as child */ }
```

### 4. Allowing PasteAsLink After Cut

```csharp
public DialogPtr? PasteAsLink(Dialog dialog, DialogNode? parent)
{
    if (_wasCut)
    {
        // Block - source will be deleted
        return null;
    }
    // ...
}
```

### 5. Not Validating Type Compatibility

```csharp
if (parentNode.Type == clipboardNode.Type)
{
    // Block - must alternate NPC/PC
    StatusMessage = $"Cannot paste {type} under {type}";
    return;
}
```

---

## See Also

- [Parley-Developer-Architecture](Parley-Developer-Architecture) - Overall code organization
- [Parley-Developer-Delete-Behavior](Parley-Developer-Delete-Behavior) - Delete operations
- [Parley-Developer-Scrap-System](Parley-Developer-Scrap-System) - Scrap and restoration

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2025-12-15*
