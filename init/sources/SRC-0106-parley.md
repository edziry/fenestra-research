# SRC-0106: Parley text layout and editing

Status: complete
Source tier: maintained source code and project documentation
Publisher: Linebender
Version: 0.11.0 at commit 033e0b000d3dd1c1bcd0097da5a4d60ded8d4937
MSRV: Rust 1.88
License: Apache-2.0 OR MIT
Accessed: 2026-08-07
URLs:

- https://github.com/linebender/parley/blob/033e0b000d3dd1c1bcd0097da5a4d60ded8d4937/README.md
- https://github.com/linebender/parley/blob/033e0b000d3dd1c1bcd0097da5a4d60ded8d4937/Cargo.toml
- https://github.com/linebender/parley/blob/033e0b000d3dd1c1bcd0097da5a4d60ded8d4937/parley/src/lib.rs
- https://github.com/linebender/parley/blob/033e0b000d3dd1c1bcd0097da5a4d60ded8d4937/parley/src/editing/editor.rs
- https://github.com/linebender/parley/blob/033e0b000d3dd1c1bcd0097da5a4d60ded8d4937/parley/src/layout/accessibility.rs

## Relevance

Parley is a candidate text layout and editing component for a Fenestra-owned UI
tree and renderer. Its optional AccessKit output is also relevant to the text
semantics boundary.

## Documented facts

- Parley provides rich text shaping, line breaking, bidirectional reordering,
  alignment, and layout over styled text.
- Its dependency stack includes Fontique for font enumeration and fallback,
  HarfRust for shaping, Skrifa for font data, and ICU4X components for Unicode
  analysis.
- A layout can be re-line-broken and re-aligned, while text or style changes
  require rebuilding the layout.
- `PlainEditor` provides plain-text cursor, selection, editing, and IME
  composition or preedit state.
- The optional AccessKit integration can emit text-run nodes and positions. The
  application still owns the root control node, actions, and platform adapter.
- The optional `complex-scripts` feature enables dictionary-based breaking for
  named scripts; the disabled configuration uses reduced fallback behavior.
- The manifest records Rust 1.88 and dual Apache-2.0 or MIT licensing.

## Inferences for Fenestra

- Parley can be tested as a renderer-neutral text subsystem below Fenestra-owned
  controls and semantics.
- Its AccessKit support may reduce text-range translation work, but it does not
  establish the complete semantic tree or native adapter contract.
- Layout rebuild cost, index-unit conversions, font fallback, IME composition,
  and accessibility output need measurement in EXP-0005 before selection.

## Limitations

- The source does not provide native windows, a platform IME bridge, renderer
  presentation, or a complete accessibility tree.
- The project is pre-1.0, and its changelog permits MSRV changes in patch
  releases.
- The optional script-breaking feature and exact Unicode data versions must be
  pinned for repeatable comparisons.
