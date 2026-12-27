---
description: "Do the right thing automatically; if you cannot, detect it; add an option only when neither works."
tags:
  - "options"
  - "settings"
  - "defaults"
  - "configuration"
  - "detection"
  - "AddCommand"
  - "usability"
  - "pit of failure"
category: wisdom
subcategory: design
universal: false
relevance: "file:///src/**"
---

## Capsule: MakeTheRightThingAutomatic

**Invariant**
Do the right thing automatically; if you cannot, detect it; add an option only when neither works.

**Why**
Every option is a decision handed to someone who knows less than you do, and every step a person must remember is one that some will forget. When the fix is telling people to set one thing to match another, the system already has what it needs to do it for them. The limit is intent: a tool that changes a project and is not sure what was meant must ask or stop.

**Example**
A script that ran `aspire add` with a partial name used to get the first match installed. Now it stops with an error unless the name is exact, and a person at a terminal is asked to confirm.

**Depth**
- The test: if the documentation has to explain this step, why is the code not doing it?
- Asked for a setting, first ask whether the behaviour can be improved so that nobody needs it.
- Do not ask the user for something the tool already worked out.
- An option with only one sensible value is not an option. Remove it.
- NotThis: guessing. Automatic is for when the answer is known.
- Seen in: https://github.com/microsoft/aspire/issues/7046#issuecomment-2597378371, https://github.com/microsoft/aspire/issues/7882#issuecomment-2697995469, https://github.com/microsoft/aspire/issues/17724
- SeeAlso: [[UnknownIsAnAnswer]], [[RelationshipsAreExplicit]]
