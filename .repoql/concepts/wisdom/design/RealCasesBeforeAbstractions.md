---
description: "Make a few real cases work before you build the general version."
tags:
  - "premature abstraction"
  - "scenario"
  - "generalise"
  - "container runtime"
  - "integration"
  - "API design"
  - "prototype"
category: wisdom
subcategory: design
universal: true
relevance: "file:///src/**"
---

## Capsule: RealCasesBeforeAbstractions

**Invariant**
Make a few real cases work before you build the general version.

**Why**
An abstraction built from one example is a guess about the others, and once it is public it is hard to take back. Real cases show what truly varies. Begin with what someone does today without Aspire, because that is the scenario and it is also what you have to beat.

**Example**
In 2023 a request to abstract over container runtimes was turned down until enough people used a third one. The abstraction exists now, with Docker, Podman and WSLc behind it.

**Depth**
- The test: can you name two real things, already working, that this would replace?
- Ask how people do it today, then ask for the end-to-end example that prompted the request.
- Copying the first concrete case into a second is cheaper than undoing the wrong abstraction.
- Starting small is fine. Starting somewhere that cannot grow is not, so check that the first step is not a dead end.
- Seen in: https://github.com/microsoft/aspire/issues/827#issuecomment-1816566779, https://github.com/microsoft/aspire/issues/2111#issuecomment-2011329173, https://github.com/microsoft/aspire/pull/13248#issuecomment-3599857988
- SeeAlso: [[AwkwardCodeIsAMissingConcept]]
