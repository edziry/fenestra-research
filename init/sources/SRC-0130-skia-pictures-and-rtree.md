# SRC-0130: Skia pictures, bounding hierarchy, and resource cache

Status: complete
Source tier: maintained source code
Publisher: Skia Authors
Version: commit 70eb7b04b5a8935bed6448172343aef8573c8bc9
Snapshot date: 2026-08-07
Accessed: 2026-08-07
License: BSD-3-Clause
URLs:

- https://github.com/google/skia/blob/70eb7b04b5a8935bed6448172343aef8573c8bc9/include/core/SkPicture.h
- https://github.com/google/skia/blob/70eb7b04b5a8935bed6448172343aef8573c8bc9/include/core/SkPictureRecorder.h
- https://github.com/google/skia/blob/70eb7b04b5a8935bed6448172343aef8573c8bc9/src/core/SkRTree.h
- https://github.com/google/skia/blob/70eb7b04b5a8935bed6448172343aef8573c8bc9/src/core/SkRTree.cpp
- https://github.com/google/skia/blob/70eb7b04b5a8935bed6448172343aef8573c8bc9/src/gpu/graphite/ResourceCache.h
- https://github.com/google/skia/blob/70eb7b04b5a8935bed6448172343aef8573c8bc9/LICENSE

## Relevance

Skia supplies maintained examples of immutable recorded drawing, optional
bounding-box acceleration, bulk-loaded spatial indexing, and budgeted GPU cache
residency.

## Documented facts

- SkPicture records SkCanvas commands that can be replayed later in whole or in
  part and reports approximate operation and retained-byte counts.
- Its cull rectangle is a bounds hint, not an automatic clipping guarantee.
- SkPictureRecorder produces an immutable picture and can accept an optional
  bounding-box hierarchy for later culling.
- SkRTree is a balanced n-ary hierarchy of bounding rectangles.
- The implementation supports bulk loading with a sort-tile-recursive method,
  not incremental insertion and deletion.
- SkRTree's minimum and maximum child counts, six and eleven, are documented as
  empirically selected.
- One source comment reports a 17 percent recording improvement from skipping a
  Y sort for its expected input, with negligible playback change in that
  workload.
- Graphite ResourceCache tracks a byte budget, budgeted and purgeable bytes,
  non-purgeable resources, a return queue, and LRU ordering by use token.

## Inferences for Fenestra

- Immutable display-list segments with operation, byte, and bounds telemetry are
  a candidate scene representation between retained UI and renderer state.
- Bulk-loaded spatial indexes may suit stable recorded content but can be a poor
  default for a high-churn interactive tree.
- Cache eviction policy must remain separate from safe GPU completion and
  destruction policy.

## Limitations

- SkPicture, SkRTree, and Graphite have Skia-specific data and lifetime models.
- Empirical constants and the reported sort result are not transferable without
  reproducing the workload.
- A bounding hierarchy returns candidates; Fenestra would still need exact
  paint order, transform, clip, visibility, and input-policy checks.

## Follow-up

- Compare immutable display-list partitions with mutable retained primitives.
- Include index build and update time, memory, and exact-candidate filtering in
  the hit-test benchmark.
