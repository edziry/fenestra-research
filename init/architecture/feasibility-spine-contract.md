# Proposed feasibility spine contract

Status: active
Decision: ADR-0001
Workstreams: WS-01 to WS-09
Questions: RQ-0005, RQ-0006, RQ-0013 to RQ-0021, RQ-0025, RQ-0027,
RQ-0028, RQ-0035, RQ-0036, RQ-0051 to RQ-0053
Experiment: EXP-0001, with follow-up in EXP-0002, EXP-0006, EXP-0008, and
EXP-0009
Last updated: 2026-08-07

This contract defines the smallest architecture worth testing. It is not a
public API, dependency decision, or claim that incremental work is faster than a
full rebuild. Its purpose is to make ownership and failure assumptions explicit
enough to falsify them.

## Constraints

- External `.fen` and inline `ui!` are AOT authoring inputs, not DOM
  compatibility promises.
- Fenestra styles compile into a specialized typed style program linked to a
  specialized construction program through shared schemas.
- Direct reactive updates and local keyed reconciliation enter one mutation and
  invalidation protocol.
- Fenestra owns stable UI identity, semantics, invalidation, and frame state.
- Platform backends expose real capability differences instead of emulating
  parity silently.
- Presentation and owned-surface export may share renderer output, but they do
  not share lifetime implicitly.
- All queues, caches, resource pools, and retired generations are bounded.
- A correct full rebuild and full redraw remain reference fallbacks.
- Native callbacks may be reentrant and must not observe partially committed UI
  state.

## Candidate data flow

```text
`.fen` or `ui!`
  -> construction IR + style program IR
  -> typed schema linker and generated Rust
  -> reactive component bindings
  -> logical tree and stable IDs
  -> computed style projection
  -> intrinsic measurement and layout projection
  -> semantic and hit-test projections
  -> scene snapshot or display list
  -> renderer target
      -> native presentation surface
      -> optional owned-surface export lease
```

The arrows describe dependencies, not required full copies. A viable
implementation may store several projections in shared generational arenas as
long as each responsibility and valid lifetime remains inspectable.

## Representation responsibilities

| Representation | Owns | Must not own |
| --- | --- | --- |
| Construction IR | Typed component construction, child slots, keys, bindings, events, and source mapping | Runtime geometry, general DOM mutation, or arbitrary property strings |
| Style program IR | Registered typed properties, scoped match plans, states, tokens, dependencies, invalidation metadata, and source mapping | CSSOM, browser specificity, or runtime style truth |
| Component state | Application state, effects, lifecycle state | Platform handles or render resources |
| Reactive graph | Typed dependencies, structural fragment ownership, disposal, and scheduling metadata | Direct layout, scene, GPU, or platform mutation |
| Logical tree | Stable node identity, parentage, component and widget data | Final geometry or GPU objects |
| Computed style | Resolved typed values and dependency inputs | Parser syntax trees after compilation unless diagnostics require them |
| Layout | Logical geometry, baselines, scroll extents, intrinsic results | Pixel raster cache or native accessibility objects |
| Semantic projection | Roles, names, states, actions, relations, text ranges | Paint-only nodes or private password contents |
| Hit-test projection | Ordered geometry, clips, transforms, input policy | Event handlers with unrestricted lifetime |
| Scene snapshot | Ordered paint primitives, clips, layers, resources, damage hints | Mutable application state |
| Render state | Pipelines, atlases, images, targets, fences, retired resources | Widget behavior or semantic truth |
| Platform surface | Native window or surface lifecycle, input and presentation integration | Cross-platform policy hidden as platform behavior |

## Stable identity and generations

The probe should test the following candidate rules:

1. Every retained logical node has a stable ID plus a generation.
2. Derived records refer to that ID and generation, never to an unchecked raw
   pointer across a publication boundary.
3. A structural mutation creates or retires IDs transactionally.
4. A published frame references one immutable generation of all required
   projections.
5. Resources outlive the last frame or export lease that references them.
6. Reuse of an arena slot changes its generation so stale handles fail closed.

Each dynamic structural fragment and component instance also has a stable ID
plus generation. Direct property mutation is the normal lane; keyed
reconciliation is constrained to an owning dynamic fragment. Both emit the same
typed mutation records.

## Update transaction

One candidate UI transaction is:

1. Drain a bounded batch of platform, timer, task, and application messages.
2. Route input against the last committed hit-test and focus state.
3. Evaluate dirty reactive values inside a bounded UI mutation transaction.
4. Update typed property slots directly and reconcile only dirty dynamic
   structural fragments while recording typed causes.
5. Collapse replaceable writes while preserving events, lifecycle, disposal,
   cancellation, and control transitions.
6. Propagate invalidation through computed style, intrinsic measurement, layout,
   semantics, hit testing, paint, and composition dependencies.
7. Recompute affected projections, merge minimal valid layout roots, stop
   propagation when relevant inputs and outputs remain equal, or choose the
   full-rebuild oracle.
8. Validate internal invariants and atomically publish a frame generation.
9. Let the render owner consume the immutable snapshot or command batch.
10. Present, record presentation feedback, and retire resources only after all
    render and export leases complete.

If validation fails, the transaction must not publish a partial semantic, hit,
or visual state.

## Initial invalidation vocabulary

These classes are proposed instrumentation labels, not final implementation
flags.

| Class | Typical cause | Required downstream consideration |
| --- | --- | --- |
| structure | Insert, remove, reparent, reorder | Style matching, layout, semantics, hit test, paint |
| style-match | Part, variant, state, token, scope, environment input | Computed values and all properties they affect |
| intrinsic | Text, font, image metadata, content | Ancestor sizing, layout, hit test, paint |
| layout | Constraint or layout property | Descendant or ancestor geometry as required, hit test, paint |
| semantics | Role, name, state, relation, text range | Semantic projection and platform events |
| hit-test | Geometry, clip, transform, input policy, order | Spatial index and event targeting |
| paint | Color, glyph, image, border, shadow | Scene primitives and damage |
| composition | Transform, opacity, clip, layer order | Scene or compositor state and damage |
| surface | Size, scale, format, monitor, visibility | Layout inputs, targets, presentation, export negotiation |

The experiment must compare each incremental result with a clean rebuild. It
must also record when tracking a class costs more than recomputing it.

## Frame and queue ownership

### UI owner

- Owns mutable component, logical, focus, style, layout, semantic, and hit-test
  state.
- Performs native UI-thread work required by the backend.
- Never waits synchronously for arbitrary renderer, export-consumer, or
  application work while servicing a native callback.

### Render owner

- Receives immutable snapshots or explicit commands through a bounded mailbox.
- Owns GPU submission, render caches, targets, and retirement bookkeeping.
- Reports completion, device loss, pressure, and presentation observations
  without mutating UI state directly.

### Optional export consumer

- Receives an explicit owned-surface lease with format, color, alpha, extent,
  damage, synchronization, adapter, generation, and lifetime metadata.
- Returns or releases the lease within a bounded policy.
- Cannot delay UI presentation indefinitely.
- Owns every downstream media conversion, encoder, codec, or transport action
  that consumes the lease; those actions are not Fenestra frame phases.
- Native platform capture remains a separate external source path and is not an
  export-consumer action or Fenestra frame phase.

Control messages such as shutdown, surface loss, lease cancellation, and
resource invalidation are non-droppable. Superseded visual frames may be
coalesced under a declared latest-useful-frame policy, but state transitions and
resource retirement cannot be inferred from a dropped frame.

## Reentrancy rule

Platform, IME, accessibility, and application callbacks may reenter framework
code. The probe must enforce:

- No mutable tree lock is held across a foreign callback.
- Queries see the last committed generation or a documented immutable snapshot.
- Mutating reentrant work is queued for a later transaction unless an explicitly
  tested nested transaction is safe.
- Shutdown and destruction are idempotent.

This rule is an architecture hypothesis to test in EXP-0001 and EXP-0005.

## Platform surface contract

The research support matrix keeps the canonical `commitment`, `availability`,
and `observed result` axes from
[scope-and-terms.md](../scope-and-terms.md). Separately, each runtime operation
records a negotiation trace with:

1. `requested_behavior`: behavior the application asks for.
2. `detected_capability`: relevant versions, protocols, APIs, permissions, and
   current environment visible before the operation.
3. `effective_behavior`: actual result, typed absence, or declared fallback.

Candidate capability fields include:

- opaque or per-pixel-alpha presentation;
- decoration and resize policy;
- activation and keyboard focus policy;
- input region and pointer or touch pass-through;
- ordering or layer request;
- logical size, buffer size, scale, transform, and color mode;
- frame callback or presentation feedback support;
- damage and partial-present support;
- capture exclusion or sensitive-content request;
- owned-resource export and synchronization support.

An unavailable requested capability returns a typed result. It must not become a
successful no-op.

## Platform branches to preserve

- Windows message delivery, HWND lifetime, DPI contexts, composition, and
  presentation remain backend concerns. FND-0004 shows that special-window
  behaviors cannot collapse into one flag.
- Wayland configure and commit sequencing, advertised protocol versions, and
  compositor policy remain backend concerns.
- Native X11 window-manager conventions and negotiated extensions remain a
  separate backend and support matrix.
- XWayland is an explicit environment classification, not an alias for native
  X11.

The common contract carries shared intent and results; it does not erase native
ordering, permission, callback, or synchronization rules.

## Presentation and owned-surface export seam

The candidate renderer target is an explicit resource rather than an implicit
swapchain side effect:

```text
scene generation
  -> render target generation
      -> presentation operation and lease
      -> optional owned-resource export lease
          -> external synthetic consumer
```

EXP-0002 must compare a shareable intermediate, a presentation-first export or
copy, and a bounded CPU or shared-memory fallback through a synthetic consumer.
A shared handle or DMA-BUF does not by itself prove compatible adapters,
formats, synchronization, ownership, lifetime, or zero CPU pixel copies.

## Failure transitions

Every owner reports typed transitions for:

- native surface close or replacement;
- resize and scale generation changes;
- occlusion or compositor discard;
- presentation timeout or stalled consumer;
- renderer device loss or adapter change;
- lease cancellation, consumer termination, or failure to return a lease;
- incompatible format, color mode, or resource import;
- memory pressure and cache eviction;
- application panic and orderly shutdown.

Recovery creates new generations and invalidates incompatible resources. A
backend may terminate one surface without corrupting other windows. Export
authorization or compatibility loss fails closed for new leases and retires
framework-owned sensitive resources as far as the contract permits.

## Minimum observability

Every frame receives a correlation ID. The probe records:

- reactive writes, coalesced writes, derived-value fanout, component or fragment
  reevaluation, mutation causes, and invalidation classes;
- nodes and regions recomputed;
- dirty layout roots, relayout nodes, propagation depth, and equality cutoffs;
- generation publication and queue residence;
- CPU update, style, layout, scene, submit, and callback timings;
- GPU submission and presentation feedback where available;
- allocation, cache, target, and retired-resource counts;
- input event to committed generation and presented result;
- surface capability request, detected state, effective result, and fallback;
- device, surface, export-lease, and shutdown transitions.

Raw events must use named clock domains. Cross-domain latency is reported only
after calibration or an explicit correlation method.

## Alternatives the probe must not foreclose

- Full-description reconciliation as a disposable oracle versus variants of the
  ratified direct-slot plus local keyed-fragment model.
- One arena versus separate projection stores.
- Display list versus retained scene versus hybrid rendering.
- UI-thread rendering versus a dedicated render owner where native APIs permit.
- Full recomputation versus granular invalidation at different scene sizes.
- winit plus native escape hatches versus focused direct platform shells.
- wgpu and Vello versus mature native or CPU fallback renderers.

## EXP-0001 exit evidence

The spine is credible enough for deeper work only if the probe produces:

- identical declared state across logical, layout, semantic, hit-test, and scene
  projections for the minimal mutations;
- correct full-rebuild oracle comparisons;
- bounded queues and resource retirement during resize and slow presentation;
- typed capability absence and recovery behavior;
- reentrant query behavior without torn state or deadlock;
- an environment manifest and correlated trace for every claimed run;
- concrete failures or measurements that narrow the alternatives above.

The result may reject this contract. That is useful evidence and must be kept.
