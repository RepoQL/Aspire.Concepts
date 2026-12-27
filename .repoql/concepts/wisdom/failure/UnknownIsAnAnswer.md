---
description: "Treat \"not known\" as its own result; never turn it into yes, no or a guess."
tags:
  - "null"
  - "unknown"
  - "health status"
  - "Win32Exception"
  - "access denied"
  - "parsing"
  - "ProcessExists"
  - "fallback"
category: wisdom
subcategory: failure
universal: false
relevance: "file:///src/**"
---

## Capsule: UnknownIsAnAnswer

**Invariant**
Treat "not known" as its own result; never turn it into yes, no or a guess.

**Why**
Code that must return yes or no will turn a failed check into one of them, and the caller acts on it as fact. The harm is worst when the action cannot be undone: deleting a file because a lookup failed, or reporting that nothing is running because one process could not be read. Keep the third answer in the type, and let the caller decide.

**Example**
`BackchannelConstants.ProcessExists` treats access denied as still running, because being refused is not evidence that the process has gone. Before that, one unreadable process hid every other running AppHost.

**Depth**
- The test: what does this return when the check itself fails?
- Before you delete or stop anything, prove that it is yours and that it is finished.
- When parsing loose text, finding nothing is better than finding the wrong thing.
- "Not set" and "false" are different answers. Use a nullable value where the difference matters.
- Seen in: https://github.com/microsoft/aspire/pull/5515#discussion_r1741078719, https://github.com/microsoft/aspire/pull/10340#discussion_r2202415316, https://github.com/microsoft/aspire/pull/21476
- SeeAlso: [[MakeTheRightThingAutomatic]], [[ProveTheCauseOrShipTheDiagnostics]]
