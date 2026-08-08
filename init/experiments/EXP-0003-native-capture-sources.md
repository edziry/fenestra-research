# EXP-0003: Native capture source matrix

Status: deferred
Decision: ADR-0001
Owner: OWN-ECOSYSTEM
Questions: RQ-0026 historical; a future goal must register replacement questions
Primary requirements: REQ-CAP-001 to REQ-CAP-002 and REQ-FRAMEABI-001
deferred
Feasibility gates: FG-0008 deferred

This experiment is retained as a versioned plan for a future native-capture
goal. It is not executable under the initial Fenestra core goal, does not feed
the redefined FG-0007 owned-surface export gate, and cannot block a core verdict.

## Hypothesis

Every mandatory native capture source has a permission-correct path, explicit
capability detection, a complete raw video frame contract, and a bounded fallback
or an honest unsupported result on each claimed environment.

## Source classes

Evaluate independently:

1. Fenestra-owned presented window through the platform capture API.
2. Third-party native window.
3. Monitor.
4. OS-selected region.
5. Region cropped after monitor capture.
6. Complete desktop composition, only if defined as a required capability.

EXP-0002 owns direct export of Fenestra render resources.

## Environment matrix

- Supported Windows builds and packaging, identity, integrity, and session states.
- Supported Wayland compositor, portal, desktop, sandbox, and PipeWire states.
- Native X11 and XWayland recorded separately.
- Required GPU vendor, driver, adapter, display, DPI, refresh, rotation, and HDR
  combinations.

## Required observations

- Picker and programmatic availability, consent, indicator, cancellation,
  restore, revocation, source close, and protected-content behavior.
- Minimized, occluded, resized, moved, mixed-DPI, hotplug, locked, suspended, and
  remote-session behavior where claimed.
- Cursor pixels or metadata, damage, timestamps, color, format change, and source
  termination.
- Per-edge copy ledger, CPU/shared-memory fallback, and cross-adapter behavior.
- Sensitive-content exclusion, self-capture, and recursion behavior.

## Success conditions

- Every required source and environment row has a tested permission-correct path
  and bounded fallback, or is explicitly unsupported before product commitment.
- Raw frame metadata and source lifecycle pass synthetic correctness tests.
- Revocation and source loss stop delivery and release resources within ratified
  bounds without leaking stale pixels.
- No result from owned-surface export is reused as evidence for another source.

## Artifacts

- Source capability matrix with direct evidence links.
- Permission and lifecycle traces.
- Copy ledgers and raw performance data.
- Platform-specific findings and failure records.
