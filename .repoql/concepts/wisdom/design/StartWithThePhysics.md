---
description: "Before designing an API, work out which process will use the value and when it becomes known."
tags:
  - "process boundary"
  - "run mode"
  - "publish mode"
  - "deployment"
  - "endpoint allocation"
  - "configuration"
  - "testing"
  - "phases"
category: wisdom
subcategory: design
universal: false
relevance: "file:///src/Aspire.Hosting*/**;file:///src/Aspire.Cli/**"
---

## Capsule: StartWithThePhysics

**Invariant**
Before designing an API, work out which process will use the value and when it becomes known.

**Why**
An Aspire app is several processes and several phases. The AppHost, the services, the CLI and the deployment tool each see different things at different times. A design that ignores this can look right and still be impossible. Many requests also change once you trace them, because what the person asked for would be read by the wrong process.

**Example**
A proposal for integration tests wanted to replace services inside a running app. The services are separate processes started by the AppHost, so the test had no service collection to reach.

**Depth**
- The test: draw the processes and the phases. Where is this value created, and who reads it?
- An endpoint has no address until it is allocated, so hand over the reference instead of the URL.
- A deployment tool reads the published output. It does not see the configuration of the AppHost that produced it.
- Do not make the AppHost load the dependencies of an application in order to talk to it.
- Seen in: https://github.com/microsoft/aspire/discussions/878#discussioncomment-9597517, https://github.com/microsoft/aspire/issues/5237#issuecomment-2337507317
- SeeAlso: [[OneModelFromLaptopToDeployment]], [[DeclareNowDecideLate]]
