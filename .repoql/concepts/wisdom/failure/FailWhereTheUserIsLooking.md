---
description: "Attach a failure to the thing that failed, when it is needed, and let everything else carry on."
tags:
  - "errors"
  - "exceptions"
  - "FailedToStart"
  - "dashboard"
  - "pipeline"
  - "cancellation"
  - "validation"
  - "constructor"
category: wisdom
subcategory: failure
universal: false
relevance: "file:///src/**"
---

## Capsule: FailWhereTheUserIsLooking

**Invariant**
Attach a failure to the thing that failed, when it is needed, and let everything else carry on.

**Why**
A developer starts an app and watches the dashboard. An exception thrown while the model is being built ends the process before there is a dashboard to look at, and takes down every resource that was fine. Stopping unrelated work is as bad, because the errors it causes bury the real one. For every throw, ask what the person will see.

**Example**
One failed deployment step used to cancel all the others, so a stopped Docker showed up as an Azure sign-in error. Now only the steps that depend on it are blocked, and the independent ones finish.

**Depth**
- The test: when this throws, what is on the screen, and what else stopped?
- Something missing at setup may exist by the time it is needed. Fail when it is used.
- Report everything that is wrong at once, and name the resource and the setting.
- NotThis: swallowing errors. The failure must be visible on the resource and in its logs.
- Failing late is not always right. A choice that is ambiguous for a script should stop before it changes anything.
- Seen in: https://github.com/microsoft/aspire/issues/2396, https://github.com/microsoft/aspire/pull/9838#discussion_r2141784741, https://github.com/microsoft/aspire/issues/16232
- SeeAlso: [[UnknownIsAnAnswer]], [[DeclareNowDecideLate]]
