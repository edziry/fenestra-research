# FND-0025: Media sharing is conditional at every edge

Status: complete
Questions: RQ-0019, RQ-0027, RQ-0028, RQ-0029, RQ-0035, RQ-0037
Platform scope: Windows and Linux GPU media interop
Confidence: high

## Statement

GStreamer memory caps, FFmpeg hardware-frame contexts, VA surface export,
Vulkan images, and NVENC registered resources establish possible sharing or
import paths, not a stack-wide zero-copy guarantee. Synchronization, format and
modifier compatibility, adapter identity, driver behavior, and every
intermediary determine the actual copies, so each claimed path still requires a
per-edge copy ledger.

## Evidence

- SRC-0114 documents negotiated GStreamer DMA-BUF memory and mapping limits.
- SRC-0116 documents FFmpeg hardware frames, mapping, transfer, and DRM frame
  descriptors.
- SRC-0118 documents VA export ownership and the absence of implicit
  synchronization.
- SRC-0119 and SRC-0120 document explicit Vulkan resources and conditional
  NVENC resource registration.
- FND-0007 and FND-0011 already bound Windows D3D and Linux DMA-BUF claims.

## Analysis

Handle export or import is one edge in a path. Conversion, scaling,
cross-adapter movement, encoder-internal behavior, incompatible modifiers, or a
CPU-only element can add work that is not visible from the source API alone.

## Counterevidence and limitations

- Some measured hardware, driver, and format combinations may achieve zero CPU
  pixel copies.
- Opaque encoder and driver internals can keep some GPU copies unobservable.
- No complete Fenestra media path has produced a measured copy ledger.

## Architecture impact

- Keep memory domain, adapter identity, format, modifier, ownership, and acquire
  and release synchronization explicit in frame contracts.
- Require bounded pooled CPU or shared-memory fallbacks.
- Report measured copies and known GPU operations rather than absolute
  `zero-copy`.
