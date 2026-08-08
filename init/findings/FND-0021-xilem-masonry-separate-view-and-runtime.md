# FND-0021: Xilem and Masonry separate view diff from retained runtime passes

Status: complete
Questions: RQ-0004, RQ-0005, RQ-0006, RQ-0014, RQ-0015, RQ-0016,
RQ-0037, RQ-0042
Platform scope: cross-platform architecture
Confidence: high

## Statement

The recorded Xilem and Masonry architecture separates typed reactive view
generation and diffing from a retained widget engine with event, rewrite, layout,
paint, and accessibility passes. That separation is a useful candidate and
reference for Fenestra, not evidence that either layer should be adopted.

## Evidence

- SRC-0112 records Xilem as a typed view system over Masonry's retained widget
  tree and describes the 0.4 release as experimental or alpha.
- SRC-0113 records `RenderRoot` ownership, the pass groups, invalidation flags,
  Vello paint output, and AccessKit semantic output.
- SRC-0113 records eager Xilem view generation, memoization, type erasure,
  `static` view values, and planned rather than current hot reload.

## Analysis

The split supports an important Fenestra hypothesis: authoring state need not be
the authoritative runtime tree. Masonry's pass design can also inform EXP-0001
and EXP-0006. Reusing it wholesale would import widget, text, render,
accessibility, lifecycle, and invalidation contracts that must be compared with
Fenestra's requirements.

## Counterevidence and limitations

- Documentation does not establish correctness or cost under Fenestra fixtures.
- Xilem's typed Rust authoring is not Fenestra's requested HTML-like syntax.
- The release and main snapshots have different MSRVs despite the same nominal
  package version.

## Architecture impact

- Keep Xilem and Masonry as explicit candidates in disposable probes.
- Compare their layer split and pass behavior with Dioxus Core plus an owned
  spine and with a minimal Fenestra-specific frontend.
- Require EXP-0001 and EXP-0006 traces and measurements before an adoption
  decision.
