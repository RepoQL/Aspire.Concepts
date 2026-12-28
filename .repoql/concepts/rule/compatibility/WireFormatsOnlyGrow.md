---
description: "Messages between Aspire programs only gain optional fields; never rename, remove or newly require anything that has shipped."
tags:
  - "backchannel"
  - "protobuf"
  - "compatibility"
  - "capabilities"
  - "old AppHost"
  - "new CLI"
  - "JSON-RPC"
  - "BackchannelContractTests"
category: rule
subcategory: compatibility
universal: false
relevance: "file:///src/Aspire.Hosting/Backchannel/*{DataTypes,RpcTarget}.cs;file:///src/Aspire.Cli/Backchannel/*{DataTypes,Backchannel}.cs;file:///src/Aspire.Hosting/Dashboard/proto/**;file:///src/Shared/TrayCliProtocol.cs"
---

## Capsule: WireFormatsOnlyGrow

**Invariant**
Messages between Aspire programs only gain optional fields; never rename, remove or newly require anything that has shipped.

**Why**
The CLI is updated on its own, while a project stays on the version it was built with, so a new CLI meets old AppHosts every day. A change that both sides make together passes every test in this repository and still breaks people who updated only one of them. The case that must always work is a new CLI with an old AppHost.

**Example**
When the CLI needs behaviour that an older AppHost lacks, the AppHost advertises it in `AuxiliaryBackchannelCapabilities` and the CLI asks first. Without the capability, the CLI does it the old way.

**Depth**
- A missing field arrives as its default value. If that default is also a valid answer, a new field is not enough and the behaviour needs a capability.
- Treat a value you do not recognise as unknown, and choose the harmless option. Do not throw.
- Give each method one request object and one response object, so that both can grow.
- `BackchannelContractTests` checks the form of the types. It cannot tell you that a meaning has changed.
- `docs/specs/cli-backchannel.md` has the full reasoning.
- Seen in: https://github.com/microsoft/aspire/pull/14155, https://github.com/microsoft/aspire/pull/16224#issuecomment-4270743493, https://github.com/microsoft/aspire/pull/11635#issuecomment-3386179513
- SeeAlso: [[ProgramsShareAContract]], [[UnknownIsAnAnswer]]
