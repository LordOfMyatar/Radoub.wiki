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

### Cloning Approach

The `NodeCloningService.CloneNode()` method creates deep clones:

```csharp
var clone = CloningHelper.CreateShallowNodeClone(original);

// Recursively clone all child pointers
foreach (var ptr in original.Pointers)
{
    var clonedChild = CloneNodeWithDepth(ptr.Node, dialog, depth + 1, visited);
    dialog.AddNodeInternal(clonedChild, clonedChild.Type);
    // ... create pointer to cloned child
}
```

### Recursion Protection

Two safety mechanisms prevent infinite recursion:

1. **Visited Set**: Tracks already-cloned nodes in current path
2. **MAX_DEPTH=100**: Hard limit on recursion depth

```csharp
if (!visited.Add(original))
{
    // Already visited - create shallow clone to break cycle
    var circularClone = CloningHelper.CreateShallowNodeClone(original);
    circularClone.Comment += " [CIRCULAR REF]";
    return circularClone;
}
```

**Note**: True circular references in dialogs are rare. The primary protection comes from link handling (below).

---

## Link Handling

### Child Links Are Terminal

**Key Principle**: `IsLink=true` pointers are back-references that do NOT expand in the TreeView.

This is the primary mechanism for preventing infinite expansion:

```csharp
foreach (var pointer in node.Pointers)
{
    if (pointer.IsLink)
    {
        // TERMINAL - gray, no children, no expansion
        var linkNode = new TreeViewSafeLinkNode(pointer.Node, depth, "Link", pointer);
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
- No children (`Children = null`)
- No expand arrow

### Why Links Are Terminal

Links (`IsLink=true`) are references TO existing nodes, not children OF them:
- Created via Paste as Link
- Point back to a shared node elsewhere in the dialog
- Expanding them would duplicate the entire subtree

### Ancestor Chain Protection

For non-link pointers, the TreeView also checks ancestor chains to prevent infinite loops from malformed data:

```csharp
if (ancestorNodes.Contains(pointer.Node))
{
    // Would create infinite expansion - show as link instead
    var linkNode = new TreeViewSafeLinkNode(pointer.Node, depth, "Circular");
}
```

This is a fallback safety net, not the primary protection mechanism.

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

*Page freshness: 2026-06-24* <!-- re-verified (PR #2586 post-merge sweep): no changes to CopyPaste services since 2026-04-19 (git log empty) -->

