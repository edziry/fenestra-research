# EXP-0004: Media pipeline and control loop

Status: deferred
Decision: ADR-0001
Owner: OWN-ECOSYSTEM
Questions: RQ-0029, RQ-0031, RQ-0032, RQ-0046, RQ-0049, RQ-0050
Primary requirements: REQ-FRAMEABI-001, REQ-ENC-001, REQ-AUDIO-001, and
REQ-AV-001 deferred
Feasibility gates: FG-0008 deferred

This experiment is retained as a versioned plan for a future external media
goal. Native capture and audio source paths plus downstream media conversion,
encoding, codecs, adaptation, and transport are outside the initial Fenestra
core and cannot block its verdict.

## Hypothesis

The raw video, audio frame, and encoded access-unit contracts can feed a
maintained media stack with bounded latency and memory, correct A/V timing, and
one explicit adaptation owner, without making Fenestra implement transport or
codec semantics.

## Preconditions

- WS-00 has ratified source, resolution, refresh, quality, latency, queue,
  recovery, drift, and fallback budgets.
- The media-boundary decision names one encoder-control and adaptation owner,
  assigns transport mechanics and channel security to the maintained stack,
  including DTLS-SRTP when WebRTC is used, assigns applicable product signaling
  and authority to the application or service, and bounds the external
  integration adapters and feedback bridge.
- Synthetic visual and audio corpora and quality metrics are selected.

## Runs

- Hardware and software encoder paths on required vendor and adapter classes.
- Microphone, system, and per-application audio sources where available.
- Encoder contention and concurrent-session limits.
- Dynamic bitrate, resolution, frame-rate, format, and audio-device changes.
- Reproducible delay, jitter, loss, reordering, round-trip-time, and bandwidth
  steps through the selected media adapter.
- Idle and no-damage video, stalled encoder, stalled transport, xrun, keyframe
  loss, flush, drain, restart, and clean end-of-stream.
- A long soak sufficient to test ratified memory, latency, and A/V drift gates.

## Measurements

- Acquire, queue, conversion, encode, packet, network, decode, and present timing
  with one correlated frame or access-unit sequence.
- Queue occupancy in frames, bytes, and time; maximum frame age; drops; repeats;
  recovery; and keyframe response.
- Actual hardware activation, encoder latency and queue depth, utilization,
  session limits, and bounded software-fallback cost.
- Audio xrun, resampling, drift, lip sync, mute, silence, and discontinuity.
- Visual quality, color, alpha strategy, decoder interoperability, and stale-frame
  behavior after redaction or revocation.

## Success conditions

- All queues remain within predeclared bounds under each impairment profile.
- Adaptation recovers within ratified time without stale or unauthorized frames.
- A/V and color correctness remain within the preselected numeric tolerances.
- Reconfiguration, flush, restart, and end-of-stream preserve contract order and
  ownership.
- The selected maintained stack owns transport mechanics and channel security,
  including DTLS-SRTP when WebRTC is used; the application or service owns
  applicable product signaling and authority; the external integration adapter
  remains bounded and replaceable.

## Artifacts

- Media contract fixtures and interoperability probes.
- Impairment profiles, environment manifests, raw traces, and checksums.
- Encoder, audio-source, and decoder capability matrices.
- Backpressure and adaptation findings.
- Media-boundary ADR input.
