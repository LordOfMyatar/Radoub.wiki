# Parley Developer: Delete Behavior

Reference counting and orphan handling during node deletion.

---

## Table of Contents

- [Overview](#overview)
- [Reference Counting](#reference-counting)
- [Parley vs Aurora](#parley-vs-aurora)
- [Common Scenarios](#common-scenarios)
- [Orphan Node Handling](#orphan-node-handling)
- [Technical Details](#technical-details)

---

## Overview

Parley uses reference-counting logic to determine when nodes should be deleted. This prevents accidental data loss when multiple conversation paths share the same dialog nodes.

**Key Principle**: A node is only deleted when ALL pointers to it are removed.

---

## Reference Counting

When you delete a node, Parley:

1. Counts all incoming pointers to child nodes
2. Only deletes children if `otherIncomingLinks == 0`
3. Preserves shared nodes referenced by other conversation paths

```mermaid
graph TD
    Start1["START: Entry 1<br/>Hi there"] --> N25["Node 25<br/>End greeting"]
    Start2["START: Entry 2<br/>Let's continue"] --> N26["Node 26<br/>Middle section"]
    Start3["START: Entry 3<br/>Final thoughts"] --> N51["Node 51<br/>Conclusion"]

    N25 --> N26
    N26 --> N50["Node 50<br/>Transition"]
    N50 --> N51

    style Start2 fill:#ff6b6b
```

**Before Delete**: 3 conversation starts, nodes 26-50 form middle section

**After Deleting Entry 2 START**: Nodes 26-51 preserved because Entry 1 still references node 26

---

## Parley vs Aurora

| Scenario | Aurora Behavior | Parley Behavior |
|----------|----------------|-----------------|
| Delete node with shared children | Orphans shared nodes | Preserves shared nodes |
| Delete START with external refs | Breaks pointer chain | Maintains accessibility |
| Shared reply between entries | Can cause corruption | Protected by reference counting |

---

## Common Scenarios

### Scenario 1: Shared Reply

```mermaid
graph LR
    E1["Entry 1<br/>Anything else?"] --> R["Reply<br/>I need gear"]
    E2["Entry 2<br/>Sure, what kind?"] --> R

    style R fill:#ffd43b
```

**Deleting Entry 1**:
- **Aurora**: Reply disappears, Entry 2 broken
- **Parley**: Reply preserved (Entry 2 still references it)

### Scenario 2: Linear Chain (No Sharing)

```mermaid
graph LR
    S[START] --> E1[Entry 1] --> R1[Reply 1] --> E2[Entry 2] --> R2[Reply 2]
```

**Deleting START or Entry 1**:
- **Aurora**: Entire chain deleted
- **Parley**: Entire chain deleted (no external references)

### Scenario 3: Multiple STARTs to Same Node

```mermaid
graph LR
    S1[START 1] --> E["Entry<br/>Common greeting"]
    S2[START 2] --> E
```

**Deleting START 1**:
- **Aurora**: Entry orphaned if START 1 was original
- **Parley**: Entry preserved (START 2 still references it)

---

## Orphan Node Handling

When nodes become orphaned (unreachable from any START), Parley moves them to the Scrap Tab instead of deleting them.

### What Are Orphaned Nodes?

A node is orphaned when:
- It loses its connection to all START points
- But it's still referenced by other nodes (via `IsLink=true` pointers)
- Deleting it would break links in other parts of the dialog

### Orphan Detection Algorithm

**Key Principle**: Traverse from STARTs following ONLY regular pointers (`IsLink=false`)

```csharp
// Only traverse IsLink=false pointers
// IsLink=true are back-references and should NOT prevent orphaning
foreach (var pointer in node.Pointers.Where(p => !p.IsLink))
{
    CollectReachableNodes(pointer.Node, reachableNodes);
}
```

**Why This Matters**:
- `IsLink=false`: Regular conversation flow (parent → child)
- `IsLink=true`: Back-reference from link child to shared parent
- If we traversed `IsLink=true` pointers, link parents would always appear reachable

### Example: Link Parents Becoming Orphaned

```
START 1: "Hey, keep it down..." → "I need gear" (parent)
START 2: "Anything else?" → [grey link] → "I need gear" (IsLink=true)
                         → "The shady stuff" (parent)
```

**Delete START 2**:
- "I need gear" link is removed (just a reference)
- "I need gear" parent stays under START 1 (still reachable)
- "The shady stuff" becomes ORPHANED (no regular path from START)
- BUT "The shady stuff" has `IsLink=true` pointers from other nodes
- SO we preserve it in scrap (don't delete)

### Scrap Storage

Orphaned nodes are stored in `~/Parley/scrap.json` per-file:
- Includes hierarchy metadata (nesting level, parent)
- Timestamp when deleted
- Full serialized node JSON for restoration
- Auto-cleanup after 30 days

### Restoration

Users can restore from the Scrap Tab:
- Select scrap entry and target parent in tree
- Type compatibility validated (Entry↔Reply alternation)
- Node added back to dialog with new pointer

---

## Technical Details

### DeleteNodeRecursive Logic

```csharp
if (otherIncomingLinks == 0 && !hasChildLinks)
{
    // No other nodes reference this child, safe to delete
    DeleteNodeRecursive(ptr.Node);
}
else
{
    // This child is shared or is parent in link
    // PRESERVE - will become orphaned
}
```

### Preservation Rules

1. **Shared Nodes** - Multiple incoming links → PRESERVE
2. **Parent-Child Links** - `IsLink=true` pointers → PRESERVE child
3. **Unshared Non-Parents** - No other links, not a parent → DELETE

### Root Orphan Filtering

Only add orphans that are NOT descendants of other orphans:
- Prevents duplicate display in tree
- Uses recursive subtree traversal to check

```csharp
var rootOrphanedEntries = orphanedEntries.Where(orphan =>
{
    foreach (var otherOrphan in orphanedEntries)
    {
        if (otherOrphan != orphan && IsNodeInSubtree(orphan, otherOrphan))
            return false; // Orphan is descendant of another orphan
    }
    return true; // This is a root orphan
}).ToList();
```

---

## User Workflow

### Deleting a Shared Node

1. **Delete all references first**: Remove pointers from all parent nodes
2. **Delete the node last**: Once all incoming pointers removed, node can be deleted
3. **Or use Cut/Paste**: Moving nodes automatically updates references

### Visual Feedback

- TreeView shows all START points
- Shared nodes appear under multiple parents (via link indicators)
- Scrap Tab shows deleted nodes available for restoration

---

## See Also

- [Parley-Developer-Architecture](Parley-Developer-Architecture) - Overall code organization
- [Parley-Developer-Scrap-System](Parley-Developer-Scrap-System) - Full scrap system details
- [Parley-Developer-CopyPaste](Parley-Developer-CopyPaste) - Clipboard operations

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2025-12-15*
