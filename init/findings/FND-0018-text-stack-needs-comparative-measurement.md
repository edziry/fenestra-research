# FND-0018: The text stack needs comparative measurement

Status: complete
Questions: RQ-0010, RQ-0011, RQ-0037, RQ-0043
Platform scope: cross-platform architecture
Confidence: high

## Statement

Parley and cosmic-text expose materially different subsystem boundaries, and the
recorded sources do not establish a preferred Fenestra text stack. Both must be
tested with the same international editing, geometry, fallback, damage, and
accessibility corpus before selection.

## Evidence

- SRC-0106 records a rich layout model, plain editor, renderer-neutral output,
  and optional AccessKit text-run generation.
- SRC-0107 records a per-widget buffer model that combines shaping, layout,
  editing, and optional Swash rasterization.
- Both source records leave native IME integration and complete semantic control
  behavior to Fenestra or another layer.

## Analysis

Parley's boundary may align with a Fenestra-owned renderer and semantic tree,
while cosmic-text's integrated buffer and raster cache may simplify an initial
implementation. These are hypotheses about fit, not measured conclusions.
EXP-0005 needs identical fixtures, feature flags, fonts, Unicode data, index
conversions, and platform callbacks for a fair comparison.

## Counterevidence and limitations

- Project documentation cannot predict Fenestra-specific rebuild, allocation,
  or damage costs.
- cosmic-text documentation and exported APIs show at least one roadmap
  ambiguity, so capability claims require probes.
- Parley and cosmic-text may both fail a required script, editing, or semantic
  case.

## Architecture impact

- Keep both candidates behind the same disposable text-engine seam.
- Measure correctness before performance and include a full-rebuild oracle.
- Do not describe either candidate as strongest until recorded measurements and
  integration evidence support that comparison.
