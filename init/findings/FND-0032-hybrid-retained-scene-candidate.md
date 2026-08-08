# FND-0032: Retained UI plus immutable display lists is a candidate

Status: complete
Questions: RQ-0014, RQ-0015, RQ-0018, RQ-0020
Platform scope: cross-platform scene architecture
Confidence: medium

## Statement

The evidence supports testing a hybrid in which Fenestra retains authoritative
UI and derived state while publishing immutable display-list or scene segments
to a renderer. It does not eliminate full rebuilds, a mutable retained render
scene, or other publication protocols.

## Evidence

- SRC-0126 records a retained QSGNode tree that completely describes a frame and
  is detached from the QQuickItem objects that created it.
- SRC-0127 records Flutter repaint boundaries, picture layers, and retained
  engine-layer handles.
- SRC-0129 records interned records shared across display lists and an immutable
  render-task graph constructed once per frame.
- SRC-0130 records immutable SkPicture command streams with optional bounding
  hierarchy and operation and byte estimates.

## Analysis

A retained logical tree can own identity, state, layout, semantics, and input,
while immutable render segments create a publication and threading boundary.
Stable segment identity can permit reuse without making mutable application
objects visible to the render owner. Segment size remains a policy: smaller
segments can reduce repaint work but increase records, bounds, caches, and draw
or composition overhead.

## Counterevidence and limitations

- Immutable segments may be rebuilt frequently in highly dynamic scenes.
- A second retained representation increases memory and synchronization cost.
- The sources use different rendering APIs and do not establish a universal
  repaint-boundary policy.
- Full reconstruction can be simpler and faster for small or fully changing
  scenes.

## Architecture impact

- Compare full scene construction, mutable retained primitives, immutable
  segments, and a hybrid under the same correctness oracle.
- Keep stable UI identity separate from render-segment and GPU-resource identity.
- Do not expose the candidate publication representation as a compatibility
  promise before EXP-0001 and EXP-0006.
