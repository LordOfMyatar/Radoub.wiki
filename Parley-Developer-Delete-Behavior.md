# Parley Developer: Delete Behavior

Node deletion with scrap recovery and orphan cleanup.

---

## Table of Contents

- [Overview](#overview)
- [Delete Flow](#delete-flow)
- [Scrap Recovery](#scrap-recovery)
- [Orphan Detection](#orphan-detection)
- [Technical Details](#technical-details)

---

## Overview

Parley's delete behavior is straightforward: when you delete a node, it and its descendants are removed from the dialog. Deleted nodes go to the Scrap Tab for potential recovery.

**Key Principle**: Delete removes nodes; child links are also removed.

---

## Delete Flow

When you delete a node:

1. **Collect subtree** - Node and all descendants via `IsLink=false` pointers
2. **Add to Scrap** - Store deleted nodes for recovery
3. **Delete recursively** - Remove from Entries/Replies lists
4. **Clean up orphans** - Remove nodes no longer reachable from STARTs
5. **Recalculate indices** - Update pointer indices

```mermaid
flowchart TB
    Delete[Delete Node] --> Collect[Collect subtree]
    Collect --> Scrap[Add to Scrap]
    Scrap --> Remove[Remove from lists]
    Remove --> Orphan[Clean up orphans]
    Orphan --> Index[Recalculate indices]
```

### Links Are Terminal

**Critical**: `IsLink=true` pointers are NOT traversed during deletion:
- They're back-references, not child relationships
- Deleting a node removes the pointer TO it
- The linked node itself is unaffected

---

## Scrap Recovery

Deleted nodes go to the Scrap Tab (`~/Radoub/Parley/Cache/scrap.json`):

- Per-file storage
- Persists across restarts
- Restore via Scrap Tab by selecting target parent
- Type compatibility validated (Entry↔Reply alternation)

See [Parley-Developer-Scrap-System](Parley-Developer-Scrap-System) for details.

---

## See Also

- [Parley-Developer-Architecture](Parley-Developer-Architecture) - Overall code organization
- [Parley-Developer-Scrap-System](Parley-Developer-Scrap-System) - Full scrap system details
- [Parley-Developer-CopyPaste](Parley-Developer-CopyPaste) - Clipboard operations

---

[Home](Home) | [Index](Index)

---

*Page freshness: 2026-06-24* <!-- re-verified (PR #2586 post-merge sweep): no changes to Delete services since 2026-04-19 (git log empty) -->

