# EXP-0006: Invalidation and scale workloads

Status: proposed
Owner: unassigned
Questions: RQ-0005, RQ-0006, RQ-0008, RQ-0009, RQ-0013 to RQ-0019,
RQ-0021, RQ-0035, RQ-0036
Primary requirements: REQ-REACT-002, REQ-LAYOUT-001 to REQ-LAYOUT-004,
REQ-TREE-001, REQ-INV-001, REQ-HIT-001, REQ-FRAME-001,
REQ-RENDER-003, REQ-RESOURCE-001, REQ-RECOVERY-001, REQ-BP-001,
REQ-OBS-001
Feasibility gates: FG-0001 partial, FG-0002 partial, FG-0004 partial,
FG-0009 partial

## Hypothesis

Direct reactive updates, local structural reconciliation, incremental relayout,
typed invalidation, full-rebuild fallbacks, bounded caches, and snapshot or
command publication can remain correct and meet ratified budgets across
representative sustained high-churn workloads.

This experiment compares the alternatives in
[invalidation-and-scene-alternatives.md](../architecture/invalidation-and-scene-alternatives.md).
It must report crossovers rather than assume granular work is always faster.

## Layout semantics conformance lane

Conformance runs before invalidation optimization. Feed identical typed layout
inputs into the pinned candidate engine, initially Taffy if it survives the
dependency screen, and a bounded purpose-built reference or independently
verified geometry oracle. Pin exact version, commit, features, platform scale,
font inputs, rounding policy, and expected tolerances for every run.

The versioned corpus covers Block, Flexbox, Grid, intrinsic and min-content or
max-content measurement, baselines, min/max constraints, percentages, aspect
ratio, overflow and scroll containers, positioned content, nested direction and
RTL, writing-direction effects retained by the product boundary, and
fractional-scale rounding. It includes text, images, replaced-like custom
widgets, nested constraints, dynamic child insertion, and resize.

Run the full corpus independently through every engine lane. Only after a lane
matches the ratified geometry oracle may it participate in the `L1` to `L3`
incremental-layout sweep. Report semantic gaps as adapted or unsupported product
semantics; never hide them inside invalidation results or call engine agreement
alone correctness.

## Orthogonal experiment axes

Keep the causes of cost separable:

- `U1` full description reconciliation, `U2` direct typed slots, and `U3`
  direct slots plus local keyed structural reconciliation.
- `I1` full derived rebuild, `I2` explicit typed dirty phases, `I3`
  dependency-tracked pure values, and `I4` hybrid dirty phases plus selected
  dependency-tracked pure values.
- `L1` full layout, `L2` merged dirty roots with intrinsic propagation, and
  `L3` dirty roots plus memoized measurement and equality cutoffs.
- `S1` rebuilt display list, `S2` mutable retained tree, `S3` immutable retained
  segments, and `S4` a hybrid only if a viable candidate exists.
- `D1` full damage, `D2` union rectangle, `D3` bounded rectangle set, and `D4`
  fixed tiles.

Run a completely full oracle lane, the complete ratified candidate lane, and
pairwise isolation cells. Do not run or interpret the full Cartesian product.
Every cell receives identical logical mutations and the same renderer and
presentation configuration where the representation permits it.

## Proposed workload matrix

Numeric performance gates still require ratification. Start with this sweep and
adjust only through a versioned protocol amendment:

This specialized crossover sweep supplements rather than replaces the ratified
small, typical, and stress workload anchors in
[ratification-slate.md](../ratification-slate.md). Every decision run includes
the applicable ratified anchor plus the focused sweep points needed to locate a
crossover.

| Dimension | Proposed values |
| --- | --- |
| Retained nodes | 1,000; 10,000; 100,000 |
| Tree shape | wide; deep; balanced; repeated component subtrees |
| Mutated nodes per epoch | 1; 0.1 percent; 1 percent; 10 percent; 100 percent |
| Reactive writes per epoch | 1; 10; 100; 1,000; 10,000 |
| Unique values after coalescing | 1; 10; 50; 100 percent of writes |
| Dependency topology | shallow fanout; deep chain; diamond; local forest; deliberate cycle |
| Structural fragment size | 1; 10; 100; 1,000; 10,000 keyed children |
| Damaged surface area | 0.1; 1; 5; 20; 50; 100 percent |
| Damage regions | 1; 8; 32; 128; 512 |
| Mutation locality | one subtree; dispersed; ancestor-wide; global |
| Display-list stability | static; property-only; local rebuild; full rebuild |
| Windows | one; two independent; four simultaneous |
| Refresh request | 60; 120; 144 Hz where supported |
| Submissions in flight | 1; 2; 3; 4; 8 through controlled completion delay |

Representative families include:

- Local and global selector or inherited-style changes.
- Text-heavy content with intrinsic-size changes and equal derived results.
- Virtualized scrolling with insert, remove, move, and retained transforms.
- Continuous resize, fractional scale, animation, and input bursts.
- Sustained telemetry-like property churn concurrent with input.
- Keyed list reorder, insert, remove, and subscription churn.
- Local token updates and a global theme swap.
- Layout-avalanche chains plus cases whose recomputed geometry stays equal.
- Composition-only animation contrasted with layout-affecting animation.
- Nested clips, opacity, blur or readback effects, and custom drawing with known
  and unknown bounds.
- Slow present, occlusion, cache pressure, device loss, and resource churn.

Avoid creating all Cartesian combinations. Define pairwise coverage plus focused
stress combinations, record the generation seed, and preserve any minimized
correctness failure as a regression fixture.

## Damage strategy sweep

Compare:

- Full surface damage.
- One union rectangle.
- A rectangle vector with explicit merge rule and caps of 8, 32, 128, and 512.
- Tile bitsets with 128, 256, and 512 device-pixel tile edges.
- Per-segment old and new paint regions where the scene lane supports them.

For every run record pre-merge area, final area, region count, fragmentation,
CPU tracking time, primitives selected, raster pixels, command recording, GPU
time, present behavior, and retained history bytes. Lost buffer history,
unbounded drawing, or incompatible readback must exercise the declared full
fallback and remain in the result set.

## Hit-test index sweep

Compare all query results with an exact reverse paint-order oracle:

1. Reverse flat scan.
2. Retained tree traversal with subtree bounds.
3. Dynamic R-tree with incremental insert, remove, and bound updates.
4. Bulk-loaded R-tree or comparable bounding hierarchy rebuilt per stable epoch.

Use sparse and highly overlapping scenes from 100 through 100,000 interactive
nodes, mutation rates from zero through 100 percent, and query loads of 60, 240,
and 1,000 points per second. Measure index update or rebuild time, query time,
memory, candidates returned, exact geometry checks, and topmost-order filtering.

## Scheduler and lifetime sweep

- Burst 1, 10, 100, and 1,000 mutations before a frame callback and during frame
  construction; record requests, coalescing, successor frames, and mutation age.
- Sustain 1, 10, and 60 seconds of reactive writes above presentation rate;
  verify bounded backlog, fair input service, cancellation, and recovery after
  pressure stops.
- Delay present and GPU completion independently and together. Verify bounded
  publication mailboxes and deferred-retirement queues.
- Churn textures, buffers, display-list segments, and surfaces while varying the
  submissions-in-flight lane.
- Confirm that cache eviction eligibility does not cause destruction or reuse
  before the last referencing submission completes.
- Exercise no visible window, one window, and independent windows with unequal
  refresh and occlusion state.

## Correctness first

- Compare incremental results with a clean full rebuild and full redraw oracle.
- Validate pixels within declared tolerances, layout geometry, hit testing,
  semantic state, and event targets.
- Verify that every mutation invalidates all and only the required dependency
  classes before interpreting performance.
- Verify old and new damage, removal, buffer history, effect expansion, and full
  fallback independently of native partial-present availability.
- Verify that hit-test state and scene output refer to a documented committed or
  presented generation.
- Verify that no retired GPU object is destroyed or reused before observed
  completion of its last referencing submission.

## Measurements

- Update, style, intrinsic-size, layout, scene, raster, submit, and present time.
- Reactive writes and coalesced writes, derived values evaluated and equal,
  components executed, fragments reconciled, nodes diffed, slots changed,
  dependency edges created or removed, and disposed callbacks observed.
- Dirty layout roots, relayout nodes, ancestor and descendant propagation depth,
  measurement cache keys, hits, misses, and equality cutoffs.
- Dirty causes, dependency edges, nodes, regions, pixels, operations, upload
  bytes, and resources recomputed or redrawn.
- Diff, damage merge, index maintenance, display-list recording, command
  encoding, and cleanup time as separate stages.
- Allocations, CPU and GPU memory, retained history, cache hit and eviction,
  publication depth, submissions in flight, deferred-retirement bytes, and
  frame age.
- Idle and mutation-heavy wakeups, CPU and GPU utilization, and power when the
  ratified hardware and measurement method make a defensible reading possible.
- Input latency, missed frame deadlines, and recovery after pressure is removed.
- p50, p95, and p99 plus raw samples; do not report only averages.

## Crossover analysis

For every environment compare:

```text
T_incremental = T_signal + T_derived + T_component_eval + T_local_diff
              + T_style + T_incremental_layout + T_regions + T_dirty_build
              + T_dirty_gpu + T_partial_present
T_full = T_full_update + T_full_layout + T_full_build + T_full_gpu
       + T_full_present
```

Map the measured crossover against reactive fanout, fragment size, dirty layout
roots, propagation depth, dirty-node ratio, damaged-area ratio, region count,
fragmentation, primitive count, effect flags, upload bytes, surface size, cache
pressure, and submissions in flight. Report confidence intervals and
repeat near each apparent boundary.

An optional adaptive policy may be simulated after raw crossovers exist. It must
use bounded state, record every input and choice, include hysteresis, and compare
its decision overhead and error rate with static and always-full baselines. Do
not copy numeric heuristics from Qt, Flutter, WebRender, Skia, or Salsa.

## Success conditions

- Every adopted layout behavior has a versioned geometry oracle and every
  candidate reports pass, adapted, or unsupported independently from its
  incremental performance.
- Incremental output matches the full-rebuild oracle for every mutation corpus.
- Hit-test variants match the exact oracle for every query corpus.
- Requests, queues, submissions, caches, and retired resources remain within
  ratified bounds.
- Sustained churn does not starve input, leak subscriptions or effects, or leave
  unbounded work after pressure stops.
- The study identifies measured crossover points for granular versus full work.
- The study separates update, invalidation, layout, scene, and damage effects
  well enough to attribute each crossover.
- The study identifies update-plus-query crossovers for hit-test indexes and
  memory-plus-time crossovers for retained scene boundaries.
- No benchmark result from the tiny EXP-0001 scene is used as a scale conclusion.

## Artifacts

- Workload generator and mutation corpus.
- Layout conformance corpus, pinned engine manifests, and geometry diffs.
- Correctness oracle and failure minimization output.
- Raw traces, environment manifests, checksums, analysis scripts, and protocol
  amendments.
- Crossover maps for invalidation, damage, scene retention, hit testing,
  scheduling, and resource retirement.
- Invalidation strategy, index, and cache-budget findings without an automatic
  architecture decision.
