---
description: "The main backchannel serves the one CLI process that started an AppHost; the auxiliary one serves any number of later commands."
tags:
  - "backchannel"
  - "auxiliary backchannel"
  - "AppHostRpcTarget"
  - "AuxiliaryBackchannelRpcTarget"
  - "JSON-RPC"
  - "socket"
  - "CLI command"
category: knowledge
subcategory: transitions
universal: false
relevance: "file:///src/Aspire.Hosting/Backchannel/*.cs;file:///src/Aspire.Cli/Backchannel/*.cs"
verification: "file:///src/Aspire.Hosting/Backchannel/BackchannelService.cs;file:///src/Aspire.Hosting/Backchannel/AuxiliaryBackchannelService.cs;file:///src/Aspire.Cli/Commands/RunCommand.cs#line=366,370;file:///src/Aspire.Cli/Commands/PipelineCommandBase.cs#line=347,351;file:///src/Aspire.Cli/Commands/LogsCommand.cs"
ttl: 90
verified:
  date: "2026-12-28"
  commit: "2e306ac8ac75"
---

## Capsule: TheCliHasTwoChannelsToAnAppHost

**Invariant**
The main backchannel serves the one CLI process that started an AppHost; the auxiliary one serves any number of later commands.

**Why**
The two have similar names and offer some of the same methods, so it is easy to add a method to the wrong one. A method on the main channel cannot be reached by a command that connects to an AppHost which is already running.

**Example**
`BackchannelService` accepts one connection, from the CLI behind `aspire run` or a pipeline command. `AuxiliaryBackchannelService` accepts many, and is how a command such as `aspire logs` questions an AppHost that is already running.

**Depth**
- The auxiliary channel is `AuxiliaryBackchannelRpcTarget` in the AppHost and `IAppHostAuxiliaryBackchannel` in the CLI.
- The main channel is `AppHostRpcTarget` in the AppHost and `IAppHostCliBackchannel` in the CLI.
- SeeAlso: [[WireFormatsOnlyGrow]], [[ProgramsShareAContract]]
