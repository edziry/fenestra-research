# FND-0002: Vello requires validation and fallback comparison

Status: complete
Questions: RQ-0018, RQ-0019, RQ-0020
Platform scope: GPU renderer
Confidence: high

## Statement

Vello is relevant to a Rust and wgpu-centered Fenestra renderer, but its own
current project documentation labels it alpha, requires compute-shader support,
and lists unfinished or problematic areas that intersect UI rendering.

## Evidence

- SRC-0003 records the project's alpha label, compute requirement, and listed
  work on filters, artifacts, GPU memory allocation, and glyph caching.

## Analysis

Vello should remain an experiment candidate rather than the assumed production
renderer. The comparison must include visual correctness, filters, dense text,
memory behavior, low-end GPUs, device loss, owned-surface export, and a fallback.

## Counterevidence and limitations

- Project status may improve quickly and must be revalidated at the tested commit.
- An alpha label does not prove that Fenestra's bounded primitive set will fail.
- Mature renderer candidates do not automatically satisfy owned-surface export
  or platform packaging requirements either.

## Architecture impact

- Preserve a renderer protocol that can compare Vello with at least one mature or
  CPU reference path.
- Do not close RQ-0019 before EXP-0002 tests native resource interop.
