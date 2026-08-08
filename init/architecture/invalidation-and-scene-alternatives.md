# Invalidation and scene alternatives

Status: active
Decision: ADR-0001
Workstreams: WS-04, WS-05, WS-09, WS-10
Questions: RQ-0009, RQ-0013 to RQ-0021, RQ-0035, RQ-0036, RQ-0038,
RQ-0053
Experiments: EXP-0001, EXP-0006 to EXP-0008
Last updated: 2026-08-07

This document turns the recorded invalidation, scene, damage, hit-test,
scheduling, and resource-lifetime evidence into alternatives that can be tested.
It is not a dependency choice, final architecture, or public API commitment.

## Evidence-backed constraints

The following are recorded facts from the inspected sources:

- Qt, Flutter, and Masonry distinguish invalidation classes and defer work to
  later retained-tree passes. See
  [SRC-0126](../sources/SRC-0126-qt-quick-scene-graph.md),
  [SRC-0127](../sources/SRC-0127-flutter-framework-rendering.md), and
  [SRC-0113](../sources/SRC-0113-xilem-masonry-main-architecture.md).
- Flutter damage uses both prior paint regions and framebuffer history, and it
  expands damage around readbacks. See
  [SRC-0128](../sources/SRC-0128-flutter-engine-damage.md).
- WebRender retains tiles and interned scene records, constructs an immutable
  render-task graph per frame, and snapshots hit-test spatial state while a new
  frame is built. See
  [SRC-0129](../sources/SRC-0129-webrender-incremental-scene.md).
- Skia can record immutable pictures and attach a bulk-loaded bounding-box
  hierarchy. See
  [SRC-0130](../sources/SRC-0130-skia-pictures-and-rtree.md).
- A dynamic R-tree supports spatial search and incremental insertion and
  deletion, but overlapping bounds can require multiple subtree visits. See
  [SRC-0132](../sources/SRC-0132-guttman-rtree-paper.md).
- wgpu retains resources used by a submission until observed fence completion.
  See [SRC-0002](../sources/SRC-0002-wgpu.md).
- WebRender, Flutter, Skia, and Qt document engine-specific heuristics or cases
  where optimization bookkeeping can cost more than avoided work. See
  [FND-0035](../findings/FND-0035-engine-heuristics-need-local-crossovers.md).

These facts constrain correctness and experiment design. They do not select an
implementation.

Update production, derived invalidation, layout, scene representation, damage,
and hit-test indexing are independent axes. A benchmark must not attribute the
benefit of one axis to another merely because they were tested in one combined
lane.

## Update producer alternatives

| ID | Producer | Purpose in experiments |
| --- | --- | --- |
| U1 | Re-evaluate and reconcile a complete description | Correctness and generic-reconciliation baseline, not the ratified default |
| U2 | Direct updates to registered typed property slots | Isolate non-structural reactive cost and fanout |
| U3 | Direct slots plus keyed reconciliation inside dirty structural fragments | Ratified candidate boundary for dynamic composition |

Every producer emits the same typed mutation record and enters the same
transaction. A signal or component cannot mutate layout, scene, GPU resources,
or a native surface directly.

## Invalidation alternatives

### Alternative I1: full projection rebuild

Every committed mutation rebuilds computed style, layout, semantics, hit-test
state, and scene output for the affected window.

Candidate benefits:

- Small correctness surface and deterministic oracle.
- Low bookkeeping and retained metadata.
- Potentially competitive for small or globally changing trees.

Risks to measure:

- Work scales with complete tree and scene size.
- Unrelated mutations can repeatedly trigger text, layout, and scene work.

### Alternative I2: explicit typed dirty state

Mutations record named causes, propagate them to phase boundaries, and enqueue
bounded style, intrinsic, layout, semantics, hit-test, paint, composition, or
surface work.

Candidate benefits:

- Direct observability and control of propagation and fallback.
- Work can stop at relayout, repaint, or publication boundaries.
- Repeated writes can coalesce under one dirty epoch and frame request.

Risks to measure:

- Missing propagation produces stale state; broad propagation loses benefit.
- Boundary metadata, queues, and sorting have time and memory costs.
- Cycles or changes during a pass require explicit rules.

### Alternative I3: dependency-tracked derived queries

Pure computed-style or intrinsic functions use revisioned dependencies and
memoized equality, represented by Salsa or a narrow comparable implementation.

Candidate benefits:

- Dependencies can be captured from reads rather than manually enumerated.
- Equal recomputed outputs can prevent downstream work.

Risks to measure:

- Query, dependency-edge, equality, and memo retention overhead.
- Side effects, mutable traversal, callbacks, and GPU work remain outside the
  pure query model.

### Alternative I4: hybrid invalidation

Explicit dirty state controls phases and publication while selected pure
subproblems use dependency-tracked queries.

This is a candidate combination, not the assumed outcome. EXP-0006 must compare
it with I1 through I3 under identical workloads.

## Layout alternatives

| ID | Layout strategy | Primary cost or risk to measure |
| --- | --- | --- |
| L1 | Full layout for the affected window | Complete traversal cost and simple correctness |
| L2 | Merged dirty layout roots with intrinsic propagation to ancestors and changed constraints to descendants | Root selection, repeated visits, and dependency completeness |
| L3 | L2 plus memoized measurements and equality cutoffs | Cache keys, equality cost, cycles, and stale-result risk |

All lanes retain full layout as an oracle and fallback. Global dependencies,
unknown custom measurement, invalid cache state, or failed validation must be
able to select L1 without publishing a partial generation.

## Scene publication alternatives

| ID | Representation | Publication | Primary cost to measure |
| --- | --- | --- | --- |
| S1 | Rebuilt display list | Whole immutable list per frame | Full recording, allocation, and upload |
| S2 | Mutable retained render tree | Commands or synchronized mutation | Diff correctness, locking, and duplicate state |
| S3 | Immutable retained segments | Replace changed segment references | Segment count, boundary choice, and memory |
| S4 | Hybrid tree and segments | Retained transforms or layers plus immutable draw records | Two identity domains and cache coordination |

In every alternative, the logical, semantic, layout, hit-test, scene, and GPU
representations keep explicit ownership. Sharing an arena or reference does not
merge their responsibilities.

## Damage alternatives

| ID | Representation | Candidate strength | Candidate weakness |
| --- | --- | --- | --- |
| D1 | Full surface | Minimal tracking and safest fallback | Maximum raster and present area |
| D2 | One bounding union | Constant-size metadata | Sparse changes create excess overdraw |
| D3 | Bounded rectangle set | Represents sparse changes | Merge, clipping, and fragmentation cost |
| D4 | Fixed tile bitset | Bounded indexing and retained-tile mapping | Quantized overdraw and tile-cache memory |
| D5 | Per-segment paint history | Reuses retained scene boundaries | More historical state and identity tracking |

Every incremental variant must include old and new bounds, removal damage, and
the relevant acquired-buffer history. Unknown custom-draw bounds, incompatible
readback, lost history, or unavailable partial presentation are candidate
full-damage conditions. These conditions remain subject to platform validation.

## Hit-test alternatives

| ID | Candidate | Update cost | Query shape |
| --- | --- | --- | --- |
| H1 | Reverse paint-order scan | Minimal | Stops at first exact topmost hit |
| H2 | Retained subtree bounds | Update changed ancestors | Prunes rejected subtrees |
| H3 | Dynamic R-tree | Insert, delete, and bound updates | Produces spatial candidates |
| H4 | Bulk index per stable epoch | Periodic full build | Efficient repeated queries on stable data |

All variants run exact visibility, input-policy, transform, clip, geometry, and
Z-order checks. The benchmark must include index maintenance, memory, candidate
filtering, and snapshot publication rather than query time alone.

## Candidate frame state machine

The following is an inference to test, not a final scheduler:

1. Idle receives a mutation and records typed causes.
2. Requested asks the platform for one future frame; further mutations coalesce.
3. Building consumes one committed mutation epoch and publishes an immutable
   scene and hit-test generation.
4. A mutation during Building marks one successor as needed instead of entering
   the active generation.
5. Submitted records the GPU submission index and presentation correlation.
6. Completion updates retirement state; presentation feedback updates pacing.
7. Slow presentation, occlusion, and multiple windows apply explicit bounded
   queue and latest-useful-frame policies.

Control transitions such as close, resize generation, device loss, and shutdown
remain non-droppable. A visual frame may be superseded only when resources and
state transitions do not depend on its presentation.

## Candidate GPU lifecycle

The safe-retirement fact is that submitted resources remain live until observed
completion. A candidate implementation separates:

1. Logical and scene reachability.
2. Cache residency and eviction eligibility.
3. Last submission that references an allocation.
4. Deferred retirement awaiting completion.
5. Destruction or pool reuse after completion.

Each state needs count and byte telemetry. Cache pressure may request eviction,
but it cannot bypass completion. Polling and completion callbacks should signal
bounded renderer-owned work rather than perform unbounded UI-thread cleanup.

## Crossover model to test

EXP-0006 should first separate update and layout cost:

```text
T_update = T_signal + T_derived + T_component_eval + T_local_diff
         + T_mutation_commit

T_derived_ui = T_style_match + T_intrinsic + T_layout + T_semantics
             + T_hit_test + T_scene
```

It then compares measured incremental rendering cost:

```text
T_incremental_render = T_regions + T_dirty_build + T_dirty_gpu
                     + T_partial_present
```

against measured full cost:

```text
T_full = T_full_update + T_full_layout + T_full_build + T_full_gpu
       + T_full_present
```

Candidate predictors include reactive fanout, fragment size, dirty-layout-root
count, relayout depth, dirty-node ratio, damaged-area ratio, region count,
fragmentation, effect and readback flags, primitive count, upload bytes, cache
pressure, surface pixels, and submissions in flight. Any adaptive policy must
record its inputs and choice, use bounded state, and test hysteresis. Values from
other engines are inputs to comparison, not default Fenestra thresholds.

## Correctness and failure requirements

- Compare every incremental result with a clean rebuild and full redraw oracle.
- Validate pixels, geometry, semantics, and hit targets from the same committed
  generation.
- Preserve prior bounds until damage for their replacement is published.
- Hit testing uses a documented committed or presented snapshot while a new
  frame is built.
- No GPU allocation is destroyed or reused before its last submission completes.
- Queues, dirty sets, caches, snapshots, and deferred retirement remain bounded
  under slow consumers and failure.
- Unknown bounds, failed validation, device loss, and lost surface history have
  explicit recovery or full-fallback behavior.

## Open alternatives and required evidence

No source record closes the following choices:

- Explicit invalidation versus dependency tracking versus full recomputation.
- Direct slots versus local structural reconciliation cost and boundary size.
- Full layout versus dirty roots and memoized equality cutoffs.
- Display list versus mutable retained scene versus immutable segments or hybrid.
- Rectangle set versus tiles and the threshold for full damage.
- Flat or hierarchical traversal versus dynamic or rebuilt spatial indexes.
- Static thresholds versus an adaptive per-backend cost model.

[EXP-0001](../experiments/EXP-0001-feasibility-spine.md) tests the minimal
correctness and lifecycle spine. [EXP-0006](../experiments/EXP-0006-invalidation-scale.md)
must produce the scale, crossover, and memory evidence needed to narrow these
alternatives.
