# SRC-0110: Dioxus Core virtual DOM and component runtime

Status: complete
Source tier: maintained source code and project documentation
Publisher: Dioxus Labs
Stable version: 0.7.10 at commit 57d6794ad60b949e5bd8aa282f6f8c3dc97a365e
Alpha version: 0.8.0-alpha.1 at package VCS commit 5fb7e6e1ca748a0901bd536388c7eb567e560b74
MSRV: Rust 1.76.0 for 0.7.10; Rust 1.85.0 for 0.8.0-alpha.1
License: package manifest says MIT OR Apache-2.0
Accessed: 2026-08-07
URLs:

- https://github.com/DioxusLabs/dioxus/blob/57d6794ad60b949e5bd8aa282f6f8c3dc97a365e/packages/core/README.md
- https://github.com/DioxusLabs/dioxus/blob/57d6794ad60b949e5bd8aa282f6f8c3dc97a365e/packages/core/Cargo.toml
- https://github.com/DioxusLabs/dioxus/blob/57d6794ad60b949e5bd8aa282f6f8c3dc97a365e/packages/core/src/virtual_dom.rs
- https://github.com/DioxusLabs/dioxus/tree/5fb7e6e1ca748a0901bd536388c7eb567e560b74

## Relevance

Dioxus Core is a candidate authoring, component, scheduling, and reconciliation
layer above Fenestra-owned retained UI, semantic, scene, and platform state.

## Documented facts

- The core crate provides a `VirtualDom`, component scopes, events, asynchronous
  work, suspense behavior, and a mutation stream for an external renderer.
- The external renderer is responsible for applying mutations to its real tree.
- RSX syntax, HTML element definitions, hooks, and signals live in separate
  crates rather than all being part of `dioxus-core`.
- Dioxus Core does not itself provide Fenestra's style, layout, paint, native
  window, or accessibility implementations.
- The stable 0.7.10 manifest records Rust 1.76.0. The inspected 0.8.0 alpha
  package records Rust 1.85.0.
- The package manifest declares MIT or Apache-2.0, while the stable core README
  still says MIT. This metadata difference needs license review.

## Inferences for Fenestra

- The renderer boundary makes Dioxus Core a testable candidate without requiring
  a browser renderer, but this does not select it.
- EXP-0001 and the authoring study must verify stable identity, keyed updates,
  component lifecycle, cancellation, portals, multiple windows, and source
  tracing against Fenestra's committed-generation contract.
- The stable release and alpha line should not be mixed in one measurement lane.

## Limitations

- The source does not prove that every required Fenestra update maps cleanly to
  the mutation protocol.
- The root project's description of native rendering as experimental should not
  be treated as a direct maturity claim about the isolated core crate.
- The 0.8.0-alpha.1 release tag and published package VCS metadata point to
  sibling commits; the package VCS commit above is the reproducible source pin.
