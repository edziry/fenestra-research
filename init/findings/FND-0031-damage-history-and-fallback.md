# FND-0031: Correct incremental damage needs history and a full fallback

Status: complete
Questions: RQ-0015, RQ-0017, RQ-0018, RQ-0020, RQ-0021
Platform scope: cross-platform scene and renderer
Confidence: high

## Statement

Current dirty bounds alone are insufficient for correct incremental drawing.
Damage may need previous bounds, framebuffer history, effect expansion, and an
explicit full-redraw fallback when bounds or presentation behavior are unknown.

## Evidence

- SRC-0128 records separate current-frame and accumulated-buffer damage, prior
  paint regions for retained layers, old-region damage on removal, and readback
  expansion.
- SRC-0126 records that an unbounded custom render node can force fullscreen
  updates in Qt's software backend.
- SRC-0129 records retained tiles and dirty rectangles between WebRender frames.
- SRC-0130 records that a SkPicture cull rectangle is a hint and not an automatic
  clipping guarantee.

## Analysis

Moving content requires clearing its old location and drawing its new location.
Buffered presentation may require older accumulated damage when the acquired
buffer is not the immediately preceding frame. Filters and other readbacks can
make output depend on pixels outside the directly changed primitive. A bounded
region representation is therefore a performance option layered over a
correctness-preserving full path.

## Counterevidence and limitations

- Native presentation stacks differ in buffer age, damage, partial-present, and
  compositor behavior.
- A valid small damage region can still cost more than full redraw because of
  diffing, fragmentation, clipping, load operations, or lost batching.
- The recorded engines do not provide portable crossover thresholds.

## Architecture impact

- Preserve previous and current paint bounds in the EXP-0001 oracle.
- Treat unbounded drawing, incompatible readback, lost history, and unsupported
  partial presentation as explicit full-damage conditions.
- Compare bounding union, bounded rectangle sets, tiles, and full redraw in
  EXP-0006.
