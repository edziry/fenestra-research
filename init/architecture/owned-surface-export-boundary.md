# Owned-surface export boundary

Status: active
Decision: ADR-0001
Workstreams: WS-05, WS-08, WS-09
Questions: RQ-0019, RQ-0027, RQ-0028, RQ-0030, RQ-0034, RQ-0035,
RQ-0051
Experiment: EXP-0002
Feasibility gates: FG-0004 partial, FG-0007, FG-0009 partial
Last updated: 2026-08-07

This document defines the boundary that Fenestra must investigate without
becoming a capture or media framework. It is a candidate contract, not a public
API or a claim that every backend can export every presented resource.

## Responsibility boundary

```text
Fenestra UI generation
  -> scene and renderer
  -> owned offscreen or presentable resource
  -> Fenestra SurfaceLease
     | boundary ends here
     -> external local consumer
        -> optional downstream conversion, encoding, or transport outside core
```

Fenestra owns resource creation, initialized content, descriptor validation,
synchronization, lease lifetime, bounded pools, cancellation, and renderer
recovery. The external consumer owns every operation after accepting the lease.
Native platform capture is a separate external source path that obtains frames
through operating-system APIs; it is not a downstream operation on this lease.

## Candidate lease schema

A backend-neutral lease needs stable semantic fields for:

- lease, surface, frame, resource, and generation identity;
- logical and device extent, plane layout, strides, offsets, and byte bounds;
- pixel format, color space, transfer, range, alpha mode, and orientation;
- full or partial damage and whether history is valid;
- producer and consumer device or adapter identity;
- opaque platform resource descriptor behind capability negotiation;
- acquire synchronization and readiness;
- release synchronization, return, timeout, cancellation, and consumer loss;
- copy-fallback classification and copy-ledger correlation;
- device loss, surface replacement, format renegotiation, and terminal errors.

Backend-neutral code must not branch on an untyped D3D handle, DMA-BUF file
descriptor, modifier, or renderer-internal object. Typed platform escape hatches
may expose those details only after capability discovery and validation.

## Candidate lifecycle

```text
available
  -> authorizing
     -> ready
        -> handed_off
           -> acquired
              -> releasing
                 -> returned
                    -> retired_or_reused

authorizing -> denied -> retired
ready | handed_off | acquired -> canceled | consumer_lost | device_lost
                              -> invalidating -> retired
```

Resource reuse waits for both renderer or presentation completion and every
valid lease owner. Timeout can stop new delivery and isolate a consumer, but it
cannot make a still-authorized native GPU use disappear. Exact recovery depends
on the backend and must be represented honestly.

## Export path alternatives

1. Render once into a shareable intermediate used by presentation and export.
2. Render for presentation and copy or export into a separate GPU resource.
3. Render directly into an owned offscreen export resource.
4. Use a bounded CPU or shared-memory copy fallback.
5. Return typed unsupported when no safe bounded path exists.

The renderer choice remains open until EXP-0002 and the rich graphics corpus
measure how these paths affect formats, effects, memory, synchronization,
presentation, device loss, and backend replacement.

## Boundedness and backpressure

Every backend declares limits for:

- leases and resources in flight;
- total host and GPU bytes;
- ready, handed-off, acquired, and releasing residence time;
- cross-adapter and copy-fallback staging resources;
- pending callbacks, waits, cancellation, and cleanup work.

A consumer cannot make the UI thread wait indefinitely. When a pool is full,
the contract returns busy, drops an optional export opportunity, isolates the
consumer, or uses another explicitly ratified policy. Presentation and logical
state transitions do not depend on every export opportunity succeeding.

## Copy and wait ledger

For each measured edge record:

- producer and consumer allocator, memory domain, and device;
- operation, format, extent, and bytes;
- CPU map or readback, GPU blit, export-edge format or color conversion, or
  cross-adapter transfer;
- acquire and release primitive, wait location, and wait duration;
- whether the operation is documented, observed, inferred, or unobservable;
- fallback reason and effect on memory, latency, and power.

`Zero CPU pixel copies` is the strongest permitted shorthand and applies only
through the named synthetic consumer edge. It says nothing about downstream
capture, codecs, or transport.

## Security boundary

- Validate type, dimensions, planes, offsets, strides, format, modifier,
  allocation extent, rights, device, and synchronization before import or
  handoff.
- Use checked arithmetic before allocation or native calls.
- Initialize new and recycled resources, including padding, before export.
- Apply declared sensitive-region replacement before handoff.
- Use least-privilege and non-inheritable descriptors where supported.
- Exclude descriptor values and consumer tokens from normal telemetry.
- Treat cancellation as prevention of future framework delivery, not a promise
  to erase a copy already owned by an external consumer.

## Required outcomes

EXP-0002 must classify every required backend row as:

- `direct-export` with a complete ledger;
- `bounded-copy-fallback` with measured cost; or
- `unsupported` with a typed capability result.

FG-0007 cannot pass from documentation or a same-process handle demonstration.
It requires lifetime, rights, malformed descriptor, slow consumer, crashed
consumer, cancellation, resize, adapter change, device loss, and soak evidence.
