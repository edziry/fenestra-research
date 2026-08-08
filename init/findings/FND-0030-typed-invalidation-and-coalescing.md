# FND-0030: Typed invalidation and coalescing are credible candidates

Status: complete
Questions: RQ-0009, RQ-0015, RQ-0016, RQ-0017, RQ-0035, RQ-0037
Platform scope: cross-platform UI pipeline
Confidence: high

## Statement

Maintained retained UI engines independently classify invalidation by work type,
propagate it to bounded processing roots, and coalesce repeated requests before a
frame. This supports a typed invalidation candidate for Fenestra but does not
establish its exact flags, propagation rules, or performance.

## Evidence

- SRC-0126 records Qt dirty states for transform, structure, geometry, material,
  opacity, and blocked subtrees.
- SRC-0127 records Flutter's separate layout, compositing, paint, and semantics
  phases, its relayout and repaint boundaries, and duplicate-frame suppression.
- SRC-0113 records Masonry invalidation flags that schedule later retained-tree
  passes rather than reconciling application data directly.
- SRC-0131 records Salsa's alternative dependency and revision model for pure
  incremental computations.

## Analysis

Explicit classes make causes, propagation, phase work, and fallback behavior
observable. Boundaries can avoid repeatedly visiting clean ancestors or
descendants, while a dirty marker and pending-frame state can collapse repeated
mutations. A pure dependency graph may complement this for selected derived
values, but it has different mutation and side-effect constraints.

## Counterevidence and limitations

- The engines use different tree ownership, layout, rendering, and scheduling
  contracts.
- Flags can become incorrect or overly broad, and dependency tracking can retain
  excessive edges and memo values.
- Coalescing a frame request does not bound the amount of work inside the frame
  or the number of renderer submissions in flight.

## Architecture impact

- Keep explicit typed causes, phase queues, boundaries, and full recomputation
  as separate EXP-0001 and EXP-0006 variants.
- Record propagation paths and nodes visited so correctness and granularity are
  testable rather than implicit.
- Do not freeze the initial instrumentation vocabulary as public API.
