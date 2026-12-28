---
description: "`Aspire.Hosting.Native.*` is a second implementation of the app model, off by default and not a replacement for `Aspire.Hosting`."
tags:
  - "app model v2"
  - "appHostServerV2"
  - "Aspire.Hosting.Native"
  - "NativeAOT"
  - "feature flag"
  - "managed hosting"
category: knowledge
subcategory: transitions
universal: false
relevance: "file:///src/Aspire.Hosting.Native.*/**;file:///docs/specs/appmodelv2.md;!file:///**/api/**"
verification: "file:///docs/specs/appmodelv2.md;file:///src/Aspire.Cli/KnownFeatures.cs"
ttl: 90
verified:
  date: "2026-12-28"
  commit: "2e306ac8ac75"
---

## Capsule: AppHostServerV2IsAnOptInExperiment

**Invariant**
`Aspire.Hosting.Native.*` is a second implementation of the app model, off by default and not a replacement for `Aspire.Hosting`.

**Why**
The names and the design look like the current core, but an AppHost runs this code only when its project asks for it. A change made only here reaches nobody who has not opted in, and a pattern copied from here may not exist in `Aspire.Hosting`.

**Example**
A project chooses it with the `appHostServerV2` feature in its own configuration. Every other AppHost uses `Aspire.Hosting`.

**Depth**
- A fix or feature for users today goes in `Aspire.Hosting` and the integration packages.
- `docs/specs/appmodelv2.md` describes v2, and `docs/specs/appmodel.md` describes what people use.
- The section "Current Scope" in the v2 document lists what is missing. Read it before you assume that something works there.
- Check the default of the feature in `KnownFeatures.cs`. When it changes, this concept is out of date.
- SeeAlso: [[OneModelFromLaptopToDeployment]], [[NoLanguageIsPrivileged]]
