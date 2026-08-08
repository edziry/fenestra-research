# FND-0015: Linux notification behavior is capability-based

Status: complete
Questions: RQ-0045
Platform scope: Linux portal and desktop notification services
Confidence: high

## Statement

The notification portal and the direct desktop notification service expose
related but environment-dependent contracts. Actions, markup, persistence,
sound, activation tokens, replacement, and process activation cannot be promised
as one uniform Linux behavior without capability discovery and tests.

## Evidence

- SRC-0066 documents the portal notification contract, application-scoped IDs,
  actions, buttons, priorities, and activation tokens.
- SRC-0103 and SRC-0104 document direct service capabilities, notification
  lifecycle, actions, close reasons, and replacement IDs.

## Analysis

A semantic Fenestra notification API can use the portal in sandbox-aware
environments and the direct D-Bus service as an alternate backend. That routing
is proposed; the sources establish only the distinct contracts and capability
surface.

## Counterevidence and limitations

- Desktop servers may ignore optional fields or expose different capabilities.
- Persistence and activation after process exit require package, desktop, and
  identity-specific observations.

## Architecture impact

- Query and record notification capabilities per environment.
- Expose user-visible degradation instead of assuming feature parity.
- Keep notification integration outside the core renderer and UI tree.
