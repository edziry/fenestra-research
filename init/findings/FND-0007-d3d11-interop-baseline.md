# FND-0007: D3D11 is a Windows export-interoperability candidate

Status: complete
Scope disposition: sharing evidence informs core export; capture and encoding
recommendations are deferred by ADR-0001
Questions: RQ-0019, RQ-0027, RQ-0028, RQ-0029
Platform scope: Windows GPU interop
Confidence: medium

## Statement

D3D11 is a documented candidate for the first Windows owned-resource export
experiment because it exposes shared resources and synchronization primitives.
The recorded WGC and Media Foundation paths also use D3D11 in downstream
capture and media contexts, but those uses are deferred external evidence.
Documentation alone does not show that D3D11 is the strongest measured export
route, and this does not select it as the final Fenestra renderer API.

## Evidence

- SRC-0029 documents D3D11 capture frames.
- SRC-0036 to SRC-0039 document D3D11 sharing and synchronization primitives.
- SRC-0041 documents the Media Foundation Sink Writer DXGI device-manager path.
- SRC-0043 and SRC-0044 show that D3D12 Video Encode is a distinct later
  capability path with complete-configuration discovery.

## Analysis

A D3D11 probe can validate owned-resource descriptors, ownership, fences,
synthetic-consumer import, and copy accounting with fewer unproven bridges.
Renderer candidates over wgpu, D3D12, or Skia must still be compared for
interop cost. Encoder acceptance belongs to a future external media probe.

## Counterevidence and limitations

- The sources do not establish a zero-CPU-copy path on a particular adapter or
  encoder.
- A wgpu or D3D12 renderer may incur conversion or sharing costs not visible in a
  D3D11-only probe.
- Long-term Windows support and performance may favor a different API.

## Architecture impact

- Use D3D11 as one EXP-0002 owned-resource export baseline.
- A future external goal may reuse the WGC and Media Foundation evidence in
  EXP-0003 or EXP-0004 without assigning those responsibilities to Fenestra.
- Do not close RQ-0019 until renderer candidates produce comparable copy ledgers.
