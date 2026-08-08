# FND-0011: Linux zero-copy is negotiated and observed, not assumed

Status: complete
Questions: RQ-0019, RQ-0027, RQ-0028, RQ-0030, RQ-0035
Platform scope: Wayland, PipeWire, and native X11 GPU interop
Confidence: high

## Statement

DMA-BUF, DRI3 file descriptors, modifiers, or explicit synchronization can make
GPU sharing possible, but none proves direct scanout, encoder import, or the
absence of compositor, conversion, cross-adapter, or readback copies. A
zero-copy claim requires a per-edge observed copy ledger.

## Evidence

- SRC-0053 documents DMA-BUF format, modifier, feedback, import, and scanout
  preference semantics.
- SRC-0054 and SRC-0055 document explicit synchronization contracts and their
  protocol maturity relationship.
- SRC-0052 exposes presentation feedback flags, including observed zero-copy
  feedback where available.
- SRC-0069 to SRC-0072 document PipeWire memory and metadata negotiation,
  DMA-BUF constraints, and synchronization metadata.
- SRC-0087 and SRC-0088 document X11 DRI3 and Present buffer and timing paths.

## Analysis

The architecture must track buffer ownership, format, modifier, adapter,
acquire, release, conversion, and retirement at each edge. A correct SHM or
MemFd path is the proposed bounded fallback while GPU paths are tested.

## Counterevidence and limitations

- Presentation feedback can describe compositor presentation, not every
  downstream capture or encoder copy.
- Driver, compositor, GPU topology, and encoder behavior may be undocumented or
  unobservable.
- No Fenestra workload has yet produced an observed copy ledger.

## Architecture impact

- Make memory type and synchronization explicit in the owned-surface export
  lease contract.
- Measure, rather than promise, zero CPU pixel copies and direct scanout.
- Keep fallback correctness independent of GPU fast-path availability.
