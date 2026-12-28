---
description: "Delete only what a record or its contents show that Aspire created; a matching name is not proof, and user data is never included."
tags:
  - "destroy"
  - "cleanup"
  - "volumes"
  - "deployment state"
  - "uninstall"
  - "legacy layout"
  - "data loss"
  - "confirmation"
category: rule
subcategory: safety
universal: false
relevance: "file:///src/Aspire.Cli/{Bundles,Acquisition,Caching,Layout}/**/*.cs;file:///src/Aspire.Cli/Commands/*{Destroy,Cache}*.cs;file:///src/Aspire.Hosting.Docker/DockerComposeEnvironmentResource.cs;file:///src/Aspire.Hosting.Kubernetes/Deployment/*.cs;file:///src/Aspire.Hosting.Azure/AzureEnvironmentResource.cs;file:///src/Aspire.Hosting.Azure.{Kubernetes,Sandboxes}/*.cs"
---

## Capsule: DeleteOnlyWhatYouCanProveIsYours

**Invariant**
Delete only what a record or its contents show that Aspire created; a matching name is not proof, and user data is never included.

**Why**
Deleting is the one mistake a user cannot undo. Names get reused, and the model may have changed since the deployment, so neither one says what is really there. The record written at deployment does.

**Example**
An upgrade removed an old `dashboard` folder by name. A later version had begun to keep live telemetry in a folder with that name, and the clean-up deleted it while the dashboard was running.

**Depth**
- Tear down from the saved deployment state, not from the current model. If there is no record, stop and say so.
- Say what will be deleted and ask first. Where nobody can answer, require an explicit flag.
- Leave volumes in place. If the text says that they are removed, correct the text.
- If removal fails, keep the record so that it can be tried again.
- Seen in: https://github.com/microsoft/aspire/pull/21459, https://github.com/microsoft/aspire/pull/16097, https://github.com/microsoft/aspire/issues/17080#issuecomment-4453468629
- SeeAlso: [[UnknownIsAnAnswer]], [[MergeIntoUserFiles]]
