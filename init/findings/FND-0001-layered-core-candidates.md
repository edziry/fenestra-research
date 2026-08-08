# FND-0001: Initial core candidates are layered building blocks

Status: complete
Questions: RQ-0014, RQ-0018, RQ-0019, RQ-0037
Platform scope: cross-platform architecture
Confidence: high

## Statement

The first recorded candidates occupy separate layers: winit covers native window
and event-loop responsibilities, wgpu covers GPU access, Vello covers GPU 2D
scene rasterization, and Taffy covers layout. None of their inspected project
descriptions claims a complete component, style, layout, semantic, event,
rendering, and native-integration framework.

## Evidence

- SRC-0001 documents winit as a low-level window and event building block that
  requires another library to render.
- SRC-0002 documents wgpu as a graphics API rather than a UI engine.
- SRC-0003 documents Vello as a 2D renderer over wgpu.
- SRC-0004 documents Taffy as a reusable layout library.

## Analysis

Fenestra must either own and test the contracts among these layers or adopt a
deeper integration whose scope and public semantics are acceptable. Combining
popular crates is not itself an architecture.

## Counterevidence and limitations

- SRC-0110 to SRC-0113 and FND-0019 to FND-0021 now record Dioxus Core, Blitz,
  Xilem, and Masonry as higher-level candidates with different boundaries. They
  narrow the original integration gap but do not make the first four candidates
  a complete UI stack or select a route.
- Slint and other UI frameworks remain outside the recorded candidate set.
- This finding does not select the number of internal trees or a renderer.
- README scope statements do not prove runtime interoperability.

## Architecture impact

- Keep component, style, layout, semantic, scene, render, and platform contracts
  explicit and replaceable during feasibility work.
- Compare a bounded owned integration with deeper reuse before committing to
  public APIs.
