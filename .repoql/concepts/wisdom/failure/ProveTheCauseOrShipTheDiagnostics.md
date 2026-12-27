---
description: "If you cannot show what caused a failure, make the next one explain itself instead of shipping a fix."
tags:
  - "root cause"
  - "diagnostics"
  - "logging"
  - "race condition"
  - "null check"
  - "investigation"
  - "bug fix"
  - "evidence"
category: wisdom
subcategory: failure
universal: true
relevance: "file:///tests/**;file:///src/**;file:///.github/workflows/**"
---

## Capsule: ProveTheCauseOrShipTheDiagnostics

**Invariant**
If you cannot show what caused a failure, make the next one explain itself instead of shipping a fix.

**Why**
A plausible fix for an intermittent failure looks as if it worked until the failure returns, and by then the evidence is gone. A guard against a null you cannot explain moves the bug somewhere quieter. Being able to say exactly what went wrong is what makes a change a fix. Until then, the useful change is the one that records what you would need to know.

**Example**
A sample sometimes failed to become healthy within four minutes and printed nothing about why. The change that shipped only added the resource state and logs to the failure, and said that it did not close the issue.

**Depth**
- The test: can you say what was null, which step lost the race, or which line was wrong?
- Reproduce it on the unchanged code before you blame the change in front of you.
- A failure that cannot be debugged from its own output is a second bug.
- Say "contributes to" when you fixed one of several causes.
- NotThis: leaving people stuck. Reverting to a version that worked is fine while you look.
- Seen in: https://github.com/microsoft/aspire/pull/12248#issuecomment-3432549616, https://github.com/microsoft/aspire/issues/9233#issuecomment-2870330702, https://github.com/microsoft/aspire/pull/21642
- SeeAlso: [[TheTestIsTellingYouAboutTheProduct]], [[UnknownIsAnAnswer]]
