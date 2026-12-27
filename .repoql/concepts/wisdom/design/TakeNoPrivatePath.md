---
description: "Build your own features on the same extension points you give everyone else."
tags:
  - "extension point"
  - "primitives"
  - "InternalsVisibleTo"
  - "public API"
  - "escape hatch"
  - "dogfood"
  - "built-in"
category: wisdom
subcategory: design
universal: false
relevance: "file:///src/Aspire.Hosting*/**"
---

## Capsule: TakeNoPrivatePath

**Invariant**
Build your own features on the same extension points you give everyone else.

**Why**
An extension point that only outsiders use is never properly tested, because the people who could fix it do not feel its gaps. When a built-in feature needs a private route, the public one is missing something, and every other author will hit the same wall. Ship the primitive, then rebuild your own feature on it to find out whether it is enough.

**Example**
Azure SQL was rebuilt on the general Bicep resource as soon as that resource existed. `Aspire.Hosting.Java` shares a few source files rather than use `InternalsVisibleTo`, so that it builds only on what any other author can use.

**Depth**
- The test: could someone copy this feature into their own package and have it still compile?
- Keep every convenience on a primitive that people can drop down to, so a missing option is never a dead end.
- Some packages still have `InternalsVisibleTo` between them. Treat each as a gap to close, and do not add more. Tests are fine.
- Being asked to make an internal type public is a question about an outcome. Find the outcome first.
- Seen in: https://github.com/microsoft/aspire/issues/1941#issuecomment-1925606775, https://github.com/microsoft/aspire/pull/2731, https://github.com/microsoft/aspire/issues/9146#issuecomment-2870954820
- SeeAlso: [[AskWhatItCanDo]]
