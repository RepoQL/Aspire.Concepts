# Concepts

Each bullet is Name — invariant. The headings are the URI path, lowercased: AwkwardCodeIsAMissingConcept under Wisdom > design is concept:///wisdom/design/AwkwardCodeIsAMissingConcept.md. To understand a concept, read the rest — read("concept:///**/<Name>.md => structure") if you have RepoQL, else .repoql/concepts/ on disk

## Principle
- AskWhatItCanDo — The core asks what a resource can do, never which product it is; knowledge of a product stays in its integration.
- AspireServesTheApp — Aspire serves the app and never becomes part of what it needs to run; the app must work without it.
- DescribingIsNotDoing — Adding a resource to the model only describes it; nothing starts, connects or provisions until the host acts on the model.
- NoLanguageIsPrivileged — No language is privileged, for the services Aspire runs or for the AppHost that describes them; .NET is one of several.
- OneModelFromLaptopToDeployment — One application model describes the app on a laptop and in deployment; production never gets a second definition.
- RelationshipsAreExplicit — Aspire never guesses that one resource depends on another; the author writes every reference.

## Wisdom

### design
- AwkwardCodeIsAMissingConcept — When code needs a special case or has to guess, look for the concept the model is missing.
- RealCasesBeforeAbstractions — Make a few real cases work before you build the general version.

### failure
- ProveTheCauseOrShipTheDiagnostics — If you cannot show what caused a failure, make the next one explain itself instead of shipping a fix.
