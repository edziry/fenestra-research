# Media pipeline, encoder, and transport candidate matrix

Status: deferred
Decision: ADR-0001
Owner: OWN-ECOSYSTEM
Accessed: 2026-08-07
Future-goal questions retained: RQ-0029, RQ-0031, RQ-0032, RQ-0050
Boundary decision history: RQ-0033

This matrix remains valid background for a future external media goal. No
candidate in it is part of the initial Fenestra core dependency decision, and
EXP-0004 is not executable under the current scope. Version and license evidence
is retained in SRC-0114 to SRC-0125; Windows Media Foundation evidence remains
in SRC-0040 to SRC-0044.

## Candidate comparison

| Layer | Candidate | Platforms | Documented memory path | Documented flow and reconfiguration | License or distribution concern | Current research status |
| --- | --- | --- | --- | --- | --- | --- |
| Pipeline orchestrator | GStreamer with gstreamer-rs | Windows and Linux | DMA-BUF and hardware-plugin memory features are negotiated per element; other platform paths depend on plugins | Pipeline clocks, caps, latency, bounded application queues, and renegotiation; encoder behavior remains element-specific | LGPL native runtime plus plugin, external codec, patent, and packaging closure | Strongest recorded full-pipeline candidate; compare in EXP-0004, not selected |
| Codec and format toolbox | FFmpeg with ffmpeg-next | Windows and Linux | Hardware device and frame contexts; mapping or transfer may be required between backends | Send and receive `EAGAIN` gives local flow control; clocks, queue policy, and live reconfiguration remain integrator and encoder concerns | LGPL, GPL, and nonfree outcome depends on exact build; Rust binding is maintenance-only | Compare as a bounded codec, conversion, and muxing adapter, not assumed orchestrator |
| Native Windows encoder | Media Foundation | Windows | D3D11 and D3D12 paths exist for compatible transforms and devices | Runtime MFT discovery and low-latency controls; behavior depends on the selected transform | Windows component and codec availability still varies by edition, build, package, and device | Existing Windows baseline for EXP-0004, not a cross-platform abstraction |
| Native Linux encoder | VA-API | Linux | Driver-managed VA surfaces and conditional DRM PRIME export | Runtime profile, entrypoint, configuration, and surface queries; synchronization is caller-owned | MIT-style loader API; vendor drivers and codec rights are separate | Linux hardware adapter baseline requiring driver and format matrix |
| Low-level GPU video | Vulkan Video | Driver-dependent Windows and Linux | Vulkan images, buffers, queues, and synchronization when the device exposes compatible video support | Capability and profile queries plus session rate-control updates; guarantees are implementation-specific | Specification licenses do not grant a codec implementation or patent rights | Experimental route until drivers, Rust APIs, wgpu interop, and recovery are measured |
| Vendor hardware encoder | NVENC | NVIDIA Windows and Linux | Registered and mapped DirectX or CUDA resources subject to API constraints | Runtime caps, rate control, and bounded reconfiguration; Linux output is synchronous | Proprietary SDK and driver; license grants no necessary codec patent rights | Optional fast path behind a replaceable encoder adapter |
| Software codec fallback | libvpx | Windows and Linux CPU | Host-memory codec input and output | Encoder config, deadlines, timestamps, rate control, and keyframe controls | BSD-style terms plus separate patent grant and termination language | Candidate VP8 or VP9 fallback only after workload and distribution review |
| Software codec fallback | OpenH264 | Windows and Linux CPU | Host-memory codec input and output | Real-time controls for bitrate, frame rate, resolution, and screen content | Cisco binary arrangement differs from self-built or independently distributed binaries | Candidate H.264 fallback only for an exact binary and distribution model |
| WebRTC transport | str0m | Rust-supported platforms | Accepts encoded media; it is not a raw GPU-memory or codec layer | Sans-I/O timers and network I/O, RTP and RTCP, pacing, and documented TWCC/GCC BWE | MIT OR Apache-2.0; application supplies transport infrastructure and signaling | Lower-level control-loop candidate for EXP-0004 |
| WebRTC transport | webrtc-rs | Rust-supported platforms | Accepts encoded media; it is not a hardware encoder | Async PeerConnection API and TWCC feedback; complete BWE ownership is not established by inspected evidence | MIT and Apache-2.0; pre-1.0 API compatibility risk | Higher-level candidate requiring the same control-loop comparison |

## Required ownership boundary

| Owner | Responsibilities to test |
| --- | --- |
| Capture adapter | Permission-correct source lifetime, raw frame metadata, acquire and release synchronization, and source discontinuities |
| External media coordinator | Bounded raw, audio, and encoded queues; frame-age and drop policy; clock correlation; capability fallback; telemetry; and the bridge from transport feedback to capture and encoder controls |
| Encoder adapter | Input-memory acceptance, conversion boundary, rate target, frame rate, resolution, keyframe or IDR, reconfigure or recreate, codec configuration, flush, drain, and encoded access-unit ordering |
| WebRTC engine | ICE, STUN and TURN mechanics, DTLS-SRTP, RTP and RTCP, packetization, retransmission and FEC accounting, pacing, congestion estimation and control, and transport loss recovery |
| Application or service | Signaling, user authentication, peer and session authorization, capture-source authorization, TURN credential issuance, and trust policy |

Channel encryption and WebRTC certificate verification do not by themselves
authorize a user or a capture source. The product authority boundary stays
outside the interchangeable transport adapter.

## Copy and synchronization rule

The following are candidate sharing mechanisms, not zero-copy conclusions:

- GStreamer caps with GPU memory features.
- FFmpeg hardware frame contexts.
- VA surface export to DRM PRIME descriptors.
- Vulkan video images and external memory where supported.
- NVENC registered and mapped resources.
- Media Foundation D3D-aware transforms.

Each experiment records allocator, producer and consumer adapter, memory type,
format, modifier, operation, synchronization, ownership, bytes copied, and
fallback at every edge. A report may claim `zero CPU pixel copies` only for the
measured path. It does not claim that an encoder, driver, or other opaque
component performs no internal copy.

## Deferred EXP-0004 comparison requirements

Every candidate lane must record:

- Exact versions, commits, native libraries, plugins, build flags, drivers, GPU,
  OS, and distribution artifacts.
- Runtime capability discovery and proof that hardware encoding is active.
- Queue bounds in frames, bytes, and time, plus maximum frame age and drop
  behavior under slow encoder and slow transport conditions.
- Clock mapping, A/V drift, timestamp continuity, flush, drain, restart, source
  loss, and clean shutdown.
- Bitrate, frame-rate, resolution, keyframe, and codec-configuration changes,
  including whether the lane reconfigures or recreates its encoder.
- Copy ledger, latency percentiles, CPU, GPU, video-engine and memory use,
  quality corpus, decoder interoperability, and recovery time.
- Signaling and authorization boundary, encryption verification, congestion
  owner, TURN behavior, and impairment recovery for transport lanes.
- Exact license files, codec and patent review, binary source, source-offer or
  notice obligations, and permitted distribution route.

## Non-decisions

- GStreamer is not selected for any future external media integration.
- FFmpeg is not selected as the only codec or pipeline route.
- Vulkan Video is not assumed available wherever Vulkan rendering works.
- NVENC, VA-API, and Media Foundation are not universal platform guarantees.
- libvpx and OpenH264 are not declared legally cleared or performance-suitable.
- str0m and webrtc-rs are not selected until the same impairment, ownership,
  interoperability, and recovery experiment is complete.
