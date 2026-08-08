# FND-0026: Encoding is runtime and distribution specific

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Questions: RQ-0029, RQ-0050
Platform scope: Windows and Linux encoding
Confidence: high

## Statement

A supported encoder path is the intersection of runtime device and driver
discovery, codec and profile support, accepted input memory and formats,
synchronization, rate-control and reconfiguration behavior, session limits, and
a reviewable distribution implementation. Media Foundation, VA-API, Vulkan
Video, and NVENC remain separate capability paths; none is a universal Windows
and Linux encoder baseline.

## Evidence

- SRC-0040 to SRC-0044 document Windows Media Foundation discovery, D3D-aware
  paths, low latency, and D3D12 configuration queries.
- SRC-0114 and SRC-0116 document build and plugin-dependent hardware paths.
- SRC-0118 requires VA profile, entrypoint, attribute, surface, and driver
  discovery.
- SRC-0119 requires Vulkan profile and capability queries.
- SRC-0120 requires NVENC codec, format, device, and session capability queries.

## Analysis

An API's existence does not prove that one shipped machine accepts the required
source memory, codec, profile, rate mode, resolution, or session count. A working
development build also does not prove that the same binaries and codec route can
be distributed under the product's proposed terms.

## Counterevidence and limitations

- A constrained product matrix may establish a reliable baseline after testing.
- OS or vendor updates can change capability and behavior after an experiment.
- This finding does not determine whether any codec is legally authorized.

## Architecture impact

- A future external media integration must discover and record encoder
  capabilities at runtime before selecting a lane.
- Its support claims must bind to exact OS, driver, GPU, codec, profile, memory,
  build, binary source, and distribution evidence.
- That integration must retain recreate and bounded software fallback paths even
  where live reconfiguration is documented.
