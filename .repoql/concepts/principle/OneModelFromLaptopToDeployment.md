---
description: "One application model describes the app on a laptop and in deployment; production never gets a second definition."
tags:
  - "app model"
  - "run mode"
  - "publish mode"
  - "deployment"
  - "manifest"
  - "EndpointReference"
  - "ReferenceExpression"
  - "structured values"
category: principle
universal: true
---

## Capsule: OneModelFromLaptopToDeployment

**Invariant**
One application model describes the app on a laptop and in deployment; production never gets a second definition.

**Why**
Two definitions of the same app drift apart, and the difference shows up in production. One model can serve both only if its values keep their meaning until something resolves them: a local port means nothing once the app is deployed. When you add a feature, decide what it means when the app runs and what it means when it is published before you write either.

**Example**
An `EndpointReference` passed to `WithEnvironment` becomes a local address when the app runs and an expression when it is published. Reading its URL early and passing the string would bake the laptop into the deployment.

**Depth**
- The test: does this value still mean the right thing on a machine that is not this one?
- Keep endpoints, parameters, connection strings and `ReferenceExpression`s structured until run or publish resolves them.
- Branching on `IsPublishMode` is allowed and common. Each branch is a place where the two can drift, so keep it small and keep the meaning of the resource the same on both sides.
- NotThis: running and deploying identically. A database may be a container locally and a managed service in the cloud, and still be the same resource in the model.
- SeeAlso: [[DescribingIsNotDoing]], [[RelationshipsAreExplicit]]
