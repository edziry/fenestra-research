# SRC-0119: Vulkan Video encoding interfaces

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Source tier: official specification and maintained specification source
Publisher: Khronos Group
Version: Vulkan 1.4.359 at commit 7227da108bb407f1404edc5026ab4c0a9409c6a5
License: specification text CC-BY-4.0; registry and code use Apache-2.0 OR MIT
Accessed: 2026-08-07
URLs:

- https://github.com/KhronosGroup/Vulkan-Docs/tree/7227da108bb407f1404edc5026ab4c0a9409c6a5
- https://docs.vulkan.org/spec/latest/chapters/videocoding.html
- https://docs.vulkan.org/features/latest/features/proposals/VK_KHR_video_encode_queue.html

## Relevance

Vulkan Video is a low-level GPU video candidate for a future external adapter on
systems whose drivers expose compatible Vulkan queues beside Fenestra rendering
resources.

## Documented facts

- Vulkan Video defines video profiles, capability queries, sessions, session
  parameters, input pictures, decoded-picture buffers, and bitstream buffers.
- Encode support is split between the common encode queue extension and
  codec-specific extensions for formats such as H.264, H.265, and AV1.
- Rate-control state can be supplied and updated during a session within the
  implementation's reported capabilities.
- The proposal does not require an implementation to meet requested average or
  maximum bitrate exactly.
- Queue ownership and synchronization are explicit Vulkan responsibilities.

## Inferences for a future external integration

- Vulkan images can avoid some API crossings only when the renderer, driver,
  video profile, image usage, format, memory, queue, and synchronization path are
  mutually compatible.
- This path should remain an experiment until driver coverage, Rust bindings,
  wgpu interoperability, fallback, and recovery are measured on the support
  matrix.

## Limitations

- The specification is an API contract, not an encoder implementation or a
  cross-vendor availability guarantee.
- Codec, profile, rate-control, external-memory, and queue support must be
  queried per physical device.
- Vulkan Video does not define capture authority, pipeline clocks, network
  congestion, authentication, or product distribution rights.
