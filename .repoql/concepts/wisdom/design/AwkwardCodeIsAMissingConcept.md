---
description: "When code needs a special case or has to guess, look for the concept the model is missing."
tags:
  - "special case"
  - "missing primitive"
  - "heuristic"
  - "model"
  - "NetworkIdentifier"
  - "GetComputeResources"
  - "workaround"
category: wisdom
subcategory: design
universal: true
relevance: "file:///src/**"
---

## Capsule: AwkwardCodeIsAMissingConcept

**Invariant**
When code needs a special case or has to guess, look for the concept the model is missing.

**Why**
A special case makes one situation work and leaves the next one to be found by a user. It is also evidence: the code is awkward because it needs to know something the model cannot tell it. Name that thing and the awkward cases usually go away together. Before you write the branch, finish the sentence "this would be simple if the model knew…".

**Example**
Containers kept being given addresses they could not reach, and each fix swapped one host or port for another. The missing idea was which network is asking. `KnownNetworkIdentifiers` now names the networks, so an endpoint can be resolved for the one that will use it.

**Depth**
- The test: would the next similar resource need this branch too?
- A filter that answers two questions is the same smell. Whether a resource should be deployed is a different question from whether other resources may refer to it.
- If a fix for a guess keeps breaking its neighbours, stop refining the guess and let the author say what they mean.
- NotThis: a new concept for every oddity. If only the appearance differs, use the concept you have.
- Seen in: https://github.com/microsoft/aspire/pull/3013#discussion_r1531063863, https://github.com/microsoft/aspire/issues/8574#issuecomment-2781655218, https://github.com/microsoft/aspire/issues/15900
- SeeAlso: [[RealCasesBeforeAbstractions]], [[AHackNeedsAnExit]]
