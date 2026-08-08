# FND-0035: Engine heuristics are evidence to measure, not constants to copy

Status: complete
Questions: RQ-0017, RQ-0018, RQ-0036, RQ-0038
Platform scope: cross-platform performance policy
Confidence: high

## Statement

Maintained engines use workload-specific heuristics for tiles, caches, spatial
indexes, culling, and retention. Their source comments support measuring these
tradeoffs but do not justify copying their numeric thresholds into Fenestra.

## Evidence

- SRC-0129 records WebRender's arbitrary maximum of twelve cache slices based on
  assumed GPU-memory and composition overhead.
- SRC-0128 records Flutter's access threshold of three and per-frame limit of
  three newly generated picture or display-list raster caches.
- SRC-0130 records SkRTree child counts of six and eleven as empirical and a
  workload-specific recording improvement from omitting one sort.
- SRC-0126 records that Qt omits general CPU-side viewport culling because its
  bookkeeping can hurt scenes that already avoid unnecessary content.

## Analysis

The relevant crossover depends on tree and primitive count, mutation locality,
damaged area, region fragmentation, effects, renderer batching, target history,
GPU architecture, presentation behavior, memory pressure, and submission age.
A local cost model may use these observations, but its thresholds must come from
repeatable Fenestra workloads and environment manifests.

## Counterevidence and limitations

- Existing heuristics may be useful starting values for disposable probes.
- A fully adaptive policy adds telemetry and decision overhead and may oscillate.
- One benchmark machine cannot establish a cross-platform threshold.

## Architecture impact

- Keep full work as a measured baseline and correctness fallback.
- Report raw crossover surfaces by backend and adapter before proposing policy.
- If an adaptive choice is tested, include hysteresis, bounded state, and an
  explicit override so policy instability remains observable.
