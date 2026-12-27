---
description: "A new method that AppHosts can call is also called in the sample AppHosts under `tests/PolyglotAppHosts`, one for each language."
tags:
  - "AspireExport"
  - "polyglot"
  - "ATS"
  - "TypeScript"
  - "Python"
  - "Go"
  - "Java"
  - "apphost"
  - "generated SDK"
  - "extension method"
category: shape
subcategory: layout
universal: false
relevance: "file:///tests/PolyglotAppHosts/**/{apphost,AppHost}.*;file:///src/Aspire.Hosting*/*Extensions.cs;!file:///tests/PolyglotAppHosts/**/pylock.*"
---

## Capsule: EveryExportIsTriedInEveryLanguage

**Invariant**
A new method that AppHosts can call is also called in the sample AppHosts under `tests/PolyglotAppHosts`, one for each language.

**Why**
A method can compile in C# and still be awkward or impossible to call elsewhere, because of a generic argument, a delegate or a .NET type in its signature. The generated SDK does not reveal that until someone writes the call. These AppHosts are where it gets written, by you, before a user has to.

**Example**
`tests/PolyglotAppHosts/Aspire.Hosting.Redis` has a Go, Java, Python and TypeScript AppHost, each calling the methods that the Redis package exports.

**Depth**
- The folder is named after the package, with one folder inside it for each language.
- If the call looks wrong in one of the languages, change the exported shape. Do not work around it in the sample.
- A few packages that export methods have no folder here yet, such as Front Door and Radius. That is a gap, not a pattern to follow.
- Rust has a single sample, so it does not cover each package.
- SeeAlso: [[NoLanguageIsPrivileged]], [[ALanguageHasTwoPackages]]
