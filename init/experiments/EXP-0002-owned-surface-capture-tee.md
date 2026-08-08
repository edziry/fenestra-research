# EXP-0002: Owned-surface capture tee

Status: proposed
Owner: unassigned
Questions: RQ-0019, RQ-0026, RQ-0027, RQ-0028, RQ-0029, RQ-0030, RQ-0034
Feasibility gates: FG-0004 partial, FG-0007 partial, FG-0009 partial

## Hypothesis

A renderer and presentation architecture can expose Fenestra-owned offscreen and
presented surfaces to a conversion and encoder path with zero CPU pixel copies
on at least one supported fast path, explicit GPU operations, safe
synchronization, and a bounded copy-based fallback.

## Ordering constraint

Run this experiment after EXP-0001 establishes basic presentation, but before
closing the GPU abstraction, render-target, swapchain, or native interop decision.

## Alternatives

Compare at least:

1. Render once to a shareable intermediate, then present and encode from it.
2. Render to the presentation path, then copy or export into an encoder-compatible
   resource.
3. A bounded CPU or shared-memory fallback where direct GPU import fails.

Run the owned offscreen surface and owned presented window as separate source
classes.

## Required observations

- Raw video frame contract and format renegotiation behavior.
- Copy ledger for render, present, conversion, cross-adapter transfer, and encode.
- Resource allocator, adapter identity, handle rights, import, acquire and release
  synchronization, lease return, retirement, and device loss.
- RGBA conversion, alpha strategy, color metadata, crop, scale, odd dimensions,
  and stride correctness.
- Encoder queue depth, active hardware proof, output timing, and bounded fallback.
- Resize, minimize or occlusion, format change, monitor move, GPU reset, stalled
  consumer, and shutdown.

## Completion and disposition conditions

- Every tested path receives one disposition: `zero-cpu-fast-path` when it has no
  CPU pixel mapping or readback, `bounded-copy-fallback` when measured copies meet
  the ratified gates, or `unsupported` with an explicit capability reason.
- Every path lists known GPU operations and marks unobservable internal copies as
  unknown rather than inferring their absence.
- The fallback stays within predeclared memory, queue, frame-age, and latency
  bounds.
- Synthetic reference scenes pass ratified pixel and color tolerances.
- Lifetime and synchronization tests show no stale read, corruption, leak, or
  use-after-release.
- Unsupported adapter and format combinations fail predictably or use the
  declared fallback.

If no tested path earns `zero-cpu-fast-path`, the fast-path hypothesis is
rejected. The experiment may still support a conditional architecture and gate
disposition when a bounded-copy fallback satisfies every mandatory budget.

## Failure conditions

- The selected renderer boundary prevents required sharing before an alternate
  architecture is evaluated.
- Copy or synchronization cost exceeds a mandatory ratified gate on every path.
- Resource loss, resize, or policy change leaks data or leaves unbounded state.

## Artifacts

- Probe source and environment manifests.
- Per-path capability matrix and copy ledger.
- Raw timings, GPU traces, memory measurements, and checksums.
- FND records and an input to the GPU architecture ADR.

This experiment does not establish feasibility for third-party windows,
monitors, regions, or complete desktop composition.
