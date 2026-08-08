# FND-0019: Dioxus Core is a bounded runtime candidate

Status: complete
Questions: RQ-0004, RQ-0005, RQ-0006, RQ-0014, RQ-0037, RQ-0042
Platform scope: cross-platform authoring and runtime
Confidence: high

## Statement

Dioxus Core can be evaluated independently as a component, scheduling, and
reconciliation layer that emits mutations to an external renderer. Its recorded
scope does not require adopting a browser, but it also does not provide
Fenestra's retained UI, style, layout, scene, semantic, or native backend.

## Evidence

- SRC-0110 records `VirtualDom`, components, events, async behavior, suspense,
  and the external-renderer mutation stream.
- SRC-0110 records RSX, HTML definitions, hooks, and signals as separate crates.
- SRC-0110 records stable and alpha package lines with different MSRVs and an
  unresolved documentation versus manifest license label.

## Analysis

This separation makes Dioxus Core a bounded candidate for the authoring and
update study. A disposable adapter can apply its mutation stream to
Fenestra-owned logical nodes. The experiment still has to prove identity,
lifecycle, reentrancy, cancellation, portals, multiple windows, diagnostics,
and source tracing.

## Counterevidence and limitations

- The mutation stream may not express every Fenestra operation without adapter
  state or extensions.
- Stable and alpha behavior must not be combined in one result.
- No Fenestra fixture, measurement, or lifecycle trace exists yet.

## Architecture impact

- Include Dioxus Core as one candidate in the authoring alternatives study.
- Keep Fenestra's committed logical tree authoritative during the probe.
- Do not select Dioxus Core before EXP-0001 and authoring-study evidence covers
  the full representative fixture and diagnostic corpus.
