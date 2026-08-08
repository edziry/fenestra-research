# SRC-0107: cosmic-text layout, editing, and rasterization

Status: complete
Source tier: maintained source code and project documentation
Publisher: System76
Version: 0.19.0 at commit c24886c2471e5606587c46090cd25dbbf209186b
MSRV: Rust 1.89
License: MIT OR Apache-2.0
Accessed: 2026-08-07
URLs:

- https://github.com/pop-os/cosmic-text/blob/c24886c2471e5606587c46090cd25dbbf209186b/README.md
- https://github.com/pop-os/cosmic-text/blob/c24886c2471e5606587c46090cd25dbbf209186b/Cargo.toml
- https://github.com/pop-os/cosmic-text/blob/c24886c2471e5606587c46090cd25dbbf209186b/src/lib.rs
- https://github.com/pop-os/cosmic-text/blob/c24886c2471e5606587c46090cd25dbbf209186b/src/edit/editor.rs
- https://github.com/pop-os/cosmic-text/blob/c24886c2471e5606587c46090cd25dbbf209186b/src/buffer.rs

## Relevance

cosmic-text is a comparison candidate for integrated text shaping, font
fallback, layout, editing, and optional rasterization.

## Documented facts

- The project combines HarfRust shaping, font discovery and fallback,
  bidirectional layout, editing, and optional Swash rasterization.
- Its documented ownership model uses application-level `FontSystem` and
  `SwashCache` values with a `Buffer` for each text widget.
- The editing modules include cursor, selection, hit, scrolling, and
  bidirectional text behavior.
- The README describes its complete feature set as operating on Windows, Linux,
  and macOS.
- The README still lists some wrapping and clipboard work as incomplete, while
  the inspected source exports an `Ellipsize` API. The documentation and source
  therefore need a feature-by-feature probe rather than an absence claim.
- The manifest records Rust 1.89 and dual MIT or Apache-2.0 licensing.

## Inferences for Fenestra

- The integrated buffer and raster cache may simplify a first text probe.
- The same integration may overlap with Fenestra's intended renderer, semantic
  tree, and invalidation ownership.
- cosmic-text should remain an EXP-0005 comparator until the shared text corpus
  measures editing, fallback, index conversion, damage, and raster boundaries.

## Limitations

- The inspected project material does not define a native IME adapter,
  accessibility tree, window system, or platform semantic bridge.
- README roadmap statements and exported APIs are not fully synchronized.
- Repository examples do not establish behavior for Fenestra's complete script,
  accessibility, and fractional-scale matrix.
