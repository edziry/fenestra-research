# EXP-0008: Advanced 2D graphics corpus

Status: proposed
Owner: unassigned
Questions: RQ-0018 to RQ-0021, RQ-0053
Primary requirements: REQ-AUTH-006, REQ-GFX-001 to REQ-GFX-002,
REQ-HIT-001, REQ-RENDER-001 to REQ-RENDER-002, REQ-RESOURCE-001,
REQ-RECOVERY-001
Feasibility gates: FG-0004, FG-0005 partial, FG-0006 partial, FG-0009 partial,
FG-0010 partial
Decision: ADR-0001

## Hypothesis

A bounded backend-neutral 2D scene and custom-drawing contract can render the
GFX-001 corpus correctly, interactively, accessibly, and with bounded resources
across Tier A backend families without requiring browser canvas or SVG runtime
semantics.

## Corpus

- Filled and stroked paths, curves, joins, caps, dashes, and fill rules.
- Text, raster images, SVG assets, gradients, patterns, and textures.
- Nested transforms, clips, masks, opacity, layers, blend behavior, shadows,
  blur, and a bounded filter subset.
- Render-to-texture and one custom material or shader route.
- Fractional scale, zoom, rotation, wide extents, color and alpha references,
  and high primitive counts.
- Static retained content mixed with rapidly changing layers.
- Known custom bounds, deliberately conservative bounds, and unknown bounds that
  must select a full-damage fallback.
- Pointer and touch hit testing, keyboard focus, semantic labels, actions, and a
  non-visual accessible representation for meaningful canvas objects.

Three-dimensional scene authoring is excluded.

SVG lanes must distinguish AOT asset compilation from a bounded parser for
application-provided runtime assets. Runtime SVG, if retained, rejects scripts,
external fetching, navigation, unbounded recursion, and undeclared resource
cost; it is an image-resource contract, not browser document execution.

## Strategy lanes

Compare viable renderer candidates with the same scene description and assets:

1. Full scene rebuild and redraw oracle.
2. Mutable retained primitives only if ownership and snapshot semantics remain
   equivalent.
3. Retained immutable paint segments with bounded damage.
4. Reduced-feature or software fallback for each claimed environment.

## Required observations

- Pixel and color deltas against reference assets and tolerances.
- Geometry, path bounds, effect expansion, hit targets, semantic object mapping,
  and old plus new damage.
- Scene build, command encoding, raster, GPU, present, and readback timing.
- Primitive and segment counts, recorded bytes, upload bytes, cache hits,
  allocations, CPU memory, GPU memory, and resource retirement.
- Texture churn, render-target reuse, resize, scale, device loss, adapter change,
  and fallback behavior.
- Shader or material validation, pipeline creation, compilation failure, and
  resource binding limits.

## Success conditions

- Every supported primitive has deterministic semantics and a reference test.
- Incremental output matches full scene rebuild and redraw within ratified
  tolerances.
- Custom drawing cannot bypass bounds, damage, hit testing, accessibility,
  resource lifetime, color, device-loss, or fallback rules.
- Unknown bounds remain correct through full damage.
- Caches, targets, pipelines, frames, and retired resources remain bounded under
  corpus stress and soak.
- Every Tier A result is platform-specific where backend behavior differs and
  an unavailable feature produces a typed reduced or unsupported result.

## Artifacts

- Versioned scene schema, asset corpus, expected geometry, and visual references.
- Renderer adapters and exact build instructions.
- Raw timing, memory, cache, damage, and resource-lifetime traces.
- Pixel diffs, damage visualizations, device-loss results, and minimized errors.
- Findings and ADR input for the rich 2D contract and renderer shortlist.
