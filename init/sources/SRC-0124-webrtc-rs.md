# SRC-0124: webrtc-rs WebRTC stack

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Source tier: maintained source code and project documentation
Publisher: webrtc-rs contributors
Version: 0.20.0 at commit 97081d75d65fa24bf916f2857072f8a78d6168d7
Core snapshot: rtc submodule commit efc88871673879e02472701ca92ff16ddf0acf54
License: MIT and Apache-2.0
Accessed: 2026-08-07
URLs:

- https://github.com/webrtc-rs/webrtc/tree/97081d75d65fa24bf916f2857072f8a78d6168d7
- https://github.com/webrtc-rs/webrtc/blob/97081d75d65fa24bf916f2857072f8a78d6168d7/README.md
- https://github.com/webrtc-rs/webrtc/blob/97081d75d65fa24bf916f2857072f8a78d6168d7/Cargo.toml
- https://github.com/webrtc-rs/rtc/tree/efc88871673879e02472701ca92ff16ddf0acf54

## Relevance

webrtc-rs is a Rust WebRTC candidate for a future external integration, with a
higher-level asynchronous PeerConnection API and a separate sans-I/O core.

## Documented facts

- The project exposes WebRTC components and a PeerConnection-oriented API for
  ICE, DTLS, SRTP, RTP, RTCP, SCTP, media negotiation, and interceptors.
- The 0.20 line wraps a separately versioned `rtc` sans-I/O core and is described
  as async-friendly and runtime-agnostic.
- The inspected transport-wide congestion-control interceptor adds transport
  sequence information, tracks arrival data, and emits RTCP feedback.
- The project is pre-1.0 and warns that minor releases may contain breaking
  changes.
- The repository carries MIT and Apache-2.0 licenses.

## Inferences for a future external integration

- The higher-level API can reduce PeerConnection integration work compared with
  direct sans-I/O control.
- Transport-wide feedback handling does not by itself prove an end-to-end
  bandwidth estimator, congestion controller, pacer, or encoder adaptation loop
  equivalent to str0m's documented BWE path.

## Limitations

- A source-level spike must identify the exact owner of BWE, pacing, loss
  recovery, bitrate targets, keyframe requests, timers, and queue bounds.
- The stack does not establish a hardware or software media encoder path.
- Interoperability, runtime integration, API stability, and long-run recovery
  remain unmeasured for a Fenestra ecosystem integration.
