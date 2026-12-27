---
description: "Let setup calls record what the author wants, and work out the consequences once everything is known."
tags:
  - "annotations"
  - "BeforeStartEvent"
  - "OnBeforeStart"
  - "builder"
  - "ordering"
  - "last wins"
  - "With methods"
  - "deferred"
category: wisdom
subcategory: design
universal: false
relevance: "file:///src/Aspire.Hosting*/**"
---

## Capsule: DeclareNowDecideLate

**Invariant**
Let setup calls record what the author wants, and work out the consequences once everything is known.

**Why**
An author may call builder methods in any order and change their mind along the way. A method that acts on what it sees at that moment is wrong as soon as a later call changes the answer, and then something has to find and undo its effects. If calls only record a choice, the last one wins and nothing needs undoing.

**Example**
`AddViteApp(...).WithBun()` used to warn that Node was not installed, because the default had already added Node as a requirement. Now the package manager methods record only the choice, and the required commands are derived from the final one just before start.

**Depth**
- The test: does the result change if the author swaps two calls that should not depend on each other?
- Derive in one place, such as a before-start hook, and make it safe to run twice.
- Decide what a second call means for every method. Replacing is usually right.
- NotThis: leaving errors late as well. A value that can never be valid may be refused at the call.
- Seen in: https://github.com/microsoft/aspire/pull/12667#issuecomment-3488556483, https://github.com/microsoft/aspire/pull/18631, https://github.com/microsoft/aspire/pull/21504
- SeeAlso: [[DescribingIsNotDoing]], [[FailWhereTheUserIsLooking]]
