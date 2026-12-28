---
description: "When Aspire writes to a file the user may have edited, keep what is there, and never overwrite one they cannot recover."
tags:
  - "package.json"
  - ".env"
  - "NuGet.config"
  - "aspire init"
  - "aspire update"
  - "scaffolding"
  - "overwrite"
  - "brownfield"
category: rule
subcategory: safety
universal: false
relevance: "file:///src/Aspire.Cli/{Scaffolding,Templating,Migrations,Configuration,Projects,Agents}/**/*.cs;file:///src/Aspire.Hosting.Docker/EnvFile.cs"
---

## Capsule: MergeIntoUserFiles

**Invariant**
When Aspire writes to a file the user may have edited, keep what is there, and never overwrite one they cannot recover.

**Why**
Most people add Aspire to a project that already works, and its files mean something to other tools and other people. A file that Aspire generated becomes the property of the user as soon as they edit it. What matters most is whether they can get it back, and files that are kept out of source control are the ones they cannot.

**Example**
Publishing to Docker Compose used to rewrite the `.env` file each time and wiped the values people had filled in. It now adds the keys that are missing and leaves the rest alone.

**Depth**
- Merge key by key. When a value conflicts, keep that of the user, unless Aspire cannot work with it.
- Do not change the root project to suit Aspire. Put the AppHost in its own folder with its own configuration.
- Do not add a configuration file for another tool when Aspire has a place for the setting.
- Save only what the user chose. A default that was worked out for this run should not be written down.
- Leftover lines from an older version are harmless. Do not make people edit their projects to tidy up after us.
- Seen in: https://github.com/microsoft/aspire/pull/9161, https://github.com/microsoft/aspire/pull/16895#issuecomment-4417029272, https://github.com/microsoft/aspire/pull/5773#discussion_r1772599301
- SeeAlso: [[AspireServesTheApp]], [[DeleteOnlyWhatYouCanProveIsYours]]
