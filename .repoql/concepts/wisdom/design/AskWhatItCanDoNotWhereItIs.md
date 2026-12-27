---
description: "Test for the ability you need, never for the environment you think you are in."
tags:
  - "capability"
  - "environment check"
  - "CI detection"
  - "IsRunningInCI"
  - "interactivity"
  - "ICliHostEnvironment"
  - "run mode"
category: wisdom
subcategory: design
universal: false
relevance: "file:///src/**"
---

## Capsule: AskWhatItCanDoNotWhereItIs

**Invariant**
Test for the ability you need, never for the environment you think you are in.

**Why**
An environment check answers the wrong question. CI is one place without a person at the keyboard, but so is a script, a pipe and an agent. Code that asks about the place has to be told about each new one, while code that asks about the ability already works there. When you reach for "are we in X?", write down what you would do with the answer and ask for that.

**Example**
`aspire add` does not check for CI before it prompts. It asks `ICliHostEnvironment.SupportsInteractiveInput`, and the class behind that question is where CI variables are read.

**Depth**
- The test: name a second environment that should behave the same way. Does your check cover it?
- An application should not ask whether Aspire is running it. Give it a setting that says what to do.
- An integration that knows about one host environment has the dependency backwards. Let the environment adapt the model instead.
- Something must detect the environment in the end. Do it once and publish what it means.
- Seen in: https://github.com/microsoft/aspire/pull/12135#issuecomment-3417549968, https://github.com/microsoft/aspire/issues/8999#issuecomment-3408262643, https://github.com/microsoft/aspire/pull/6491#discussion_r1818459160
- SeeAlso: [[AskWhatItCanDo]], [[EveryFactHasOneOwner]]
