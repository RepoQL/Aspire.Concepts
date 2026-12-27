---
description: "The AppHost half of an integration lives in `src/Aspire.Hosting.X`, the app half in `src/Components`, and neither references the other."
tags:
  - "integration"
  - "client integration"
  - "hosting integration"
  - "Components"
  - "package layout"
  - "new package"
category: shape
subcategory: layout
universal: false
relevance: "file:///src/Components/*/*.csproj;file:///src/Components/*/*Extensions.cs;file:///src/Aspire.Hosting.*/*.csproj;!file:///src/Aspire.Hosting.Azure*/**;!file:///src/Aspire.Hosting.{Native,CodeGeneration,Ats}.*/**;!file:///src/Aspire.Hosting.*Analyzers/**;!file:///src/Aspire.Hosting.{AppHost,Testing,Tasks,RemoteHost}/**"
---

## Capsule: AnIntegrationHasTwoHalves

**Invariant**
The AppHost half of an integration lives in `src/Aspire.Hosting.X`, the app half in `src/Components`, and neither references the other.

**Why**
The two halves run in different processes. One describes the resource in the AppHost, and the other connects to it from inside a service. A reference between them would pull the whole orchestrator into every service, or a client library into every AppHost. They meet only in configuration: the hosting half writes a connection string and the client half reads it.

**Example**
`src/Aspire.Hosting.Redis` starts and describes Redis. `src/Components/Aspire.StackExchange.Redis` sets up the client in a service. Either is useful without the other, and a service in another language uses only the first.

**Depth**
- Name the hosting package after the technology and the client package after the library it sets up. One technology can have several clients, as Redis does.
- Something both halves need is a configuration contract. Put it in the connection string or the connection properties, not in a shared assembly.
- A technology that is only ever reached from other languages needs no client half.
- NotThis: a client framework. The client half configures the real library and gets out of the way.
- SeeAlso: [[AspireServesTheApp]], [[SharedCodeIsCompiledIn]], [[AzureBuildsOnThePlainPackage]]
