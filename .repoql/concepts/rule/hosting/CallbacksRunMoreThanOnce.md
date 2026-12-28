---
description: "A callback that describes a resource must give the same result every time it runs; set values, never add them."
tags:
  - "WithEnvironment"
  - "WithArgs"
  - "EnvironmentVariables"
  - "restart"
  - "WithExplicitStart"
  - "idempotent"
  - "BeforeResourceStartedEvent"
  - "duplicate key"
category: rule
subcategory: hosting
universal: false
relevance: "file:///src/Aspire.Hosting.*/*Extensions.cs;file:///src/Aspire.Hosting/*Extensions.cs;!file:///src/Aspire.Hosting.Azure*/**;!file:///src/Aspire.Hosting.{Native,CodeGeneration}.*/**;!file:///src/Aspire.Hosting.*Analyzers/**"
---

## Capsule: CallbacksRunMoreThanOnce

**Invariant**
A callback that describes a resource must give the same result every time it runs; set values, never add them.

**Why**
Environment and argument callbacks run again when a resource restarts, when it is started by hand, and when something looks for its dependencies. A callback written as if it runs once works on the first start, which is the only one most tests try. It then throws a duplicate key or doubles a setting the first time someone restarts the resource.

**Example**
Write `context.EnvironmentVariables["NAME"] = value`. The Kafka UI container used `Add` and failed to start when it was set to start explicitly, because the callback had already run once.

**Depth**
- The same holds for handlers of `BeforeResourceStartedEvent`, which fires on every start. Do nothing if the work is done already; do not throw.
- Do not count, create or generate anything in a callback. Do that once and refer to the result.
- Test it by evaluating the callbacks twice and comparing the results.
- Seen in: https://github.com/microsoft/aspire/issues/12516#issuecomment-3476926252, https://github.com/microsoft/aspire/pull/12604#issuecomment-3476942961, https://github.com/microsoft/aspire/pull/10210#discussion_r2180394051
- SeeAlso: [[DeclareNowDecideLate]], [[DescribingIsNotDoing]]
