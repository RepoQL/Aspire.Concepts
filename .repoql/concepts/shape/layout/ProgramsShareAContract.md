---
description: "The CLI, the dashboard and the AppHost are separate programs that share protocol definitions, never the assemblies of one another."
tags:
  - "CLI"
  - "dashboard"
  - "AppHost"
  - "backchannel"
  - "protobuf"
  - "gRPC"
  - "JSON-RPC"
  - "protocol"
  - "compatibility"
  - "project reference"
category: shape
subcategory: layout
universal: false
relevance: "file:///src/Aspire.{Cli,Dashboard,Hosting,TerminalHost}/*.csproj;file:///src/Aspire.{Cli,Hosting}/Backchannel/**;file:///src/Aspire.Hosting/Dashboard/proto/**;file:///src/Aspire.Dashboard/ServiceClient/**"
verification: "file:///src/Aspire.Dashboard/Aspire.Dashboard.csproj;file:///src/Aspire.Cli/Aspire.Cli.csproj;file:///src/Aspire.Hosting/Dashboard/proto/dashboard_service.proto;file:///src/Aspire.Hosting/Backchannel/BackchannelDataTypes.cs"
ttl: 180
verified:
  date: "2026-12-28"
  commit: "2e306ac8ac75"
---

## Capsule: ProgramsShareAContract

**Invariant**
The CLI, the dashboard and the AppHost are separate programs that share protocol definitions, never the assemblies of one another.

**Why**
Each program is started, updated and sometimes used without the others. The CLI on a machine is often newer than the AppHost it talks to, and the dashboard can run with no AppHost at all. An assembly reference would tie their versions together and hide the fact that every call between them crosses a version boundary.

**Example**
`dashboard_service.proto` lives in `Aspire.Hosting` and the dashboard generates its client from that file. The CLI compiles in `BackchannelDataTypes.cs` from the same place. Neither has a project reference to `Aspire.Hosting`.

**Depth**
- The program that serves a protocol owns its definition. The others compile that file in.
- Changing one of these files changes a wire format. Ask what an older program on the other end will do with it, and add to it rather than rename or remove.
- Behaviour that both sides need belongs in `src/Shared`. The CLI has one project reference, `Aspire.TypeSystem`, and the dashboard has none.
- SeeAlso: [[SharedCodeIsCompiledIn]], [[StartWithThePhysics]]
