# SRC-0123: str0m sans-I/O WebRTC stack

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Source tier: maintained source code and project documentation
Publisher: str0m contributors
Version: 0.21.0 at commit 8e7104267b8c8c85706cb4af2db6a7086840db54
MSRV: Rust 1.85
License: MIT OR Apache-2.0
Accessed: 2026-08-07
URLs:

- https://github.com/algesten/str0m/tree/8e7104267b8c8c85706cb4af2db6a7086840db54
- https://github.com/algesten/str0m/blob/8e7104267b8c8c85706cb4af2db6a7086840db54/README.md
- https://github.com/algesten/str0m/blob/8e7104267b8c8c85706cb4af2db6a7086840db54/Cargo.toml
- https://github.com/algesten/str0m/blob/8e7104267b8c8c85706cb4af2db6a7086840db54/docs/BWE.md

## Relevance

str0m is a Rust WebRTC transport candidate when a future external integration
needs explicit control over I/O, timers, pacing, congestion feedback, and media
handoff.

## Documented facts

- str0m is a sans-I/O implementation: the application supplies network input,
  time, and output handling instead of the crate owning sockets or an async
  runtime.
- The stack implements WebRTC transport pieces including ICE, DTLS, SRTP,
  RTP/RTCP, and data channels.
- Its bandwidth estimator uses transport-wide congestion-control feedback and a
  GCC design. The application receives an egress bitrate estimate that can feed
  pacing and encoder adaptation.
- The manifest records Rust 1.85 and MIT or Apache-2.0 licensing.

## Inferences for a future external integration

- Explicit I/O and BWE outputs make str0m a strong lower-level comparison for a
  bounded external media coordinator.
- The coordinator still must connect bitrate estimates, loss and keyframe
  signals, capture cadence, queues, and encoder reconfiguration without creating
  two competing adaptation owners.

## Limitations

- Sans-I/O control also makes the integrator responsible for correct timer,
  socket, DNS, TURN, task, backpressure, cancellation, and shutdown behavior.
- The crate does not encode or decode media and does not define product signaling
  or user authorization.
- Conformance, interoperability, impairment recovery, and long-run behavior have
  not been measured for a Fenestra ecosystem integration.
