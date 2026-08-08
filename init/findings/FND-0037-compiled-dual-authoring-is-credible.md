# FND-0037: Compiled dual authoring and reactive bindings are credible controls

Status: complete
Questions: RQ-0004, RQ-0005, RQ-0006, RQ-0007, RQ-0037, RQ-0042
Platform scope: cross-platform Rust authoring and UI runtime
Confidence: high

## Statement

A maintained Rust UI framework demonstrates external markup and inline macro
authoring that generate Rust component APIs, together with dependency-tracked
reactive property bindings. This makes Fenestra's broad dual-authoring and
direct-reactivity direction credible enough to prototype, but does not validate
Fenestra's exact grammar, semantic parity, structural update model, memory cost,
or dependency choice.

## Evidence

- SRC-0135 documents Slint's inline `slint!` and build-script compilation of
  external `.slint` files into generated Rust component APIs.
- SRC-0135 documents host-tokenizer limitations unique to inline markup, which
  require explicit syntax and diagnostic parity tests.
- SRC-0135 documents property-read dependency registration, dirty notification,
  lazy binding evaluation, and compiler-enforced purity.
- SRC-0110 records Dioxus Core's runtime and mutation-stream boundary while its
  source record keeps RSX tooling in separate crates. SRC-0112 and SRC-0113
  provide typed-view and retained-runtime controls.

## Analysis

The existence of both compiled frontends reduces feasibility uncertainty around
the build boundary. The documented tokenizer differences also show why a shared
schema and compiler path must define observable equivalence rather than assume
identical source acceptance. Property dependency tracking supports the direct
slot lane, but dynamic child insertion, identity, keys, lifecycle, transaction
ordering, cancellation, and downstream relayout still require Fenestra's local
reconciliation experiment.

## Counterevidence and limitations

- No source supplies Fenestra's high-churn, large-tree, memory, build, binary,
  diagnostic, or source-map results.
- Slint's language, runtime, widget, renderer, and style contracts are not shown
  to satisfy ADR-0001's exact boundaries and cannot serve as a drop-in
  implementation assumption.
- Slint's license routes and distribution conditions require explicit review
  before any reuse decision.

## Architecture impact

- Add a pinned Slint comparison lane to EXP-0007, alongside purpose-built and
  full-description baselines.
- Require external and inline corpora to report accepted syntax differences,
  equivalent typed schemas, diagnostics, and generated artifacts.
- Keep keyed structural reconciliation, unified mutation logging, and all
  downstream invalidation under Fenestra ownership until experiments justify a
  narrower reusable boundary.
