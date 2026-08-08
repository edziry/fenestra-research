# EXP-0001: End-to-end feasibility spine

Status: proposed
Owner: unassigned
Questions: RQ-0005, RQ-0006, RQ-0009, RQ-0013 to RQ-0019, RQ-0021 to
RQ-0025, RQ-0035, RQ-0036, RQ-0041, RQ-0044, RQ-0047
Primary requirements: REQ-AUTH-003, REQ-REACT-002, REQ-WIDGET-001,
REQ-TREE-001, REQ-INV-001, REQ-HIT-001, REQ-FRAME-001,
REQ-RESOURCE-001, REQ-RECOVERY-001, REQ-PLAT-001 to REQ-PLAT-002,
REQ-WIN-001 to REQ-WIN-002, REQ-LINUX-001 to REQ-LINUX-002,
REQ-INPUT-001, REQ-BP-001, REQ-OBS-001
Feasibility gates: FG-0001 partial, FG-0002 partial, FG-0003 partial,
FG-0004 partial, FG-0005 partial, FG-0006 partial, FG-0009 partial

## Hypothesis

A candidate retained reactive UI core can publish coherent frame state through
an explicit snapshot or command protocol to focused Windows, native Wayland,
and native X11 UI backends while exercising the X11 path in distinct native-Xorg
and XWayland environments. It must preserve correct local structural updates,
relayout, hit testing, incremental invalidation, native frame scheduling,
transparency, and recovery.

This experiment is not intended to choose the final authoring syntax or provide
general HTML and CSS compatibility.

## Why this is first

The experiment crosses the architectural seams that constrain later choices:

```text
versioned construction and style programs
  -> reactive bindings and local dynamic fragments
  -> logical tree
  -> computed style
  -> layout
  -> scene or display list
  -> native surface
  -> presented frame
```

Input, hit testing, semantics, invalidation, and frame scheduling must join that
flow. If the boundaries are wrong, deeper crate comparisons and public API work
would optimize an architecture that cannot satisfy the platform requirements.

## Preconditions

- WS-00 has selected representative environments and ratified measurement
  budgets.
- Candidate technologies have been compared enough to choose disposable probe
  implementations without treating them as final decisions.
- Transparency, click-through, and overlay terms have precise expected behavior.
- Relevant FG gate budgets, numeric pass and fail thresholds, golden-image
  tolerances, instrumentation, frame-correlation method, clock source and
  calibration, warmup, sample count, and run duration are filled in before
  execution.

## Minimal scene

- One container, rectangle, text node, Fenestra-drawn interactive control, and
  explicitly hosted native-control probe where the environment has a viable
  candidate.
- A small typed style set that exercises inherited and layout-affecting values.
- Nested clipping, transform, opacity, and Z order.
- Keyboard focus, high-rate pointer input, pointer capture, touch, pen,
  multitouch, gesture arbitration or cancellation, and hit testing through each
  native backend where the environment exposes that modality.
- One semantic role, name, state, and action exposed to the platform adapter.
- A mutation that affects only composition, one that affects paint, and one that
  affects layout.
- One retained paint boundary with immutable drawing output.
- One custom drawing node with declared bounds and one with unknown bounds.
- One direct paint-only reactive binding, one scoped token change, and one keyed
  conditional or repeated fragment.
- Normal and per-pixel-alpha windows.
- A configurable input-transparent region where the platform supports it.

## Algorithmic variants

Run the same minimal scene through disposable variants without exposing one as a
public API:

1. Full description reconciliation, projection rebuild, scene build, and redraw.
2. Direct typed property slots plus local keyed structural reconciliation, typed
   invalidation, and full redraw.
3. The candidate update lane with old and new damage bounds.
4. Full display-list publication versus one retained immutable paint segment.
5. Full layout versus one dirty-root candidate with an equality cutoff.
6. Reverse paint-order hit testing versus retained subtree-bound pruning.

The full variant is the correctness oracle and timing baseline. The small scene
cannot establish scale crossover points.

## Mutation and invalidation matrix

Record actual propagation and phase visits for at least these mutations:

| Mutation | Candidate minimum work to verify |
| --- | --- |
| Fill or border color | Paint, scene, and damage |
| Opacity or translation with stable contents | Composition, hit test where geometry moves, and old plus new damage |
| Width, height, or layout constraint | Layout dependencies, hit test, paint, and composition as required |
| Text, font, or image metadata | Intrinsic measurement, ancestor layout as required, paint, and semantics where exposed |
| Clip or input policy | Paint or composition, hit testing, and damage |
| Insert, remove, reparent, or reorder | Structure, dependent projections, old plus new damage, and Z order |
| Surface size or scale | Surface generation, layout inputs, targets, and full fallback where history is invalid |

The table is a set of hypotheses. The oracle determines whether any listed work
is insufficient or unnecessarily broad.

## Damage correctness cases

- Move a node without changing its drawing commands and verify that both old and
  new locations are damaged.
- Remove an opaque node and verify that its old covered area is restored.
- Reuse an older buffered target and include damage accumulated since that
  target's last presented content.
- Intersect damage with a blur or readback fixture and verify required expansion.
- Report declared custom-draw bounds; unknown bounds must exercise the full
  redraw fallback.
- Disable native partial presentation independently from partial scene building
  so their costs and correctness are not conflated.

## Hit-test snapshot cases

- Query the last committed or presented snapshot while the next frame is being
  built and record which generation answers.
- Exercise overlapping nodes, transforms, nested clips, reorder, removal, and an
  input-transparent region.
- Require the reverse paint-order and hierarchical variants to return the same
  target and local coordinates.

## Input and foreign-callback cases

- Preserve a versioned event log for capture, target, and bubble phases; focus
  transfer; pointer capture and release; cancellation; default action; and the
  mutation generation observed by each handler.
- Exercise keyboard layout changes, repeat, focus traversal, clipboard, and
  drag-and-drop ordering with both accepted and canceled operations.
- Exercise mouse or touchpad, high-rate pointer motion, touch, pen pressure and
  buttons, multiple simultaneous contacts, gesture arbitration, cancellation,
  and pointer capture when the selected Tier A environment exposes them. Record
  a typed capability result where a device or protocol is unavailable.
- On Wayland, include the selected one-seat and multiple-seat rows; do not infer
  native X11 or XWayland behavior from them.
- Run a controlled peer client that attempts global observation and input
  injection against native X11 and XWayland, then compare the same attempts
  with native Wayland isolation. Record connection authority and observed scope;
  global authority is a security result, never an implied product feature.
- Remove, reparent, and recycle a captured or focused node and a keyed fragment;
  stale generational references must be rejected rather than target the reused
  slot.
- Trigger a nested application or native callback while a mutation transaction
  is open and while a frame build is in progress. The callback observes one
  committed immutable generation, holds no mutable tree or resource lock, and
  queues or performs reentrant mutation only through the declared transaction
  rule.

## Scheduling and GPU lifetime cases

- Apply batches of 1, 10, and 100 mutations before the next platform frame
  callback and verify that requests coalesce.
- Record writes, derived evaluations, fragments reconciled, slots changed, and
  layout roots for every batch.
- Mutate during frame construction and verify that at most one successor request
  is pending while no state transition is lost.
- Delay presentation and GPU completion independently. Record mailbox depth,
  submissions in flight, frame age, and deferred-retirement bytes.
- Drop the last scene and cache references to a texture immediately after submit
  and prove that it is not destroyed or reused before completion.
- Exercise resize generations, device loss, shutdown, and callbacks that become
  ready during polling. Cleanup callbacks must remain bounded.

## Runs

Run the same logical scenario through separate platform shells:

1. Supported Windows environments.
2. Representative Wayland compositor and display combinations.
3. Representative native X11 window-manager and compositor combinations.
4. Representative XWayland combinations, recorded separately from native X11.

Record unsupported behavior as a capability result rather than adding hidden
platform emulation.

## Measurements and observations

- Update, style, layout, scene-build, submit, GPU, and present timing.
- Frame deadline misses, input-to-present latency, and frame pacing.
- Cold and warm process start to first interactive frame, plus stripped binary
  contribution by selected feature route.
- Idle and animated wakeups, CPU and GPU utilization, and power when the ratified
  hardware and measurement method make a defensible reading possible.
- Dirty causes, propagation edges, phase queues, nodes visited, damage area, and
  region count for each mutation.
- Reactive writes and coalescing, derived fanout, component or fragment
  reevaluation, nodes diffed, property slots changed, dirty layout roots,
  relayout nodes, and propagation depth.
- Allocations, retained CPU memory, GPU memory, and cache growth.
- Display-list segment count, operations and bytes recorded, cache hits, upload
  bytes, submissions in flight, and deferred-retirement count and bytes.
- Full redraw versus damage-tracked cost for the same scene.
- Resize, scale change, minimize or occlusion, monitor hotplug, and device-loss
  behavior where the platform permits deterministic testing.
- Visual and input behavior for alpha, clipping, transforms, Z order, and
  click-through regions.
- Event count and order, focus and pointer-capture transitions, cancellation
  reason, input timestamp to committed generation, and input timestamp to
  presented result for every input route.
- Styling, clipping, composition, focus, input, and semantic differences between
  the drawn and hosted control families, including typed unsupported results.
- Semantic tree and action behavior through platform accessibility inspection.

## Correctness gates

- The same logical mutation produces pixels within the ratified renderer and font
  tolerance, the expected hit-test result, and semantic state on every claimed
  environment.
- Incremental output matches a clean full rebuild and full redraw for every
  mutation and acquired-buffer-history case.
- Hit testing never combines spatial data, order, clips, or transforms from
  different published generations.
- Every event route, focus transfer, pointer-capture transition, gesture winner or
  cancellation, clipboard or drag-and-drop result, and stale-reference rejection
  matches the versioned event oracle on each claimed environment.
- Nested foreign callbacks neither deadlock nor observe torn mutable state; no
  mutable tree, semantic, text, scene, or resource lock crosses the callback.
- Frame publication has explicit ownership and no data race or use-after-free.
- No resource is destroyed or reused before its last GPU submission completes.
- Frame requests, queues, submissions, caches, and resource retirement remain
  within ratified bounds during resize, slow present, and delayed completion.
- Unsupported platform capability is detected and reported explicitly.
- No backend requests or uses observation or injection authority broader than
  its declared contract; unavoidable X11-family authority remains an explicit
  conditional or unsupported security result.
- Device or surface loss recovers or terminates the surface cleanly.
- Every run preserves its environment manifest, raw-data checksum, exact failure
  conditions, and enough information for reproduction.

## Limits

- A candidate retained design is tested; this experiment does not eliminate
  every alternative for RQ-0014 or RQ-0018.
- The mutation matrix validates plumbing, not the complete invalidation model or
  its scalability.
- One semantic node validates an adapter seam, not the supported accessibility
  matrix.
- One text node does not validate complex shaping, editing, or IME.
- A small scene validates instrumentation, not representative performance.
- Results must be combined with EXP-0005 to EXP-0010 before the related text,
  reactive, graphics, mobile-awareness, and sustainability gates can close.

## Required follow-up

EXP-0002 tests owned-surface export leases after basic presentation works but
before the renderer and GPU abstraction decision closes. EXP-0006 tests
high-churn scale and relayout, EXP-0007 tests language and reactive-runtime
semantics, and EXP-0008 tests the complete rich 2D corpus. Native capture and
media experiments remain deferred.

## Expected artifacts

- Probe source and build instructions.
- Platform environment manifests.
- Screenshots or captures for correctness, where safe.
- Raw timing, allocation, and invalidation traces.
- Full-oracle comparisons, damage visualizations, and hit-test generation traces.
- Submission completion and deferred-retirement traces.
- Capability and failure matrix.
- FND records for observed results.
- ADR candidates only after results exist.
