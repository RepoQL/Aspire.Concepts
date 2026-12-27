---
description: "Find the one component that owns a value, and let only that component write it."
tags:
  - "ownership"
  - "source of truth"
  - "race"
  - "lock"
  - "snapshot"
  - "DCP"
  - "state"
  - "single writer"
  - "ResourceNotificationService"
category: wisdom
subcategory: design
universal: false
relevance: "file:///src/**"
---

## Capsule: EveryFactHasOneOwner

**Invariant**
Find the one component that owns a value, and let only that component write it.

**Why**
Two writers to one value overwrite each other, and the bug looks random because it depends on who was last. Adding a lock makes the writes take turns without deciding who is right. When a value keeps changing back, or a fix needs another lock, ask who owns the value and send the change through them.

**Example**
An integration wanted to mark its database as failed to start. The state of a running container belongs to the orchestrator, whose next update would have set it back to running.

**Depth**
- The test: if two parts of the code disagree about this value, which one is right by definition?
- Whoever will complete a promise should create it. Otherwise a caller can wait for something nobody will finish.
- Prefer removing the shared thing to guarding it. Give each build its own directory and there is nothing to lock.
- Do not take ownership of a fact a dependency already owns, such as its default version.
- NotThis: no locks. A value that is truly shared needs one, held by its owner.
- Seen in: https://github.com/microsoft/aspire/pull/11249#issuecomment-3252003561, https://github.com/microsoft/aspire/issues/6133#issuecomment-2395732198, https://github.com/microsoft/aspire/pull/10235#discussion_r2182118436
- SeeAlso: [[DeclareNowDecideLate]]
