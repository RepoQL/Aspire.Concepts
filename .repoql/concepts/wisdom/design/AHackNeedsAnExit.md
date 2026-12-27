---
description: "A hack is acceptable when it is named, contained, and you know what will replace it."
tags:
  - "workaround"
  - "hack"
  - "technical debt"
  - "TODO"
  - "tracking issue"
  - "special case"
  - "temporary"
category: wisdom
subcategory: design
universal: false
relevance: "file:///src/**"
---

## Capsule: AHackNeedsAnExit

**Invariant**
A hack is acceptable when it is named, contained, and you know what will replace it.

**Why**
Shipping sometimes matters more than waiting for the right design, and pretending otherwise only hides the hacks. The damage comes when one goes unlabelled and is copied, because then it is the design. Say that it is a hack, keep it in one place, and write down what has to happen for it to go.

**Example**
Waiting on a parameter used to hang, because parameters never start or stop. The first fix was a special case, described as one and linked to the design it was waiting for. A month later `IResourceWithoutLifetime` replaced it. When parameters became changeable at run time, they stopped using that too.

**Depth**
- The test: if this is still here in a year, will a stranger know that it was meant to leave?
- Put the link and the condition in the comment: remove this when that issue is fixed.
- A hack that appears in a second place is telling you that a concept is missing.
- When the replacement covers everything the hack did, delete the hack in the same change.
- Seen in: https://github.com/microsoft/aspire/pull/7314, https://github.com/microsoft/aspire/pull/7826, https://github.com/microsoft/aspire/pull/10851, https://github.com/microsoft/aspire/pull/262#discussion_r1357583162
- SeeAlso: [[AwkwardCodeIsAMissingConcept]]
