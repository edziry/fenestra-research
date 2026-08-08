# SRC-0113: Xilem and Masonry main-branch architecture

Status: complete
Source tier: maintained source code and project documentation
Publisher: Linebender
Version: main snapshot 7819435e592f3b3dda75432740264ef5fc1ddaa2
Snapshot date: 2026-08-07
Declared package version: 0.4.0
MSRV: Rust 1.92
License: Apache-2.0
Accessed: 2026-08-07
URLs:

- https://github.com/linebender/xilem/blob/7819435e592f3b3dda75432740264ef5fc1ddaa2/ARCHITECTURE.md
- https://github.com/linebender/xilem/blob/7819435e592f3b3dda75432740264ef5fc1ddaa2/masonry/README.md
- https://github.com/linebender/xilem/blob/7819435e592f3b3dda75432740264ef5fc1ddaa2/masonry/ARCHITECTURE.md
- https://github.com/linebender/xilem/blob/7819435e592f3b3dda75432740264ef5fc1ddaa2/masonry_core/src/doc/pass_system.md
- https://github.com/linebender/xilem/blob/7819435e592f3b3dda75432740264ef5fc1ddaa2/xilem/ARCHITECTURE.md
- https://github.com/linebender/xilem/blob/7819435e592f3b3dda75432740264ef5fc1ddaa2/xilem_core/README.md

## Relevance

This snapshot documents the current responsibility split and invalidation model
more directly than the 0.4 release overview.

## Documented facts

- A Masonry `RenderRoot` owns the retained widget tree.
- Masonry groups processing into event passes, rewrite passes, and render passes.
  Documented work includes pointer, text, accessibility, tree mutation, focus,
  layout, scrolling, composition, paint, and AccessKit output.
- Widgets set invalidation flags that schedule later passes rather than directly
  reconciling application data.
- Xilem supplies the typed view generation and diff layer above Masonry. View
  generation is eager unless mechanisms such as memoization prune work.
- Xilem supports type erasure through `AnyView`, and view values are required to
  be `static`.
- Xilem Core does not currently provide hot reload; its documentation describes
  that as planned work.
- The main snapshot still declares nominal package version 0.4.0 but records Rust
  1.92. Project policy permits MSRV increases in patch releases.

## Inferences for Fenestra

- The pass model is a concrete candidate and reference for Fenestra invalidation,
  but its behavior must be measured rather than copied by analogy.
- Adopting Masonry wholesale would couple Fenestra to its widget, render, text,
  accessibility, and pass contracts; that replacement cost belongs in EXP-0006.
- Xilem's typed view model is a candidate for comparison with Dioxus Core and a
  Fenestra-specific frontend, not an authoring decision.

## Limitations

- A moving main snapshot is not a release compatibility promise.
- The nominal version does not communicate the observed MSRV shift from the 0.4
  release, so experiments must pin both commit and toolchain.
- Architecture documents do not establish Fenestra fixture correctness,
  performance, diagnostics, or platform behavior.
