---
description: "Tests for an Azure service package go in `tests/Aspire.Hosting.Azure.Tests`; most other packages have a test project of their own."
tags:
  - "tests"
  - "Aspire.Hosting.Azure.Tests"
  - "test project"
  - "Bicep snapshots"
  - "Verify"
  - "where do tests go"
category: shape
subcategory: layout
universal: false
relevance: "file:///tests/Aspire.Hosting.Azure*.Tests/*.cs;file:///src/Aspire.Hosting.Azure*/*{Resource,Extensions}.cs;!file:///src/Aspire.Hosting.Azure.Provisioning*/**"
verification: "file:///tests/Aspire.Hosting.Azure.Tests/Aspire.Hosting.Azure.Tests.csproj;file:///tests/Aspire.Hosting.Redis.Tests/Aspire.Hosting.Redis.Tests.csproj"
ttl: 180
verified:
  date: "2026-12-28"
  commit: "2e306ac8ac75"
---

## Capsule: AzureTestsLiveTogether

**Invariant**
Tests for an Azure service package go in `tests/Aspire.Hosting.Azure.Tests`; most other packages have a test project of their own.

**Why**
Azure services share their provisioning, identity and generated Bicep, so their tests share helpers and snapshots, and a change to the common base should be seen across all of them in one run. Someone who follows the usual pattern would look for a test project named after the package, not find it, and create one.

**Example**
`Aspire.Hosting.Azure.Storage` is tested by `AzureStorageExtensionsTests.cs` in `tests/Aspire.Hosting.Azure.Tests`. `Aspire.Hosting.Redis` is tested in `tests/Aspire.Hosting.Redis.Tests`.

**Depth**
- Kusto, Kubernetes and Entra ID have their own projects. Use an existing project where there is one, and do not add another without a reason of that kind.
- Name the file after what it tests, because the folder does not say which package it belongs to.
- A test that really deploys goes in `tests/Aspire.Deployment.EndToEnd.Tests`.
- SeeAlso: [[AzureBuildsOnThePlainPackage]], [[TheTestIsTellingYouAboutTheProduct]]
