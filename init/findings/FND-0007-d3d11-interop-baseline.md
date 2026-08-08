# FND-0007: D3D11 is a Windows interop experiment baseline

Status: complete
Questions: RQ-0019, RQ-0027, RQ-0028, RQ-0029
Platform scope: Windows GPU interop
Confidence: medium

## Statement

D3D11 is a documented candidate baseline for the first Windows capture and
encoding interop experiment because the recorded WGC path supplies D3D11 frames,
Media Foundation accepts a DXGI device manager for GPU-aware transforms, and
D3D11 exposes shared resource and synchronization primitives. Documentation
alone does not show that it is the strongest measured route, and this does not
select D3D11 as the final Fenestra renderer API.

## Evidence

- SRC-0029 documents D3D11 capture frames.
- SRC-0036 to SRC-0039 document D3D11 sharing and synchronization primitives.
- SRC-0041 documents the Media Foundation Sink Writer DXGI device-manager path.
- SRC-0043 and SRC-0044 show that D3D12 Video Encode is a distinct later
  capability path with complete-configuration discovery.

## Analysis

A D3D11 probe can validate frame contracts, conversion, ownership, fences,
encoder acceptance, and copy accounting with fewer unproven bridges. Renderer
candidates over wgpu, D3D12, or Skia must still be compared for interop cost.

## Counterevidence and limitations

- The sources do not establish a zero-CPU-copy path on a particular adapter or
  encoder.
- A wgpu or D3D12 renderer may incur conversion or sharing costs not visible in a
  D3D11-only probe.
- Long-term Windows support and performance may favor a different API.

## Architecture impact

- Use D3D11 as one EXP-0002 and EXP-0004 baseline.
- Do not close RQ-0019 until renderer candidates produce comparable copy ledgers.
