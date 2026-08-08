# Experiment priority and measurement plan

Status: active
Decision: ADR-0001
Scope: EXP-0001 through EXP-0010; EXP-0003 and EXP-0004 are deferred
Budget status: pending

This plan orders experiments but does not ratify support, environments,
workloads, or budgets. Those inputs remain pending in
[`requirements-and-gates.md`](../requirements-and-gates.md).

## Execution rules

- Correctness, permission, privacy, ownership, and lifecycle checks run before
  performance comparisons.
- A result applies only to its recorded environment row. Native X11 results do
  not transfer to XWayland, and one Wayland compositor does not represent all
  Wayland environments.
- Reference lanes validate probes and instrumentation. Claim lanes provide the
  evidence required for a support decision.
- Unsupported behavior is a valid measured result when it is detected and
  reported. It must not be hidden behind emulation or a successful no-op.
- Every variable numeric threshold remains `pending` until WS-00 ratifies the
  related budget, workload, hardware class, and measurement procedure.
- A run collected before budget ratification may debug the probe, but cannot
  decide a feasibility gate.
- Raw observations are immutable. Reanalysis records its tool version and input
  checksum rather than replacing the original data.

## Priority order

Rank is decision urgency; preparation may overlap when dependencies permit it.

| Rank | Experiment | Earliest executable point | Hard dependencies | Primary decision unlocked |
| --- | --- | --- | --- | --- |
| 1 | [EXP-0001](EXP-0001-feasibility-spine.md) | After common preflight | WS-00 terms, environment candidates, budgets, disposable core candidates | Whether the core-to-backend frame and input seam is viable |
| 2 | [EXP-0007](EXP-0007-typed-dsl-reactive-runtime.md) | Schema and compiler work may start in parallel; integrated runs need EXP-0001 transaction and source-map seams | ADR-0001 language boundary, representative fixtures, build budgets | Exact `.fen`, `ui!`, style-program, reactive-slot, and local-reconciliation contracts |
| 3 | [EXP-0005](EXP-0005-text-ime-accessibility.md) | Model and corpus work may start with EXP-0001; native runs need its minimal event loop and surface | Ratified text, widget, script, IME, assistive-technology, and global-shortcut matrices | Text index model, semantic tree boundary, optional shortcut capabilities, and per-backend Tier A feasibility |
| 4 | [EXP-0006](EXP-0006-invalidation-scale.md) | Layout corpus starts independently; scale runs follow EXP-0001 instrumentation | Pinned layout candidates and geometry oracle; EXP-0001 mutation, publication, and telemetry seams; EXP-0007 mutation schema | Layout conformance plus reactive relayout, invalidation, cache, publication, and full-work crossover policy |
| 5 | [EXP-0008](EXP-0008-rich-2d-graphics.md) | Corpus work may start early; renderer runs need EXP-0001 scene and lifetime seams | GFX-001 corpus, color tolerances, disposable renderer candidates | Rich 2D scene contract, bounds, fallback, and renderer shortlist |
| 6 | [EXP-0002](EXP-0002-owned-surface-export-lease.md) | As soon as EXP-0001 presents an explicit target | EXP-0001 frame ownership and presentation seam; draft lease schema | Render-target, GPU interop, synchronization, and owned-surface export contract |
| 7 | [EXP-0009](EXP-0009-mobile-awareness-audit.md) | Assumption inventory starts immediately; fake-adapter transitions need the core lifecycle seam | ADR-0001 mobile boundary and core contracts under review | Desktop-only assumptions and later-mobile reversal cost |
| 8 | [EXP-0010](EXP-0010-drawn-control-design-system.md) | Reference study starts early; integrated runs follow the style, text, and scene seams | Widget corpus plus EXP-0005, EXP-0007, and EXP-0008 contracts | Default control identity, platform adaptation, theming, and ownership cost |

The critical path is:

```text
WS-00 ratification
  -> EXP-0001 basic presentation and instrumentation
     -> EXP-0007 typed authoring and reactive transaction
        -> EXP-0006 sustained high-churn and relayout
```

Other risk branches start as soon as their required seam exists:

```text
EXP-0001 minimal platform loop -> EXP-0005 native IME and accessibility
EXP-0001 scene and lifetime    -> EXP-0008 rich 2D graphics
EXP-0001 explicit target       -> EXP-0002 owned-surface export
core contract drafts           -> EXP-0009 mobile-awareness audit
EXP-0005 + EXP-0007 + EXP-0008 -> EXP-0010 drawn-control design system
```

Do not close authoring before EXP-0007, rendering before EXP-0002 and EXP-0008,
FG-0003 from EXP-0001's single semantic node, or the default control strategy
before EXP-0010.

EXP-0003 and EXP-0004 are retained but deferred by ADR-0001. They are not on the
core critical path and require a future goal before execution.

## Common preflight

A decision or support-claim run becomes executable only when all applicable
items are recorded:

- An accountable run owner is assigned and named collaborators do not dilute
  that ownership.
- Scenario classification and feature corpora are `required`, `target`, or
  `deferred` as defined in
  [`scenarios.md`](../scenarios.md).
- The exact reference and claim environment rows are named.
- Applicable budget IDs have numeric pass and fail boundaries, units, workload
  tiers, and a ratified version. Until then their values are `pending`.
- The correctness oracle, golden-data tolerance, and expected platform-specific
  differences are declared.
- Probe commit, build command, feature set, fixtures, warmup, sample count, run
  duration, power mode, and cleanup procedure are fixed.
- A monotonic clock, native timestamp domains, calibration method, correlation
  IDs, trace format, and instrumentation overhead check are selected.
- Permission, consent, protected-content, sensitive-data, and artifact-retention
  rules are approved for the run.
- Expected fault injection and termination behavior are declared.

Applicable budget registers remain:

| Evidence route | Budget IDs requiring ratification before verdict |
| --- | --- |
| [WS-01 authoring alternatives study](../architecture/authoring-alternatives-study.md) | BUD-BIN-001, BUD-BUILD-001 |
| EXP-0001 | BUD-UI-001, BUD-INPUT-001, BUD-START-001, BUD-MEM-001, BUD-BIN-001, BUD-POWER-001, BUD-RECOVERY-001 |
| EXP-0002 | BUD-CAP-001, BUD-QUEUE-001, BUD-MEM-001, BUD-RECOVERY-001 |
| EXP-0005 | BUD-INPUT-001, BUD-UI-001, BUD-RECOVERY-001 |
| EXP-0006 | BUD-UI-001, BUD-INPUT-001, BUD-MEM-001, BUD-POWER-001, BUD-RECOVERY-001 |
| EXP-0007 | BUD-BUILD-001, BUD-BIN-001, BUD-UI-001, BUD-INPUT-001, BUD-MEM-001 |
| EXP-0008 | BUD-UI-001, BUD-INPUT-001, BUD-MEM-001, BUD-POWER-001, BUD-RECOVERY-001 |
| EXP-0009 | BUD-MEM-001 and BUD-RECOVERY-001 only for simulated boundedness, not mobile product performance |
| EXP-0010 | BUD-BUILD-001, BUD-BIN-001, BUD-UI-001, BUD-INPUT-001, BUD-MEM-001, BUD-POWER-001 |

## Environment lanes

Exact versions and machines are pending. Each selected row receives a stable
environment ID and a complete manifest.

| Lane family | Required distinctions for investigation |
| --- | --- |
| Windows | Serviced build candidate; packaged and unpackaged identity where relevant; integrity and session state; integrated, discrete, and hybrid GPU candidates; display scale and refresh |
| Linux Wayland | Named GNOME, KDE, and wlroots candidates; compositor and protocol versions; native host and sandbox; desktop services and portal backend; integer and fractional scale |
| Linux native X11 | Named X server, window manager, compositor, desktop, extensions, XIM/XKB stack, GPU driver, and display setup |
| Linux XWayland | Named Wayland compositor and XWayland version; rootless behavior, scaling, XIM, window integration, resource sharing, and security recorded independently from native X11 |
| Hardware stress | Selected Intel, AMD, and NVIDIA candidates; integrated, discrete, hybrid, same-adapter, and cross-adapter paths only where a support claim needs them |

The first reference pass should use one available row for Windows, Wayland,
native X11, and XWayland. This validates probe behavior only. Before a gate can
pass, every ratified claim row must have a measured result or an explicit,
versioned unsupported disposition.

Experiment coverage:

| Experiment | Windows | Wayland | Native X11 | XWayland |
| --- | --- | --- | --- | --- |
| EXP-0001 | Required investigation lane | Required investigation lane | Required investigation lane | Separate required investigation lane |
| EXP-0002 | Renderer and lease-consumer paths claimed | DMA-BUF or bounded shared-memory paths claimed | DRI3, Present, or shared-memory paths claimed | Separate translation and resource-sharing result |
| EXP-0005 | TSF or selected text service, UI Automation, Narrator | text-input protocol, selected IBus or Fcitx, AT-SPI, Orca | XIM/XKB, selected IME, AT-SPI, Orca | Separate XIM, coordinates, focus, and accessibility behavior |
| EXP-0006 | All claimed UI presentation rows | All claimed compositors and scale modes | All claimed X server and compositor rows | All claimed compatibility rows, recorded separately |
| EXP-0007 | Build host plus claimed runtime rows | Build host plus claimed runtime rows | Build host plus claimed runtime rows | Build host plus compatibility runtime rows |
| EXP-0008 | Every claimed graphics and fallback row | Every claimed graphics and fallback row | Every claimed graphics and fallback row | Separate graphics and scale result |
| EXP-0009 | Fake adapter and architecture review; no backend support claim | Same shared-core review | Same shared-core review | Same shared-core review |
| EXP-0010 | Drawn and hosted control corpus | Drawn and hosted candidate corpus | Drawn and hosted candidate corpus | Separate compatibility result |

## Minimum telemetry contract

Every trace event includes:

- Schema version, run ID, experiment ID, environment ID, commit SHA, workload ID,
  process ID, thread ID, and event sequence.
- Monotonic timestamp and clock identifier. Native input, presentation, GPU,
  and surface-export timestamps retain an explicit clock-domain map.
- Surface, window, frame, mutation, input, component, fragment, and export-lease
  correlation IDs when applicable.
- Stage name, start or end marker, duration unit, result, error domain, error
  code, and recovery transition.

UI and renderer events add:

- Construction IR, style program, schema, logical, semantic, style, layout,
  scene, and render revision IDs.
- Reactive writes, coalesced writes, derived evaluations, fanout, component and
  fragment evaluation, nodes diffed, slots changed, dependency edges, dirty
  layout roots, relayout nodes, propagation depth, and equality cutoffs.
- Mutation class and counts of invalidated nodes, regions, and bytes.
- Dirty-region count and area, render-target size, scale, format, color space,
  alpha mode, and present result.
- CPU and GPU stage timings, frame deadline result, frames in flight, queue
  occupancy, allocation counts, host memory, GPU memory, cache size, evictions,
  and retired-resource count.

Surface export events add:

- Lease generation, consumer identity, resource size, format, color, alpha,
  device, handle class, damage, and lifecycle state.
- Every copy-ledger edge: allocator, producer and consumer memory domain, device,
  operation, bytes, mapping or readback, synchronization primitive, wait, lease,
  and fallback reason.
- Lease pool occupancy in resources, bytes, and residence time.
- Handoff, acquire wait, consumer hold, release wait, return, timeout,
  cancellation, consumer loss, and stale-generation events.

Text and accessibility events add:

- Text revision; UTF-8 byte, scalar, grapheme, and native range units; operation
  type; selection and caret ranges; preedit and commit lifecycle; focus owner;
  and candidate geometry.
- Semantic tree revision, accessible object ID, role, state or action change,
  callback entry and exit, reentrancy depth, blocked duration, and result.

Default telemetry must not contain exported pixels, typed or preedit text,
clipboard or notification content, consumer tokens, handle values, or other user
data. Correctness artifacts use synthetic fixtures by default.

## Measurement and reporting rules

- Preserve individual samples and report distributions, including p50, p95,
  p99, maximum, count, and rejected-sample reason where appropriate.
- Report CPU and wall duration separately and identify the stage boundaries used.
- Report queue occupancy in count, bytes, and residence time; a count alone is
  insufficient.
- Report memory as steady, peak, post-recovery, and growth over the declared soak.
- Report frame pacing, missed deadlines, discarded frames, drops, repeats, and
  maximum frame age separately from average throughput.
- Compare incremental output with the clean full-rebuild oracle before comparing
  timings.
- Measure instrumentation overhead with the same workload and record whether it
  changes the result classification.
- Keep Windows, Wayland, native X11, and XWayland aggregates separate. A combined
  chart may summarize them but cannot establish a support claim.

## Experiment execution cards

### EXP-0001: End-to-end feasibility spine

Entry:

- Common preflight passes for one reference row per backend family.
- Disposable candidates provide explicit frame publication and native event-loop
  seams without committing the public architecture.
- Minimal scene, three mutation classes, correctness oracle, alpha behavior, and
  input-region expectations are fixed.

Measure:

- Update through present stage distributions and input-to-present correlation.
- Pixels, geometry, hit tests, semantic state, invalidated work, damage, queues,
  allocations, memory, pacing, resize, scale, occlusion, and recovery.
- Capability discovery for transparency, click-through, and unsupported paths.

Exit:

- The reference pipeline publishes, presents, receives input, and exposes the
  semantic seam without torn state or unbounded resources.
- Every claim row is measured or explicitly unsupported before FG-0005 or
  FG-0006 uses this evidence.
- Failures identify the violated ownership or backend boundary and a bounded
  alternate to test, or the affected support claim is removed.

Unlocks: core snapshot or command boundary, platform backend separation, frame
scheduler direction, EXP-0002 execution, and EXP-0006 instrumentation
preparation. Integrated EXP-0006 decision runs still require the EXP-0007
mutation schema. EXP-0001 supplies only partial evidence for FG-0003 and
FG-0004.

### EXP-0005: Editable text, IME, and accessibility

Entry:

- The text corpus, scripts, editing operations, widget roles, native range units,
  IME combinations, and assistive technologies are ratified.
- A minimal focus, input, layout, rendering, and semantic adapter loop is usable.
- End-to-end AT tools are available; inspector-only checks are not sufficient.

Measure:

- Range conversion and round-trip correctness, grapheme operations, shaping and
  bidi output, caret and candidate geometry, focus ordering, event-to-update
  latency, callback duration, reentrancy, blocked UI time, and semantic events.

Exit:

- The editing and semantic contract is deterministic for every ratified row.
- Native IME and assistive-technology scenarios complete without corrupted
  ranges, deadlock, torn state, or an unexplained focus transition.
- Unsupported protocol, IME, or semantic behavior is scoped per environment.

Unlocks: text storage and index conversions, semantic tree and callback model,
platform IME and accessibility adapter boundaries, and FG-0003 disposition.

### EXP-0002: Owned-surface export lease

Entry:

- EXP-0001 presents a frame with explicit ownership and synchronization points.
- Renderer, target, swapchain, and GPU interop choices remain reversible.
- Owned offscreen and safely shareable presentable resources have separate lease
  fixtures and synthetic consumers.

Measure:

- Per-edge copies, mappings, GPU operations, synchronization waits, handoff,
  lease age, queue depth, memory, color and alpha output, rights, resize, adapter
  move, format change, consumer stall, cancellation, and device loss.

Exit:

- Every path receives a measured `direct-export`, `bounded-copy-fallback`, or
  `unsupported` disposition with a complete copy ledger. Whether it has zero CPU
  pixel copies is a separate measured property, not the path disposition.
- Absence of a zero-CPU path rejects the fast-path hypothesis but may still
  support a conditional gate when the fallback meets every mandatory budget.
- Every required row has a bounded viable path or an explicit unsupported result
  compatible with the ratified scenario commitment.
- Lifetime tests show no stale read, corruption, leak, or use after release.

Unlocks: render-target and GPU abstraction decision, owned-surface lease and
copy-ledger format, and partial FG-0004, FG-0007, and FG-0009 evidence. It makes
no native capture or encoder claim.

### EXP-0006: Invalidation and scale workloads

Entry:

- EXP-0001 supplies mutation classification, frame correlation, and a clean
  full-rebuild and full-redraw oracle.
- Small, typical, and stress tree shapes, mutation rates, display modes, and soak
  durations are ratified.

Measure:

- Reactive writes and fanout, local diff scope, dirty layout roots and
  propagation, correctness deltas, stage time, recomputed nodes and bytes,
  dirty area, allocations, cache hit and eviction, CPU and GPU memory, queue
  residence, frame age, input latency, missed deadlines, and pressure recovery.

Exit:

- Incremental results match the oracle within the ratified tolerances.
- Cache, queue, allocation, and retired-resource behavior remains within the
  ratified bounds.
- Crossover ranges for granular work and full work are measured rather than
  selected from the EXP-0001 scene.
- Sustained high-churn lanes neither starve input nor retain unbounded reactive
  work after pressure stops.

Unlocks: reactive update, relayout, invalidation dependency, full-rebuild
fallback, cache, retirement, publication, and scale evidence for FG-0001,
FG-0002, FG-0004, and FG-0009.

### EXP-0007: Typed DSL and reactive runtime

Entry:

- The paired `.fen` and `ui!` fixture, schemas, diagnostic corpus, source-map
  oracle, and build workloads are versioned.
- EXP-0001 supplies one common mutation and publication seam.

Measure:

- Build and diagnostic latency, generated and binary size, source-map coverage,
  reactive writes, derived fanout, component execution, fragment diff scope,
  slots changed, dependency lifetime, allocations, memory, queues, and input
  latency under sustained churn.

Exit:

- Both frontends have typed behavioral parity and actionable originating spans.
- Production needs no source parser, JavaScript runtime, or VM.
- Direct updates and local structural reconciliation remain deterministic and
  bounded through cycles, cancellation, disposal, reentrancy, and pressure.

Unlocks: exact authoring, style-linker, reactive transaction, and local
reconciliation contract plus FG-0001 and partial FG-0002 evidence.

### EXP-0008: Advanced 2D graphics corpus

Entry:

- GFX-001 primitives, assets, geometry, pixel and color tolerances, custom-draw
  contracts, and renderer lanes are versioned.
- EXP-0001 supplies scene, presentation, lifetime, and full-redraw seams.

Measure:

- Pixel and geometry correctness, bounds, damage, hit testing, semantic mapping,
  scene and GPU stages, primitive and segment counts, uploads, caches, CPU and
  GPU memory, device loss, and reduced-feature fallback.

Exit:

- The bounded corpus is correct and accessible across every claimed row.
- Incremental output matches full scene rebuild and redraw.
- Custom drawing, effects, textures, and materials preserve bounds, damage,
  resource lifetime, fallback, and bounded memory.

Unlocks: rich 2D scene contract, renderer shortlist, and FG-0004 graphics
evidence.

### EXP-0009: Mobile-awareness audit

Use EXP-0009's fake adapter to isolate desktop-only assumptions and reversal
cost without claiming mobile support. This informs FG-0004 and FG-0010.

### EXP-0010: Drawn-control design system

Run the complete drawn and hosted control corpus from EXP-0010 after its style,
text, semantic, and scene seams stabilize. This informs FG-0001 to FG-0006 and
FG-0010 without treating visual preference alone as evidence.

## Checkpoints and result states

After each experiment, review the affected claim rows before starting dependent
decision runs. Use `pending` while inputs or numeric budgets are unresolved,
`measured` once reproducible raw results exist, and `supported`, `conditional`,
`failed`, or `deferred` only at the relevant feasibility gate.

Stop or narrow a lane immediately when it produces corrupted state, unauthorized
or uninitialized exported pixels, a privacy violation, an unbounded queue,
subscription, lease, or resource leak, input starvation, or an unrecoverable
ownership ambiguity. Performance work does not continue until the correctness
or safety failure is understood.

The final synthesis preserves separate decisions for Windows, Wayland, native X11,
and XWayland and links each to the exact experiment run, environment manifest, raw-data checksum, finding, and gate record.
