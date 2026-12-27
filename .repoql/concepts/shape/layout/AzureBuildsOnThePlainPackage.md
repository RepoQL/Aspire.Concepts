---
description: "An Azure service package builds on the plain package for the same technology; the plain package never refers to Azure."
tags:
  - "Azure"
  - "Aspire.Hosting.Azure"
  - "RunAsContainer"
  - "emulator"
  - "dependency direction"
  - "PostgreSQL"
  - "Redis"
  - "SqlServer"
category: shape
subcategory: layout
universal: false
relevance: "file:///src/Aspire.Hosting.Azure*/*.csproj;file:///src/Aspire.Hosting.Azure*/*Extensions.cs;!file:///src/Aspire.Hosting.Azure.Provisioning*/**"
---

## Capsule: AzureBuildsOnThePlainPackage

**Invariant**
An Azure service package builds on the plain package for the same technology; the plain package never refers to Azure.

**Why**
Many people run Postgres or Redis with no cloud at all, and they should not install Azure libraries to do it. The Azure package needs the plain one, because on a laptop the managed service is often replaced by a local container. Keeping the arrow pointing one way lets another cloud do the same without touching the plain package.

**Example**
`Aspire.Hosting.Azure.PostgreSQL` references `Aspire.Hosting.PostgreSQL`, so an Azure database can run as an ordinary Postgres container during development. The plain package does not know that Azure exists.

**Depth**
- Every Azure service package builds on `Aspire.Hosting.Azure`, which holds provisioning, identity and roles.
- Reuse the local container and its settings from the plain package. Do not configure the image a second time.
- If the plain package seems to need to know about Azure, it is missing a general extension point.
- `Aspire.Hosting.Foundry` references Azure without having it in its name. It is an Azure service, not a precedent for plain packages.
- SeeAlso: [[AskWhatItCanDo]], [[OneModelFromLaptopToDeployment]], [[AzureTestsLiveTogether]]
