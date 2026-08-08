# SRC-0132: Original R-tree paper

Status: complete
Source tier: original research paper and institutional archive
Technical report authors: A. Guttman and Michael Stonebraker
Conference paper author: Antonin Guttman
Technical report: UCB/ERL M83/64, 1983
Conference publication: ACM SIGMOD 1984, pages 47-57
DOI: 10.1145/602259.602266
Accessed: 2026-08-07
License: not a software source; ACM publication copyright applies
URLs:

- https://www2.eecs.berkeley.edu/Pubs/TechRpts/1983/205.html
- https://doi.org/10.1145/602259.602266

## Relevance

The paper defines the dynamic spatial-index family most directly relevant to
candidate hit-test and damage-region indexes.

## Documented facts

- An R-tree is a height-balanced index whose leaf records contain an
  n-dimensional rectangle and a pointer to an object bounded by that rectangle.
- Higher nodes contain rectangles enclosing their child-node rectangles, and
  all leaves are at the same level.
- Rectangle search descends through every child entry whose rectangle overlaps
  the query and checks overlapping records at leaves.
- Insertion selects a leaf, adds the new record, adjusts covering rectangles,
  and propagates node splits toward the root when required.
- Deletion can remove under-full nodes and reinsert orphaned entries while
  adjusting covering rectangles.
- The split algorithms seek to reduce covering area and overlap because overlap
  can force a query to visit multiple subtrees.
- The reported evaluation uses spatial database and VLSI-layout workloads, not
  interactive UI hit testing.

## Inferences for Fenestra

- A dynamic R-tree can reduce candidate checks for sparse large scenes, but its
  update and overlap costs must be included in any UI comparison.
- Returning spatial candidates is insufficient for topmost hit testing; exact
  Z order, clips, transforms, visibility, and input policy remain required.

## Limitations

- The original workload, storage assumptions, and dimensions differ from a
  retained in-memory UI tree.
- The paper predates current cache hierarchies, vectorized scans, GPU scenes,
  and Fenestra's frame and mutation constraints.
- The publication is evidence about the algorithm, not reusable implementation
  code or a recommendation to select an R-tree.

## Follow-up

- Compare dynamic R-tree updates and queries with reverse-order scans,
  hierarchical subtree bounds, and a bulk-rebuilt index in EXP-0006.
