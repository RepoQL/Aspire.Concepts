---
description: "Aspire never guesses that one resource depends on another; the author writes every reference."
tags:
  - "WithReference"
  - "WaitFor"
  - "WithParentRelationship"
  - "dependency graph"
  - "references"
  - "inference"
category: principle
universal: true
---

## Capsule: RelationshipsAreExplicit

**Invariant**
Aspire never guesses that one resource depends on another; the author writes every reference.

**Why**
The model is what a reader trusts to understand the app. A guessed link would put something in the graph that nobody wrote, and it would be wrong exactly when two things only look related. When a relationship seems obvious from a name or a matching value, add an API that lets the author state it.

**Example**
A service gets the connection string for Postgres because its author called `WithReference(db)`. Having both in the same AppHost connects nothing.

**Depth**
- The test: can you point at the line where the author asked for this relationship?
- Referencing and waiting are separate statements. `WithReference` passes values; `WaitFor` orders startup.
- NotThis: no defaults. Aspire may fill in detail behind a relationship the author did state. `WaitFor` on a child resource also waits for its parent, and deliberately does not record that as a relationship.
- SeeAlso: [[OneModelFromLaptopToDeployment]]
