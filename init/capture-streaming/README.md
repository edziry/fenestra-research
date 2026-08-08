# Capture and streaming research

Status: deferred
Decision: ADR-0001
Owner: OWN-ECOSYSTEM

This directory preserves the initial native capture, audio, encoding, and
transport investigation for a future external ecosystem goal. It is not an
active Fenestra core workstream and cannot pass or fail the initial core verdict.

The only active boundary is safe export of a Fenestra-owned resource. Its
contract lives in
[the feasibility spine](../architecture/feasibility-spine-contract.md) and
[EXP-0002](../experiments/EXP-0002-owned-surface-export-lease.md). Everything
after that lease, including downstream conversion, codecs, encoding, adaptation,
and transport, belongs to an application or external crate unless a later ADR
starts a new goal. Native platform capture and audio are separate external
source paths; they do not consume the lease as capture.

The remaining material below is retained as historical evidence. Its proposed
contracts and matrices are not current core requirements.

Capture and streaming are a family of capabilities, not one path. Conclusions
must remain separate for:

1. Exporting a Fenestra-owned offscreen render surface.
2. Exporting a Fenestra-owned resource associated with a presentable surface
   through a direct resource path.
3. Capturing a Fenestra-owned presented window through a platform capture API.
4. Capturing a third-party native window.
5. Capturing a monitor.
6. Capturing an OS-selected region.
7. Cropping a region after capturing a monitor.
8. Capturing or constructing the complete desktop composition.

These sources differ in permission, cursor and alpha behavior, occlusion,
minimization, protected content, frame metadata, copy count, and portability.

## Terms to define before measurement

### Real time

Specify the product workload, target resolution and refresh, latency boundary,
latency distribution, quality, and allowed frame drop. `Works interactively` is
not a feasibility gate.

### Zero-copy

Record copies at every edge. Distinguish:

- CPU mapping or pixel readback.
- GPU blit or format conversion.
- Cross-adapter or cross-process transfer.
- Encoder-internal copy that cannot be directly observed.

A practical fast path may mean zero CPU pixel copies, not literally zero work or
zero GPU copies. Every fast path requires a bounded pooled fallback.

### Full composition

State whether this means an OS-provided desktop image, a selected monitor set, or
a Fenestra-created composition. Do not infer arbitrary desktop access from the
ability to export a Fenestra-owned surface.

## Retained future-goal pipeline proposal

A future external media goal would research each edge in this abstract pipeline:

```text
source
  -> frame lease
  -> synchronize
  -> convert, crop, scale, or composite
  -> encode
  -> transport adapter: packetize, pace, secure, and transmit
  -> receiver decode and present

transport feedback
  -> adaptation and recovery policy
  -> capture, conversion, and encoder controls
```

That future goal must decide which layer owns adaptation and recovery.

### Current media candidate baseline

The [media candidate matrix](media-candidate-matrix.md) compares pipeline,
codec, native encoder, software fallback, and WebRTC adapter lanes.

- [FND-0023](../findings/FND-0023-orchestration-and-codec-tooling-are-separate.md)
  and [FND-0024](../findings/FND-0024-gstreamer-is-a-candidate-not-a-decision.md)
  compare first-class orchestration with lower-level codec tooling without
  selecting either route.
- [FND-0025](../findings/FND-0025-media-sharing-is-conditional.md) keeps every
  GPU sharing and zero-copy claim conditional on a measured per-edge copy
  ledger.
- [FND-0026](../findings/FND-0026-encoding-is-runtime-and-distribution-specific.md)
  and [FND-0029](../findings/FND-0029-software-fallback-is-a-distribution-policy.md)
  keep encoder support and fallback conditional on runtime, driver, codec,
  build, license, patent, and distribution evidence.
- [FND-0027](../findings/FND-0027-webrtc-and-product-authority-stay-separate.md)
  and [FND-0028](../findings/FND-0028-rust-webrtc-candidates-need-comparison.md)
  separate transport mechanics from product authority and require EXP-0004
  before selecting a Rust WebRTC adapter.

These are documentary findings. They do not establish latency, quality,
interoperability, zero-copy, legal authorization, or support guarantees.

### Raw video frame contract

The contract must include:

- Per-plane offset, length, stride, and allocation extent.
- Visible and coded extent, crop, rotation, and pixel or sample aspect ratio.
- Pixel format, modifier, memory domain, adapter or device identity, handle type,
  and access mode.
- Color primaries, transfer function, matrix coefficients, full or limited range,
  chroma siting, ICC or HDR metadata, and opaque, straight, or premultiplied alpha.
- Damage coordinate space and cursor image, hotspot, position, and visibility.
- Clock identity, capture and intended-presentation timestamps, duration, sequence
  number, and discontinuity.
- Ownership, lease return, and distinct acquire and release synchronization.
- Format-generation and renegotiation events separated from cancellation,
  source-ended, permission-revoked, and device-lost events.

### Audio frame contract

The contract must include sample format, rate, channel layout, plane layout,
clock identity, timestamp, duration, sequence, discontinuity, silence, ownership,
renegotiation, default-device change, and end-of-stream behavior.

### Encoded access-unit contract

The contract must include codec configuration and extradata, profile, level,
bitstream framing, PTS, DTS, duration, keyframe status, temporal and spatial
layer, reconfiguration generation, flush, drain, end-of-stream, and ownership.

## Retained future-goal research areas

### Capture and platform behavior

- Picker-mediated and programmatic paths, consent, indicators, restore tokens,
  revocation, session lock, source close, hotplug, and protected content.
- Minimized and occluded windows, cursor as pixels or metadata, self-capture,
  exclusion, redaction, mixed DPI, refresh, orientation, and HDR.
- Windows, Wayland portal and PipeWire, optional compositor protocol, and X11
  and XWayland paths evaluated independently.

### Memory and synchronization

- Shareable render targets versus copying from presentation surfaces.
- Buffer pools, ownership leases, fences, modifiers, adapter identity, lifetime,
  import validation, and resource retirement.
- CPU or shared-memory fallbacks, cross-GPU behavior, and device recovery.
- Correctness tests using known patterns, checksums, lifetime abuse, and stalls.

Every source and platform path produces a copy ledger. For each edge it records
the allocator, producer and consumer adapter, memory and handle type, operation,
bytes, synchronization, fallback, and evidence class: `documented`, `measured`,
`inferred`, or `unobservable`. Reports use `zero CPU pixel copies` plus known GPU
operations; they do not claim absolute zero-copy when internals are unknown.

### Video and color

- RGBA to encoder-compatible format conversion and an explicit decision to
  flatten onto a declared background, send auxiliary alpha, or use an
  alpha-capable format when transparency is required.
- SDR, wide color, HDR, tone mapping, full and limited range, primaries, matrix,
  chroma siting, straight and premultiplied alpha, odd sizes, stride, scaling,
  crop, rotation, and mixed-display color normalization.
- Hardware capability discovery, codec, profile, level, rate control, low-latency
  modes, frame reordering, keyframes, dynamic bitrate and resolution, and
  software fallback.
- Proof that hardware acceleration is active, input and bitstream negotiation,
  encoder queue depth and latency, concurrent-session limits, contention,
  force-keyframe response, reconfiguration without stale frames, flush, drain,
  restart, and decoder interoperability.
- ROI or damage-driven encoding as a measured optimization, not an assumption.
- Codec patents, licenses, redistributable binaries, and driver dependencies.

### Audio and clocks

- Separate availability and permission matrices for microphone, system, and
  per-application audio.
- Capture clocks, timestamps, resampling, drift correction, discontinuities,
  mixing, echo policy, mute and silence, default-device changes, protected
  loopback behavior, clock-master selection, and A/V synchronization.
- Audio-specific bounded queues and xrun recovery. Video frame-drop policy does
  not implicitly apply to audio.

### Backpressure and transport boundary

- Predeclared queue limits in frames, bytes, and time; maximum frame age; whether
  capture callbacks may block; drop-oldest, drop-newest, and coalescing rules;
  idle and no-damage cadence; variable frame rate; keyframe recovery; adaptive
  frame rate, resolution, and bitrate; stalled encoders; and source recovery.
- For a WebRTC adapter, transport mechanics and channel security include RTP and
  RTCP, packetization, pacing, jitter, retransmission, congestion and loss
  recovery, ICE, STUN and TURN mechanics, and DTLS-SRTP. Record applicable
  product signaling and authority requirements separately for every adapter.
- A future external integration, not the Fenestra core, would own raw video,
  audio, encoded access-unit, feedback, and maintained transport adapters. The
  application or service would still own applicable product signaling,
  authentication, authorization, credential issuance, and trust policy.

### Security and privacy

- Preserve platform consent, cancellation, revocation, and indicators.
- Separate capture permission from remote-control or input-injection permission.
- Keep raw frames, audio, tokens, and window titles out of logs and crash data.
- Validate dimensions, formats, planes, strides, modifiers, handles, and lifetime
  before importing shared resources.
- Use least-privilege, non-inheritable handles or file descriptors and validate
  adapter, device, allocation, and resource identity.
- Use overflow-safe arithmetic for dimensions, offsets, lengths, planes, and
  strides.
- Store restore tokens securely with one-time lifecycle and bind capture start,
  stop, and media sessions to local authorization and the authenticated adapter
  session.
- Clear uninitialized padding and textures before cross-process sharing.
- Apply sensitive-node redaction before encoding. Policy changes and revocation
  flush queued and reference state or force a clean recovery frame so stale
  pixels cannot leak.
- Fail closed for protected or secure content and use synthetic non-sensitive
  scenes for raw artifacts and screenshots.
- Threat-model malicious peers, malformed media, resource exhaustion, sensitive
  UI, capture recursion, codec drivers, and session-stop behavior.

## Retained future-goal experiments

- End-to-end source to frame lease, GPU conversion, hardware encoder, and bounded
  fallback for each mandatory source class and platform.
- Owned-render-target tee versus presentation-surface copy.
- Shared-handle and buffer import across formats, modifiers, drivers, adapters,
  and failure cases.
- Encoder discovery, sustained target workload, reconfiguration, keyframe, and
  software fallback across supported vendors, with active-hardware proof,
  session contention, decoder interoperability, flush, and restart.
- Slow encoder and reproducible delay, jitter, loss, reordering, round-trip-time,
  and bandwidth-step profiles to prove bounded backpressure and recovery.
- Idle and no-damage sources to validate variable-frame-rate and keepalive policy.
- Resize, minimize, permission revoke, portal or compositor restart, hotplug,
  sleep, GPU reset, encoder stall, and source close.
- Long-running audio/video drift, memory, latency, and recovery tests.
- Visual correctness for alpha, color, HDR, cursor, crop, rotation, stride, and
  mixed-DPI composition.

## Retained future-goal measurements

Ratify budgets before decision runs. Pre-ratification reference or debug runs do
not resolve gates. Record p50, p95, and p99 where applicable for acquire wait,
frame age, queue residence, GPU wait, conversion, encode submit and output,
packetization, network, decode, and final presentation. Also record:

- Jitter, queue depth, dropped and repeated frames, and recovery time.
- Bitrate, a metric and visual corpus selected before testing, pixel-reference
  tolerances, keyframe behavior, and A/V drift and lip-sync limits.
- CPU, GPU, and video-engine utilization.
- Host and GPU memory, allocations, pool pressure, and long-run growth.
- Copy count and bytes by edge, including format conversion.
- Power where practical and relevant to the support claim.

## Artifact categories

- Scope, terms, requirements, and numeric gates.
- Source capability matrix and architecture alternatives.
- Raw video frame, audio frame, and encoded access-unit contracts.
- Copy ledger, memory, synchronization, audio, and clock findings.
- Codec, encoder, media-adapter, security, and privacy findings.
- Benchmark plans, platform manifests, raw results, and analyses.
- Separate Windows, Wayland, native X11, and XWayland evidence.
- WS-08 risks in the shared [risk register](../risk-register.md).
- Decisions and final capture and media conclusion.

The final result distinguishes documented capability, behavior observed on named
systems, and a supported product guarantee. Conditional support is not reported
as universal feasibility.
