# Experiment priority and measurement plan

Status: proposed
Scope: EXP-0001 through EXP-0006
Budget status: pending

This document turns the initial experiment set into an executable decision
sequence. It does not ratify product support, platform minimums, workloads, or
numeric budgets. Those remain pending in
[`requirements-and-gates.md`](../requirements-and-gates.md) and must be selected
before a measurement is interpreted as pass or fail.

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

Rank is decision urgency, not forced serialization. Preparation may overlap when
the dependency column permits it.

| Rank | Experiment | Earliest executable point | Hard dependencies | Primary decision unlocked |
| --- | --- | --- | --- | --- |
| 1 | [EXP-0001](EXP-0001-feasibility-spine.md) | After common preflight | WS-00 terms, environment candidates, budgets, disposable core candidates | Whether the core-to-backend frame and input seam is viable |
| 2 | [EXP-0005](EXP-0005-text-ime-accessibility.md) | Model and corpus work may start with EXP-0001; native runs need its minimal event loop and surface | Ratified text, widget, script, IME, and assistive-technology matrix | Text index model, semantic tree boundary, and per-backend Tier A feasibility |
| 3 | [EXP-0002](EXP-0002-owned-surface-capture-tee.md) | As soon as EXP-0001 presents a basic frame | EXP-0001 frame ownership and presentation seam; draft raw-frame contract | Render-target, GPU interop, synchronization, and capture-tee architecture |
| 4 | [EXP-0006](EXP-0006-invalidation-scale.md) | After EXP-0001 instrumentation and full-rebuild oracle exist | EXP-0001 mutation classes, publication seam, and telemetry | Invalidation, cache, publication, and full-work crossover policy |
| 5 | [EXP-0003](EXP-0003-native-capture-sources.md) | After source commitments and the raw-frame contract are explicit | Source-class ratification; reusable contract from EXP-0002, not its owned-export result | Capture support and fallback per source, platform, and permission model |
| 6 | [EXP-0004](EXP-0004-media-pipeline-control.md) | Synthetic-source preparation may start earlier; decision runs follow frame and source contracts | EXP-0002; EXP-0003 for every native source claimed by the run; media-boundary decision | Media adapter boundary, encoder policy, A/V timing, backpressure, and adaptation owner |

The critical path is:

```text
WS-00 ratification
  -> EXP-0001 basic presentation and instrumentation
     -> EXP-0002 owned-surface interop
        -> EXP-0003 native capture rows
           -> EXP-0004 source-to-media decision runs
```

Two early risk branches must not wait for the capture path:

```text
EXP-0001 minimal platform loop -> EXP-0005 native IME and accessibility
EXP-0001 oracle and traces     -> EXP-0006 scale and invalidation
```

Do not close the renderer or GPU abstraction decision between EXP-0001 and
EXP-0002. Do not close FG-0003 from the single semantic node in EXP-0001, or
FG-0004 from its small scene.

## Common preflight

A decision or support-claim run becomes executable only when all applicable
items are recorded:

- An accountable run owner is assigned and named collaborators do not dilute
  that ownership.
- Scenario classification and source classes are `required`, `target`,
  `exploratory`, or `deferred` as defined in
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
| EXP-0003 | BUD-CAP-001, BUD-QUEUE-001, BUD-RECOVERY-001 |
| EXP-0004 | BUD-CAP-001, BUD-STREAM-001, BUD-QUEUE-001, BUD-AV-001, BUD-RECOVERY-001, BUD-POWER-001 |
| EXP-0005 | BUD-INPUT-001, BUD-UI-001, BUD-RECOVERY-001 |
| EXP-0006 | BUD-UI-001, BUD-INPUT-001, BUD-MEM-001, BUD-POWER-001, BUD-RECOVERY-001 |

Every budget now has at least one evidence route. A row establishes measurement
ownership, not a promise that the pending budget or candidate will pass.

## Environment lanes

Exact versions and machines are pending. Each selected row receives a stable
environment ID and a complete manifest.

| Lane family | Required distinctions for investigation |
| --- | --- |
| Windows | Serviced build candidate; packaged and unpackaged identity where relevant; integrity and session state; integrated, discrete, and hybrid GPU candidates; display scale and refresh |
| Linux Wayland | Named GNOME, KDE, and wlroots candidates; compositor and protocol versions; native host and sandbox; portal, backend, PipeWire, and session manager; integer and fractional scale |
| Linux native X11 | Named X server, window manager, compositor, desktop, extensions, XIM/XKB stack, GPU driver, and display setup |
| Linux XWayland | Named Wayland compositor and XWayland version; rootless behavior, scaling, XIM, window integration, capture visibility, and security recorded independently from native X11 |
| Hardware stress | Selected Intel, AMD, and NVIDIA candidates; integrated, discrete, hybrid, same-adapter, and cross-adapter paths only where a support claim needs them |

The first reference pass should use one available row for Windows, Wayland,
native X11, and XWayland. This validates probe behavior only. Before a gate can
pass, every ratified claim row must have a measured result or an explicit,
versioned unsupported disposition.

Experiment coverage:

| Experiment | Windows | Wayland | Native X11 | XWayland |
| --- | --- | --- | --- | --- |
| EXP-0001 | Required investigation lane | Required investigation lane | Required investigation lane | Separate required investigation lane |
| EXP-0002 | Renderer and adapter paths claimed | DMA-BUF or shared-memory paths claimed | DRI3, Present, or shared-memory paths claimed | Separate translation and resource-sharing result |
| EXP-0003 | Each ratified source and identity mode | Each source through the named portal and PipeWire stack | Each source through native X extensions or declared fallback | Portal for the full compositor; X capture visibility tested separately |
| EXP-0004 | Selected source and encoder hardware rows | Selected portal, PipeWire, audio, and encoder rows | Selected X capture, audio, and encoder rows | Preserve the originating XWayland and compositor identity |
| EXP-0005 | TSF or selected text service, UI Automation, Narrator | text-input protocol, selected IBus or Fcitx, AT-SPI, Orca | XIM/XKB, selected IME, AT-SPI, Orca | Separate XIM, coordinates, focus, and accessibility behavior |
| EXP-0006 | All claimed UI presentation rows | All claimed compositors and scale modes | All claimed X server and compositor rows | All claimed compatibility rows, recorded separately |

## Minimum telemetry contract

Every trace event includes:

- Schema version, run ID, experiment ID, environment ID, commit SHA, workload ID,
  process ID, thread ID, and event sequence.
- Monotonic timestamp and clock identifier. Native input, presentation, capture,
  audio, and media timestamps are retained with an explicit clock-domain map.
- Surface, window, frame, mutation, input, capture-frame, audio-frame, and
  access-unit correlation IDs when applicable.
- Stage name, start or end marker, duration unit, result, error domain, error
  code, and recovery transition.

UI and renderer events add:

- Logical, semantic, style, layout, scene, and render revision IDs.
- Mutation class and counts of invalidated nodes, regions, and bytes.
- Dirty-region count and area, render-target size, scale, format, color space,
  alpha mode, and present result.
- CPU and GPU stage timings, frame deadline result, frames in flight, queue
  occupancy, allocation counts, host memory, GPU memory, cache size, evictions,
  and retired-resource count.

Capture and media events add:

- Source class, permission state, source lifecycle state, adapter identity, frame
  size, crop, format, color metadata, cursor mode, and damage metadata.
- Every copy-ledger edge: allocator, producer and consumer memory domain, device,
  operation, bytes, mapping or readback, synchronization primitive, wait, lease,
  and fallback reason.
- Capture, conversion, encoder, packet, decoder, and presentation queue occupancy
  in frames or units, bytes, and residence time.
- Drop, repeat, coalesce, keyframe, reconfigure, flush, drain, revocation, and
  stale-frame events.
- Audio format, sample count, channel map, clock, xrun, resample, discontinuity,
  mute, and correlated A/V timing.
- Encoder implementation, hardware-activation evidence, settings, output size,
  access-unit type, and adaptation command owner.

Text and accessibility events add:

- Text revision; UTF-8 byte, scalar, grapheme, and native range units; operation
  type; selection and caret ranges; preedit and commit lifecycle; focus owner;
  and candidate geometry.
- Semantic tree revision, accessible object ID, role, state or action change,
  callback entry and exit, reentrancy depth, blocked duration, and result.

Default telemetry must not contain captured pixels, typed text, preedit text,
clipboard data, notification content, portal tokens, shared-handle values, or
other user data. Correctness artifacts use synthetic fixtures unless a separately
approved procedure requires otherwise.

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
scheduler direction, and permission to start EXP-0002 and EXP-0006. It supplies
only partial evidence for FG-0003 and FG-0004.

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

### EXP-0002: Owned-surface capture tee

Entry:

- EXP-0001 presents a frame with explicit ownership and synchronization points.
- Renderer, target, swapchain, and GPU interop choices remain reversible.
- Owned offscreen and owned presented sources have separate raw-frame fixtures.

Measure:

- Per-edge copies, mappings, GPU operations, synchronization waits, lease age,
  conversion and encode timings, queue depth, memory, color and alpha output,
  resize, adapter move, format change, consumer stall, and device loss.

Exit:

- Every path receives a measured `zero-cpu-fast-path`, `bounded-copy-fallback`,
  or `unsupported` disposition with a complete copy ledger.
- Absence of a zero-CPU path rejects the fast-path hypothesis but may still
  support a conditional gate when the fallback meets every mandatory budget.
- Every required row has a bounded viable path or an explicit unsupported result
  compatible with the ratified scenario commitment.
- Lifetime tests show no stale read, corruption, leak, or use after release.

Unlocks: render-target and GPU abstraction decision, raw video frame ownership,
copy-ledger format, encoder interop seam, and partial FG-0004, FG-0007, and
FG-0009 evidence.

### EXP-0006: Invalidation and scale workloads

Entry:

- EXP-0001 supplies mutation classification, frame correlation, and a clean
  full-rebuild and full-redraw oracle.
- Small, typical, and stress tree shapes, mutation rates, display modes, and soak
  durations are ratified.

Measure:

- Correctness deltas plus stage time, recomputed nodes and bytes, dirty area,
  allocations, cache hit and eviction, CPU and GPU memory, queue residence,
  frame age, input latency, missed deadlines, and pressure recovery.

Exit:

- Incremental results match the oracle within the ratified tolerances.
- Cache, queue, allocation, and retired-resource behavior remains within the
  ratified bounds.
- Crossover ranges for granular work and full work are measured rather than
  selected from the EXP-0001 scene.

Unlocks: invalidation dependency classes, full-rebuild fallbacks, cache and
retirement policy, publication granularity, and the remaining scale evidence for
FG-0004.

### EXP-0003: Native capture source matrix

Entry:

- Required and optional source classes are ratified independently.
- A complete raw-frame and source-lifecycle contract is available from EXP-0002
  or a compatible versioned fixture.
- Consent, revocation, source-close, protected-content, and artifact rules are
  approved for each platform row.

Measure:

- Picker and programmatic availability, permission transitions, first-frame and
  frame-age distributions, drops, damage, cursor, timestamps, format changes,
  copies, cross-adapter work, source loss, stale delivery, and cleanup.

Exit:

- Every required source and environment pair is supported, uses a bounded
  declared fallback, or is explicitly unsupported.
- Revocation and source loss stop delivery and release resources within the
  ratified bounds without stale pixels.
- Owned export results are not reused as evidence for platform capture.

Unlocks: capture capability and fallback matrix, portal and native adapter
boundaries, per-source security disposition, and FG-0007.

### EXP-0004: Media pipeline and control loop

Entry:

- Raw video, audio, and encoded access-unit contracts are versioned.
- The source rows under test have EXP-0002 or EXP-0003 evidence.
- A maintained media stack and one adaptation owner are named; authentication,
  encryption, congestion, packetization, and remote session lifecycle remain
  outside the Fenestra core.
- Encoder, audio, impairment, quality, fallback, and soak workloads are ratified.

Measure:

- Correlated acquire-to-present stages, queues, maximum age, drops, keyframe
  response, actual hardware activation, utilization, quality, reconfiguration,
  contention, A/V skew and drift, xruns, adaptation, recovery, and stale output.

Exit:

- Queues, memory, latency, quality, drift, and recovery meet ratified bounds for
  each claimed row.
- Reconfigure, flush, drain, restart, revocation, and end-of-stream preserve
  ordering, ownership, and authorization.
- The media adapter remains replaceable and no transport security responsibility
  has leaked into the UI core.

Unlocks: frame and audio ABI disposition, encoder and fallback policy,
backpressure and adaptation ownership, media-stack boundary, FG-0008, and the
media contribution to FG-0009.

## Checkpoints and result states

After each experiment, review the affected claim rows before starting dependent
decision runs. Use `pending` while inputs or numeric budgets are unresolved,
`measured` once reproducible raw results exist, and `supported`, `conditional`,
`failed`, or `deferred` only at the relevant feasibility gate.

Stop or narrow a lane immediately when it produces corrupted state, stale pixels
after revocation, a privacy violation, an unbounded queue or resource leak, or an
unrecoverable ownership ambiguity. Performance work does not continue until the
correctness or safety failure is understood.

The final synthesis must preserve separate decisions for Windows, Wayland,
native X11, and XWayland and must link each decision to the exact experiment run,
environment manifest, raw-data checksum, finding, and gate record.
