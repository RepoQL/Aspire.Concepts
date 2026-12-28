---
description: "The dashboard ships a modern interface and a legacy one, and many pages have the same file name in both."
tags:
  - "dashboard"
  - "legacy"
  - "modern dashboard"
  - "DisableModernDashboard"
  - "Traces.razor"
  - "ConsoleLogs.razor"
  - "IncludeLegacyDashboard"
category: knowledge
subcategory: transitions
universal: false
relevance: "file:///src/Aspire.Dashboard/Components/{Pages,Legacy,Layout}/**"
verification: "file:///src/Aspire.Dashboard/Model/DashboardExperienceRedirectMiddleware.cs;file:///src/Aspire.Dashboard/Aspire.Dashboard.csproj"
ttl: 90
verified:
  date: "2026-12-28"
  commit: "2e306ac8ac75"
---

## Capsule: TheDashboardHasTwoInterfaces

**Invariant**
The dashboard ships a modern interface and a legacy one, and many pages have the same file name in both.

**Why**
A search for `Traces.razor` finds two files, and nothing in the name says which one a user sees. The copies have drifted apart, so a fix to one does not carry over, and a fix to the wrong one appears to do nothing.

**Example**
`Components/Pages/Traces.razor` is the modern page at `/traces`. `Components/Legacy/Pages/Traces.razor` is the legacy page at `/legacy/traces`. The modern one is the default.

**Depth**
- A user can switch to the legacy interface, and the `DisableModernDashboard` setting selects it for everyone.
- When you fix a bug in one, look for it in the other and decide on purpose whether to fix both.
- Controls and dialogs outside `Legacy` may be used by both, so check both before you change one.
- A build can leave the legacy interface out, so shared code must not refer to its types directly.
- SeeAlso: [[ProgramsShareAContract]]
