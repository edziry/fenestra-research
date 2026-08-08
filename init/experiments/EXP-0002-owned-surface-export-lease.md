# EXP-0002: Owned-surface export lease

Status: proposed
Owner: unassigned
Questions: RQ-0019, RQ-0027, RQ-0028, RQ-0030, RQ-0034, RQ-0035,
RQ-0051
Primary requirements: REQ-EXPORT-001 to REQ-EXPORT-003, REQ-COPY-001,
REQ-COLOR-001, REQ-BP-001, REQ-SEC-001 to REQ-SEC-002,
REQ-RESOURCE-001, REQ-RECOVERY-001, REQ-OBS-001
Feasibility gates: FG-0004 partial, FG-0005 partial, FG-0006 partial, FG-0007,
FG-0009 partial
Decision: ADR-0001

## Hypothesis

Fenestra can export an owned offscreen or safely shareable presentable resource
through a typed, bounded lease without exposing implicit renderer ownership,
blocking UI presentation, leaking uninitialized pixels, or requiring capture,
encoding, audio, or transport behavior in the core.

This experiment contains no native capture, encoder, or media pipeline.

## Preconditions

- EXP-0001 presents a frame with explicit target, submission, completion, and
  resource-retirement ownership.
- Renderer, target, swapchain, and GPU interop choices remain reversible.
- The draft lease schema fixes descriptor, format, color, alpha, dimensions,
  damage, generation, device, acquire and release synchronization, return,
  cancellation, timeout, and loss fields.
- Exact environment, workload, copy, wait, memory, recovery, and abuse-test
  boundaries are ratified before a run receives a verdict.

## Path variants

Test each backend only where the required primitives are available:

1. Render into a shareable intermediate used by presentation and export.
2. Render for presentation and export or copy into a separate GPU resource.
3. Export an owned offscreen resource without presentation.
4. Use a bounded CPU or shared-memory copy fallback.
5. Return an explicit unsupported capability when no safe bounded route exists.

A handle, file descriptor, DMA-BUF, or native texture is a capability token, not
proof of matching device, allocation, format, synchronization, or lifetime.

## Synthetic consumers

- Same-process consumer on the renderer adapter.
- Cross-process consumer where the backend supports a safe test fixture.
- Different-adapter consumer where the environment and API make it meaningful.
- Slow consumer that returns leases near the deadline.
- Stalled or terminated consumer that never completes normal return.
- Malformed consumer descriptors and synchronization operations in negative
  tests.

Consumers import, wait, verify a synthetic pixel pattern, optionally perform a
declared copy, signal release, and return the lease. They do not capture native
windows, convert to an encoder format, encode, or transmit.

## Required observations

- Resource and lease generation, allocation, memory domain, adapter, format,
  color, alpha, dimensions, damage, and synchronization metadata.
- Every copy, mapping, readback, GPU blit, export-edge format or color
  conversion, cross-adapter transfer, wait, and ownership transition through the
  synthetic consumer edge.
- Lease creation, readiness, handoff, acquire wait, consumer hold, release wait,
  return, timeout, cancellation, and retirement timing.
- Pool occupancy in resources, bytes, and residence time; UI and renderer
  mailbox depth; frames in flight; CPU and GPU memory.
- Resize, scale, format, color-mode, adapter, device-loss, consumer-loss, and
  shutdown transitions.
- Handle rights, inheritance, duplicate close, stale generation, wrong device,
  oversized descriptor, missing fence, poisoned padding, and uninitialized
  allocation behavior.

## Correctness and safety gates

- A consumer observes only the intended initialized generation and synthetic
  pixel pattern.
- Acquire and release synchronization are explicit and time-bounded.
- A resource is neither reused nor destroyed before presentation and every
  valid export lease complete.
- Lease count, bytes, age, and fallback allocations remain bounded with a slow,
  stalled, crashed, or malicious consumer.
- UI input, frame publication, presentation, recovery, and shutdown do not wait
  indefinitely for a consumer.
- Resize, device loss, adapter change, and cancellation invalidate incompatible
  future access without corrupting another surface.
- Unsupported export returns a typed result and never a successful no-op.
- A copy claim ends at the named synthetic consumer edge. No downstream
  zero-copy, capture, or encoder claim may be inferred.

## Measurements

- Export readiness and handoff p50, p95, p99, and maximum.
- Acquire and release wait distributions plus consumer hold and total lease age.
- CPU time, GPU time, copied bytes, mapped bytes, GPU operations, and
  cross-adapter operations per edge.
- Host and GPU steady, peak, post-recovery, and soak growth.
- UI update, input-to-present, present pacing, and missed deadlines while export
  consumers run and stall.
- Pool and queue occupancy, timeout, cancellation, recovery, and cleanup time.

## Success conditions

- Every required path receives `direct-export`, `bounded-copy-fallback`, or
  `unsupported` with a complete evidence-backed copy and wait ledger.
- All correctness, lifetime, security, boundedness, and recovery gates pass for
  each claimed environment.
- A failed zero-CPU hypothesis may still permit a conditional export result when
  the bounded fallback meets all ratified core budgets.
- No result is generalized to native window, monitor, region, audio, encoder, or
  transport support.

## Artifacts

- Versioned lease schema and backend capability matrix.
- Synthetic producer and consumer source with build instructions.
- Environment manifests, raw traces, checksums, and copy or wait ledgers.
- Pixel, lifetime, rights, malformed-input, stall, cancellation, and recovery
  results.
- Findings for each observed path and ADR input for the final export contract.
