---
description: "An AppHost written in TypeScript, Python, Go or Java calls a .NET server that holds the real model and runs the integrations."
tags:
  - "polyglot"
  - "guest AppHost"
  - "ATS"
  - "RemoteHost"
  - "AspireExport"
  - "TypeScript AppHost"
  - "JSON-RPC"
  - "generated SDK"
  - "capability"
category: knowledge
subcategory: transitions
universal: false
relevance: "file:///src/Aspire.Hosting.RemoteHost/**/*.cs;file:///src/Aspire.Hosting/Ats/*.cs;file:///src/Aspire.TypeSystem/**/*.cs;file:///src/Aspire.Managed/**/*.cs;!file:///**/api/**"
verification: "file:///docs/specs/polyglot-apphost.md;file:///tests/PolyglotAppHosts/Aspire.Hosting.Redis/Go/apphost.go;file:///tests/PolyglotAppHosts/Aspire.Hosting.Redis/Java/AppHost.java;file:///src/Aspire.Hosting.CodeGeneration.Go/GoLanguageSupport.cs;file:///src/Aspire.Hosting.CodeGeneration.Java/JavaLanguageSupport.cs;file:///src/Aspire.Hosting.Redis/RedisBuilderExtensions.cs#symbol=AddRedis"
ttl: 90
verified:
  date: "2026-12-28"
  commit: "2e306ac8ac75"
---

## Capsule: EveryGuestAppHostRunsTheDotnetCore

**Invariant**
An AppHost written in TypeScript, Python, Go or Java calls a .NET server that holds the real model and runs the integrations.

**Why**
The generated SDK looks like a complete library in the other language, so it is natural to look for the behaviour there. It only sends calls. The behaviour is the C# extension method that was exported, and fixing it there fixes it for every language.

**Example**
`addRedis` in a TypeScript AppHost sends a request to the server, which calls the C# `AddRedis`. The object that comes back is a handle to the .NET resource.

**Depth**
- A wrong result is usually in the C# integration. A missing method or an odd signature is usually in its `[AspireExport]` or in the generator.
- A callback written in the guest language runs in the guest process and is called across the connection, so it can be slow, and it can fail separately.
- Do not write logic in generated code. It is replaced the next time the SDK is generated.
- SeeAlso: [[ALanguageHasTwoPackages]], [[AppHostServerV2IsAnOptInExperiment]]
