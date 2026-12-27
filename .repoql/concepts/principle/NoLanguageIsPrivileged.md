---
description: "No language is privileged, for the services Aspire runs or for the AppHost that describes them; .NET is one of several."
tags:
  - "polyglot"
  - "multi-language"
  - "TypeScript"
  - "Python"
  - "Go"
  - "Java"
  - "ATS"
  - "AddDotnetProject"
  - "AddProject"
  - "ProjectResource"
category: principle
universal: true
---

## Capsule: NoLanguageIsPrivileged

**Invariant**
No language is privileged, for the services Aspire runs or for the AppHost that describes them; .NET is one of several.

**Why**
Aspire began in 2023 as a stack for .NET and is now a toolchain for any language, so much of its older code shows the earlier idea. Copying that code carries the old assumption forward. When you add a capability, ask how a TypeScript AppHost would call it and how a Python service would receive it.

**Example**
`AddProject<TProject>` is obsolete. Its replacement, `AddDotnetProject(name, path)`, lives in the separate `Aspire.Hosting.Dotnet` package and takes a path.

**Depth**
- The test: does this still work if nobody in the app writes C#?
- A public hosting API that only makes sense with a CLR type, a generic argument or a live delegate needs a form other languages can call.
- `src/Aspire.Hosting` still has checks for `ProjectResource`. They are what remains of the old design, so do not add to them.
- NotThis: every language having the same API. Each should feel ordinary to the people who use it, over one shared model.
- SeeAlso: [[AskWhatItCanDo]]
