# EXP-0009: Mobile-awareness architecture audit

Status: proposed
Owner: unassigned
Questions: RQ-0052
Primary requirements: REQ-PLAT-003, REQ-TEST-001
Feasibility gates: FG-0004 partial, FG-0010 partial
Decision: ADR-0001

## Hypothesis

The desktop-first core can keep input, lifecycle, scale, safe-area, resource,
and surface contracts explicit enough that a later mobile backend is not blocked,
without implementing Android, iOS, a VM, or a mobile support tier now.

## Method

This is an architecture audit plus disposable simulation, not a product backend
or performance claim. Exercise the core through a fake platform adapter that
can model:

- touch-first and multi-touch input with no mouse or hover;
- gesture arbitration, cancellation, and stylus or pen distinctions;
- variable density, orientation, and safe-area insets;
- virtual keyboard and visible-area changes;
- foreground, background, suspend, resume, and process-state transitions;
- surface destruction and recreation without process termination;
- gesture cancellation across suspend and surface recreation;
- memory pressure, resource eviction, and reduced GPU budgets;
- permission and capability results that can change with lifecycle;
- constrained filesystem and platform service availability.

## Review questions

- Which public types assume desktop windows, cursors, decorations, or global
  coordinates?
- Can one logical application surface survive native surface replacement?
- Are scale, safe areas, input modality, lifecycle, and memory pressure explicit
  data rather than process-global constants?
- Can touch semantics, accessibility, IME, and focus integrate without emulating
  a mouse?
- Does AOT component and style compilation depend on desktop-only packaging or
  dynamic loading?
- Which abstractions would become worse for Windows or Linux if generalized now?

## Success conditions

- Every desktop-only assumption is removed, isolated behind a backend contract,
  or recorded with a deliberate later migration path.
- The simulated lifecycle never exposes torn UI generations, stale surfaces,
  leaked resources, or unbounded recovery work.
- The audit does not add untested mobile branches to production APIs or claim
  Android or iOS support.
- Required future changes are classified by reversal cost and do not hide a
  second renderer, runtime, or ownership model inside the shared core.

## Artifacts

- Assumption inventory linked to architecture types and contracts.
- Fake-adapter transition traces and failure fixtures.
- Surface recreation and memory-pressure resource-lifetime results.
- Compatibility report for AOT-only and future optional-runtime directions.
- Finding and ADR input for a later dedicated mobile research goal.
