# SRC-0003: Vello repository and README

Status: complete
Source tier: maintained source code and project documentation
Publisher: Linebender
Version: commit 7073a85d61ee099d1d3595651ddf92302b074348
Commit date: 2026-08-07
Accessed: 2026-08-07
URL: https://github.com/linebender/vello/blob/7073a85d61ee099d1d3595651ddf92302b074348/README.md
License: MIT OR Apache-2.0
License evidence:

- https://github.com/linebender/vello/blob/7073a85d61ee099d1d3595651ddf92302b074348/LICENSE-MIT
- https://github.com/linebender/vello/blob/7073a85d61ee099d1d3595651ddf92302b074348/LICENSE-APACHE

## Relevance

Vello is a candidate 2D scene rasterizer for shapes, images, gradients, text
glyphs, clips, transforms, and layers over wgpu textures.

## Documented claims

- The project describes Vello as a GPU compute-centric 2D renderer written in
  Rust and using wgpu for GPU access.
- Its scene API covers vector-style drawing primitives and renders into a wgpu
  texture.
- The project states that Vello requires a GPU with compute-shader support.
- The inspected README explicitly labels Vello alpha quality.
- The same status section identifies blur and filter work, conflation artifacts,
  GPU memory allocation strategy, and glyph caching as unfinished areas.
- The repository is dual-licensed under Apache-2.0 and MIT terms, with additional
  licensing notes for selected shader and example assets.

## What this source does not establish

- Production readiness for Fenestra's required primitive and recovery matrix.
- A software fallback for devices or drivers without the required compute path.
- Text shaping, line breaking, editing, layout, accessibility, input, windowing,
  or component semantics.
- Stable GPU memory, glyph-cache, filter, color, HDR, and owned-surface export
  interoperability behavior.

## Follow-up

- Treat Vello as an experimental renderer candidate until the missing areas are
  tested against Fenestra gates.
- Compare visual correctness, memory behavior, device recovery, owned-surface
  export interop, and fallback cost with mature alternatives.
- Separate Vello scene retention from Fenestra's authoritative semantic and
  layout representations.
