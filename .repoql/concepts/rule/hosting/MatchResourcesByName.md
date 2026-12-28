---
description: "Compare resources by name, not by object, because one object may be replaced by another while the model is built."
tags:
  - "ResourceNameComparer"
  - "Dictionary<IResource>"
  - "HashSet<IResource>"
  - "reference equality"
  - "PublishAsDockerFile"
  - "bait and switch"
category: rule
subcategory: hosting
universal: false
relevance: "file:///src/Aspire.Hosting/{Pipelines,Orchestrator}/*.cs;file:///src/Aspire.Hosting/Dcp/*Creator.cs;file:///src/Aspire.Hosting*/**/*{EnvironmentContext,EnvironmentResource,PublishingContext,InfrastructureBuilder}.cs;file:///src/Aspire.Hosting/ApplicationModel/ResourceExtensions.cs;!file:///**/api/**"
---

## Capsule: MatchResourcesByName

**Invariant**
Compare resources by name, not by object, because one object may be replaced by another while the model is built.

**Why**
Some methods remove a resource from the model and put a different object with the same name in its place. `PublishAsDockerFile` does this when it turns an executable into a container. References made earlier still point to the old object. A lookup by object then finds nothing, and the usual result is a missing dependency or setting instead of an error.

**Example**
`new Dictionary<IResource, T>(new ResourceNameComparer())`. The Compose, Kubernetes, Container Apps and App Service environments all build their maps this way.

**Depth**
- This applies to sets, lookups and `Distinct` as well as dictionaries.
- The name is the identity. Two resources cannot share one, and it is not the name used in the cloud.
- A few places still compare by object. Check whether a resource can be replaced before it reaches them, and do not copy them.
- SeeAlso: [[OneModelFromLaptopToDeployment]], [[AwkwardCodeIsAMissingConcept]]
