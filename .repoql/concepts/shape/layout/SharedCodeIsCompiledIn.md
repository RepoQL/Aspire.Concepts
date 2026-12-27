---
description: "`src/Shared` is source that each project compiles into itself; it is not a library and is not published."
tags:
  - "src/Shared"
  - "Compile Include"
  - "SharedDir"
  - "internal"
  - "linked file"
  - "InternalsVisibleTo"
  - "duplication"
category: shape
subcategory: layout
universal: false
relevance: "file:///src/Shared/**/*.cs"
---

## Capsule: SharedCodeIsCompiledIn

**Invariant**
`src/Shared` is source that each project compiles into itself; it is not a library and is not published.

**Why**
A shared library would be one more package to publish, version and support, and its helpers would become public API. Compiling the source in gives each program its own internal copy, so nothing leaks. The cost is that a file here has to build inside every project that includes it.

**Example**
`Aspire.Hosting.Java` compiles in `PathNormalizer.cs` and says why in its project file: it can then build against only the public surface of `Aspire.Hosting`.

**Depth**
- Keep the types internal and free of dependencies that some including projects do not have.
- A change here reaches every project that includes the file. Look for those projects before you change what a helper does.
- Two copies in one process are two different types. Do not pass one between assemblies or use its static state to share anything.
- Several integrations compile files straight from `src/Aspire.Hosting`. When a second area needs a helper, move it here.
- If other people writing integrations would need it too, it should be public API instead.
- SeeAlso: [[TakeNoPrivatePath]], [[ProgramsShareAContract]]
