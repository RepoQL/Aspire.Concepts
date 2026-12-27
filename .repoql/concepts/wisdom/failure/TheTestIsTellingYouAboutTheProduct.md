---
description: "When a test needs a retry, a longer timeout or a workaround, suspect the product first."
tags:
  - "flaky test"
  - "timeout"
  - "retry"
  - "quarantine"
  - "race"
  - "health check"
  - "CI"
  - "WaitFor"
category: wisdom
subcategory: failure
universal: false
relevance: "file:///tests/**;file:///src/**;file:///.github/workflows/**"
---

## Capsule: TheTestIsTellingYouAboutTheProduct

**Invariant**
When a test needs a retry, a longer timeout or a workaround, suspect the product first.

**Why**
A test is a user of the product, usually the first one. If it has to wait a little longer or try twice, then so will a real app, and hiding the symptom in the test hides the bug from the only place that catches it. Look for what the product promised and did not deliver.

**Example**
A MongoDB test failed now and then on its first write. The health check reported healthy as soon as the server was elected primary, a moment before it accepted writes, so any app using `WaitFor` could hit the same race. The health check was fixed and the test was left alone.

**Depth**
- The test: would a real app hit this in the same conditions?
- A rerun that passes shows that the failure is intermittent. It does not show that it is harmless.
- Compare a timeout with how long passing runs take. A hang is not a slow run.
- If the test cannot be made reliable, the product may be missing something to wait on.
- NotThis: the test is never wrong. Shared state, a missing registration or a bad assumption belongs to the test, and production code should not be softened to suit it.
- Seen in: https://github.com/microsoft/aspire/pull/21638, https://github.com/microsoft/aspire/pull/21432, https://github.com/microsoft/aspire/pull/21519, https://github.com/microsoft/aspire/pull/13085#issuecomment-3561534414
- SeeAlso: [[ProveTheCauseOrShipTheDiagnostics]]
