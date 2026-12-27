---
description: "Adding a resource to the model only describes it; nothing starts, connects or provisions until the host acts on the model."
tags:
  - "inert"
  - "resource"
  - "constructor"
  - "lifecycle"
  - "annotations"
  - "eventing"
  - "orchestrator"
  - "side effects"
category: principle
universal: true
---

## Capsule: DescribingIsNotDoing

**Invariant**
Adding a resource to the model only describes it; nothing starts, connects or provisions until the host acts on the model.

**Why**
The same description is run, published, inspected and tested. If describing a resource also did something, publishing would start containers and a test could not build the model without the services behind it. Put work in lifecycle events, pipeline steps or the orchestrator, where the host decides when it happens.

**Example**
`builder.AddRedis("cache")` returns a builder around a `RedisResource`, which is data: a name, endpoints, annotations. The container starts later, when the orchestrator reads the model.

**Depth**
- The test: can this AppHost be built on a machine with no network and no container runtime?
- A constructor or an `Add*` method records state. It does not open a connection, start a process or wait for one.
- A value that is not known yet is held as a reference or a callback, not fetched early.
- NotThis: a resource class with no methods. Some generate templates or contribute pipeline steps, and those run when the host calls them.
- SeeAlso: [[OneModelFromLaptopToDeployment]]
