# SRC-0002: wgpu repository and README

Status: complete
Source tier: maintained source code and project documentation
Publisher: gfx-rs
Version: 30.0.0, commit 41bac0dffbeb322a77a8f96c272c5f557e82eb7e
Snapshot date: 2026-08-07
Accessed: 2026-08-07
URLs:

- https://github.com/gfx-rs/wgpu/blob/41bac0dffbeb322a77a8f96c272c5f557e82eb7e/README.md
- https://github.com/gfx-rs/wgpu/blob/41bac0dffbeb322a77a8f96c272c5f557e82eb7e/wgpu-core/src/device/life.rs
- https://docs.rs/wgpu/30.0.0/wgpu/struct.Queue.html
- https://docs.rs/wgpu/30.0.0/wgpu/struct.Device.html
- https://github.com/gfx-rs/wgpu/blob/41bac0dffbeb322a77a8f96c272c5f557e82eb7e/Cargo.toml
License: MIT OR Apache-2.0

## Relevance

wgpu is a candidate cross-platform GPU abstraction for rendering and shared
renderer infrastructure.

## Documented claims

- The project describes wgpu as a cross-platform, safe, pure-Rust graphics API.
- The inspected README lists native Vulkan on Windows and Linux and D3D12 on
  Windows; OpenGL is classified by the project as downlevel or best effort.
- The API is based on WebGPU but is implemented as a native Rust library.
- The inspected README links version 30 documentation.
- The inspected source states an MSRV of Rust 1.87 for `wgpu`, `wgpu-core`,
  `wgpu-hal`, `naga`, and related public components.
- The repository is dual-licensed under Apache-2.0 and MIT terms.
- The lifetime tracker records active queue submissions in submission order. A
  submission is complete when the device fence reaches its submission index.
- An active submission keeps its command buffers, command encoders, resource
  trackers, requested mappings, and work-done callbacks alive until completion.
- Completed submissions move requested buffer mappings to a ready queue and
  release or recycle command-encoding state during lifetime-tracker triage.
- Queue work-done callbacks run only after earlier submitted GPU work and the
  associated mapping callbacks complete.
- On native targets, queue submission or explicit instance or device polling
  must drive callback processing. A polling call does not return until callbacks
  invoked by it finish, so the API recommends short callbacks.
- Device polling checks resource cleanup and mapping callbacks and can wait for
  a selected submission.

## Inferences for Fenestra

- A candidate renderer can associate each deferred destruction entry with the
  latest submission that used it and release it only after observed completion.
- CPU reference counts, cache eligibility, and GPU-safe retirement are distinct
  states and should have separate telemetry and limits.
- Completion callbacks should signal bounded renderer-owned cleanup rather than
  perform unbounded work on a UI or polling thread.

## What this source does not establish

- A UI scene graph, vector rasterizer, text renderer, windowing system, layout
  engine, or component runtime.
- Whether its safe public API exposes every native resource-sharing operation
  required for Fenestra-owned surface export.
- Performance, power, device-loss, or cross-adapter behavior for Fenestra scenes.
- Suitability of WebGPU limits for every required platform fast path.
- The number of submissions Fenestra may keep in flight or the memory budget for
  resources awaiting completion.

## Follow-up

- Inspect surface lifetime, device-loss cleanup, and unsafe native interop in
  `wgpu-hal`.
- Test D3D12 and Vulkan texture export or import, fences, adapter identity, and
  a synthetic lease consumer before choosing the renderer boundary.
- Exercise delayed completion and resource churn in EXP-0001 and EXP-0006.
- Compare a wgpu-centered renderer with direct D3D/Vulkan or a mature native
  renderer that exposes different interop paths.
