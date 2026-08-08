# SRC-0111: Blitz HTML and CSS renderer

Status: complete
Source tier: maintained source code and project documentation
Publisher: Dioxus Labs and contributors
Version: 0.3.0-beta.1 at package VCS commit 11279518661e1e0af3ee141c232daffa8968d3fe
MSRV: Rust 1.89
License: MIT OR Apache-2.0; stylo_taffy also permits MPL-2.0
Accessed: 2026-08-07
URLs:

- https://github.com/DioxusLabs/blitz/blob/11279518661e1e0af3ee141c232daffa8968d3fe/README.md
- https://github.com/DioxusLabs/blitz/blob/11279518661e1e0af3ee141c232daffa8968d3fe/Cargo.toml
- https://github.com/DioxusLabs/blitz/blob/44d4ba1d8d9a4541412be24684654eff4380e6cd/docs/architecture.mmd
- https://github.com/DioxusLabs/blitz/blob/44d4ba1d8d9a4541412be24684654eff4380e6cd/packages/blitz-dom/src/lib.rs
- https://github.com/DioxusLabs/blitz/blob/44d4ba1d8d9a4541412be24684654eff4380e6cd/packages/accesskit_xplat/README.md

## Relevance

Blitz is a control implementation showing that a Rust-native HTML and CSS stack
can integrate existing layout, text, paint, and accessibility components. It is
not a proposed production baseline for Fenestra.

## Documented facts

- The project describes a modular HTML and CSS renderer without an embedded
  browser engine.
- Its architecture combines DOM state, Stylo, Taffy, Parley, events, and
  accessibility in `blitz-dom`, with separate paint, HTML, shell, and networking
  packages.
- The HTML wrapper is documented as noninteractive, while the Dioxus native
  integration supplies an interactive route.
- The README explicitly describes the project as pre-alpha and not recommended
  for building applications.
- The inspected beta package has no matching repository release tag, so the
  package VCS SHA is the reproducible source identity.
- The workspace records Rust 1.89 and MIT or Apache-2.0 licensing. Its
  `stylo_taffy` package also permits MPL-2.0.

## Inferences for Fenestra

- Blitz is useful as a feasibility and scope-control comparison, especially for
  identifying which HTML and CSS responsibilities expand into browser-engine
  work.
- Matching a bounded Fenestra fixture can be compared with Blitz, but production
  adoption cannot be inferred from feature presence.
- Importing DOM, Stylo, or HTML parsing would need an explicit scope and
  replacement-cost analysis against Fenestra's bounded authoring language.

## Limitations

- Pre-alpha status, an untagged beta package snapshot, and explicit project
  warnings prevent treating Blitz as a production baseline.
- The cross-platform AccessKit package at the inspected main snapshot carries a
  use-at-own-risk warning.
- The source does not establish production stability, compatibility, or support
  for Fenestra's full native integration matrix.
