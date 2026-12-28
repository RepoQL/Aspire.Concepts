---
description: "`ProjectResource` is only the older kind of .NET app; `IDotnetProgramResource` covers it and the newer `DotnetProjectResource`."
tags:
  - "ProjectResource"
  - "DotnetProjectResource"
  - "IDotnetProgramResource"
  - "AddProject"
  - "AddDotnetProject"
  - ".NET project"
  - "type check"
category: knowledge
subcategory: transitions
universal: false
relevance: "file:///src/Aspire.Hosting/ApplicationModel/{ProjectResource,ProjectResourceExtensions,ProjectLaunchConfigurationFactory,DebugSupportExtensions,ExecutableLaunchRecipe,IDotnetProgramResource,CSharpAppResource}.cs;file:///src/Aspire.Hosting/Project*.cs;file:///src/Aspire.Hosting/DotnetProgram*.cs;file:///src/Aspire.Hosting/Dcp/*.cs;file:///src/Aspire.Hosting/Orchestrator/*.cs;file:///src/Aspire.Hosting.Dotnet/*.cs;file:///src/Aspire.Hosting.{Blazor,EntityFrameworkCore,Kubernetes,Foundry}/*Extensions.cs;file:///src/Aspire.Hosting.Azure.{AppContainers,Functions,AppService}/*.cs"
verification: "file:///src/Aspire.Hosting/ApplicationModel/IDotnetProgramResource.cs;file:///src/Aspire.Hosting.Dotnet/DotnetProjectResource.cs;file:///src/Aspire.Hosting/ApplicationModel/ProjectResource.cs"
ttl: 90
verified:
  date: "2026-12-28"
  commit: "2e306ac8ac75"
---

## Capsule: ProjectResourceIsOnlyTheOldDotnetApp

**Invariant**
`ProjectResource` is only the older kind of .NET app; `IDotnetProgramResource` covers it and the newer `DotnetProjectResource`.

**Why**
`AddProject` is obsolete and `AddDotnetProject` creates a different type, one that derives from `ExecutableResource`. A check for `ProjectResource` still compiles and still passes with older samples, but it silently skips every app written the new way. Both kinds of check are in the code, so copying the nearest one is not safe.

**Example**
To treat .NET apps differently, write `resource is IDotnetProgramResource`. With `resource is ProjectResource`, an app added by `AddDotnetProject` takes the other path.

**Depth**
- Before you add either check, ask whether the behaviour is really about .NET. An annotation or a capability interface often fits better.
- Because the newer type is an executable, code that handles executables sees it too. Check the order of the tests.
- Try a change with an app added each way.
- `docs/migrate-from-addproject.md` lists the differences in behaviour.
- SeeAlso: [[NoLanguageIsPrivileged]], [[AskWhatItCanDo]]
