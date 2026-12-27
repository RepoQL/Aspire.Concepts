---
description: "Aspire serves the app and never becomes part of what it needs to run; the app must work without it."
tags:
  - "scope"
  - "non-goals"
  - "dashboard"
  - "production runtime"
  - "observability"
  - "framework"
  - "OpenTelemetry"
  - "environment variables"
category: principle
universal: true
---

## Capsule: AspireServesTheApp

**Invariant**
Aspire serves the app and never becomes part of what it needs to run; the app must work without it.

**Why**
People can adopt Aspire for an app they already have because it asks for no rewrite and can be removed. That ends once a service needs Aspire present in order to run, or once Aspire competes with the platform it deploys to. Connect through things the app would use anyway: environment variables, connection strings, HTTP and OpenTelemetry.

**Example**
The dashboard can keep telemetry between runs to help development. Its spec rules out becoming a durable production telemetry backend or replacing an observability service.

**Depth**
- The test: if Aspire were removed tomorrow, would the service still run once its configuration was supplied another way?
- Aspire is not an application framework, a cloud provider or a production runtime. Refuse a feature that would make it one.
- NotThis: no Aspire code in a service. Client integrations are optional libraries that set up a normal client.
- SeeAlso: [[OneModelFromLaptopToDeployment]], [[AskWhatItCanDo]]
