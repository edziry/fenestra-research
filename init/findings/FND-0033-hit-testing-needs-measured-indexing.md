# FND-0033: Hit-test indexing must beat a correct traversal baseline

Status: complete
Questions: RQ-0013, RQ-0014, RQ-0015, RQ-0017
Platform scope: cross-platform input and scene
Confidence: high

## Statement

A spatial index is not a prerequisite for a correct retained hit tester. The
candidate index must reduce total update plus query cost relative to reverse
paint-order traversal or hierarchical bounds while preserving exact order,
transform, clip, visibility, and input-policy behavior.

## Evidence

- SRC-0129 records that WebRender snapshots spatial data for the rendered frame
  and checks hit-test items in reverse order with exact geometry and clip tests.
- SRC-0130 records a Skia R-tree that is bulk-loaded rather than incrementally
  updated and returns intersecting candidates.
- SRC-0132 records the original dynamic R-tree search, insertion, deletion, and
  overlap behavior.

## Analysis

Reverse traversal has minimal maintenance cost and naturally preserves topmost
order, so it can win for small, overlapping, or frequently changing scenes.
Hierarchical subtree bounds add pruning while reusing retained structure. A
dynamic R-tree can help sparse large scenes but adds updates and may visit
multiple overlapping branches. A bulk index shifts cost to rebuild boundaries.

## Counterevidence and limitations

- WebRender's browser scene shape is not a Fenestra performance result.
- The original R-tree evaluation used database and VLSI geometry rather than UI
  workloads.
- Candidate counts alone omit exact-test, ordering, memory, and mutation costs.

## Architecture impact

- Use reverse paint-order traversal as the correctness and cost baseline.
- Compare flat traversal, hierarchical subtree bounds, dynamic R-tree, and
  bulk-rebuilt index over the same presented-frame snapshot.
- Report update and query distributions together before selecting an index.
