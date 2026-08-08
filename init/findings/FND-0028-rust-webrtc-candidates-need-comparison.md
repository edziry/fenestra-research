# FND-0028: Rust WebRTC candidates need a control-loop comparison

Status: complete
Questions: RQ-0032, RQ-0033, RQ-0034, RQ-0037, RQ-0038, RQ-0050
Platform scope: cross-platform Rust WebRTC adapters
Confidence: medium

## Statement

str0m and webrtc-rs are maintained candidates at different integration levels.
str0m is sans-I/O and documents explicit TWCC and GCC bandwidth estimation,
while webrtc-rs provides an asynchronous PeerConnection layer and TWCC support
but the inspected evidence does not establish a complete end-to-end congestion
controller. EXP-0004 must compare ownership, interoperability, backpressure,
shutdown, and recovery before either is selected.

## Evidence

- SRC-0123 records str0m 0.21.0, sans-I/O ownership, protocol coverage, and its
  documented bandwidth-estimation output.
- SRC-0124 records webrtc-rs 0.20.0, its async and sans-I/O layering, TWCC
  interceptor behavior, and pre-1.0 compatibility limits.
- SRC-0125 records the security and congestion behavior a WebRTC endpoint must
  satisfy independently of implementation choice.

## Analysis

str0m exposes more of the event loop and control loop to the integrator.
webrtc-rs exposes a higher-level PeerConnection route. Feature presence alone
does not reveal timer correctness, queue bounds, pacing ownership, adaptation
signals, task cancellation, or recovery under a stalled encoder or network.

## Counterevidence and limitations

- Additional webrtc-rs modules or revisions may provide a complete congestion
  controller not established by the inspected source set.
- A lower-level API is not automatically faster, safer, or easier to recover.
- No interoperability, impairment, memory, or long-run Fenestra run exists.

## Architecture impact

- Put both candidates behind the same encoded-access-unit and feedback contract.
- Compare delay, jitter, loss, reordering, bandwidth steps, keyframe loss,
  shutdown, restart, and backpressure in EXP-0004.
- Record one congestion and pacing owner for every run.
