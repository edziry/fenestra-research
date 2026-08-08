# SRC-0004: Taffy repository and README

Status: complete
Source tier: maintained source code and project documentation
Publisher: Dioxus Labs
Version: commit 9d9dcff2a0938479bb98e345c322de8dba9a3ed1
Commit date: 2026-08-07
Accessed: 2026-08-07
URL: https://github.com/DioxusLabs/taffy/blob/9d9dcff2a0938479bb98e345c322de8dba9a3ed1/README.md
License: MIT
License evidence: https://github.com/DioxusLabs/taffy/blob/9d9dcff2a0938479bb98e345c322de8dba9a3ed1/LICENSE

## Relevance

Taffy is a candidate reusable layout engine for the bounded style and layout
contract.

## Documented claims

- The project describes Taffy as a cross-platform UI layout library written in
  Rust and intended for reuse by other UI and GUI systems.
- The inspected README states that it implements CSS Block, Flexbox, and Grid
  layout algorithms.
- Its example uses a retained tree of node IDs, style values, child relationships,
  and an explicit layout computation.
- The inspected repository identifies an MIT license.

## What this source does not establish

- A CSS parser, selector matcher, cascade, style inheritance, invalidation graph,
  renderer, text engine, scrolling implementation, events, or accessibility.
- Conformance with the exact Fenestra subset, especially intrinsic text,
  baselines, overflow, positioned layout, fractional scale, and incremental
  mutation requirements.
- Whether Fenestra should expose Taffy semantics directly in its public style
  contract.

## Follow-up

- Build a Fenestra-specific conformance corpus before selecting a layout engine.
- Compare Taffy's lower-level traits and cache behavior with Fenestra's tree and
  invalidation ownership.
- Measure localized mutation, full recomputation, virtualized scrolling, and
  text-measurement callbacks.
