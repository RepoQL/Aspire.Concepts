---
description: "The core asks what a resource can do, never which product it is; knowledge of a product stays in its integration."
tags:
  - "small core"
  - "capability interfaces"
  - "annotations"
  - "IResourceWithEndpoints"
  - "IResourceWithConnectionString"
  - "integrations"
  - "extensibility"
category: principle
universal: true
---

## Capsule: AskWhatItCanDo

**Invariant**
The core asks what a resource can do, never which product it is; knowledge of a product stays in its integration.

**Why**
There are more services than the core could ever know about, and most integrations are written outside it. A check for a named type works for one product and leaves out every other that behaves the same way. When the core needs to treat something differently, find the capability behind the difference and express it as an interface or an annotation.

**Example**
`WithReference` can pass a connection string from any `IResourceWithConnectionString`. `RedisResource` implements it in `Aspire.Hosting.Redis`, and no code in the core names Redis outside its doc comments.

**Depth**
- The test: could someone outside this repository write a resource that gets the same treatment?
- An interface says what a resource can do. An annotation attaches a fact or behaviour to one that already exists.
- A client library or an image name for one product belongs in the package for that product.
- NotThis: a core with no dependencies. It carries what orchestration itself needs.
- SeeAlso: [[NoLanguageIsPrivileged]], [[AspireServesTheApp]]
