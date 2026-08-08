# SRC-0128: Flutter engine damage and raster-cache model

Status: complete
Source tier: maintained source code
Publisher: Flutter Authors
Version: commit ae5c3603d013477d37ae301993fc0967d4ad7ed2
Snapshot date: 2026-08-07
Accessed: 2026-08-07
License: BSD-3-Clause
URLs:

- https://github.com/flutter/engine/blob/ae5c3603d013477d37ae301993fc0967d4ad7ed2/flow/diff_context.h
- https://github.com/flutter/engine/blob/ae5c3603d013477d37ae301993fc0967d4ad7ed2/flow/layers/layer_tree.cc
- https://github.com/flutter/engine/blob/ae5c3603d013477d37ae301993fc0967d4ad7ed2/flow/raster_cache.h
- https://github.com/flutter/engine/blob/ae5c3603d013477d37ae301993fc0967d4ad7ed2/flow/raster_cache_util.h
- https://github.com/flutter/engine/blob/ae5c3603d013477d37ae301993fc0967d4ad7ed2/LICENSE

## Relevance

The engine records concrete rules for previous-frame damage, retained-layer
regions, readback expansion, scene passes, and bounded raster-cache creation.

## Documented facts

- Damage separates frame_damage, the difference between current and previous
  frames, from buffer_damage, which also includes damage accumulated for the
  target framebuffer.
- Drawing can be clipped to buffer_damage, and the source maps these concepts to
  surface and buffer damage from EGL_KHR_partial_update.
- Marking a subtree dirty adds its previous paint region so removed or changed
  content is cleared from its old location.
- Paint regions are associated with a layer and a particular layer tree rather
  than stored only on the layer because one retained layer can render at
  different locations under different ancestors.
- If any damage intersects an effect's readback region, the full related
  readback and paint region may need repainting.
- Diff statistics distinguish identical instances, deep comparisons, different
  but equal pictures, new pictures, and pictures treated as new because they are
  too complex to compare.
- LayerTree performs preroll before paint, collects raster-cache candidates, and
  evicts unused cache entries before preparing new ones.
- RasterCache defaults to an access threshold of three and limits new picture or
  display-list caches to three per frame to distribute cache-generation work.

## Inferences for Fenestra

- Correct damage needs prior geometry and framebuffer-history state, not only
  the current dirty node bounds.
- Readback effects and indeterminate custom drawing need explicit damage
  expansion or a full-redraw fallback.
- Diff, cache-generation, and saved raster work need separate measurements; a
  visually small mutation can still be expensive to compare.

## Limitations

- Flutter's damage and cache behavior is renderer and embedder specific.
- The access threshold and per-frame cache limit are implementation heuristics,
  not portable performance constants.
- Partial raster work does not prove that a native compositor or presentation
  API will consume partial damage efficiently.

## Follow-up

- Test old and new bounds, removal, framebuffer age, readback effects, and
  partial-present capability in EXP-0001.
- Sweep damage area, fragmentation, diff complexity, and cache pressure in
  EXP-0006.
