# SRC-0108: AccessKit core schema

Status: complete
Source tier: maintained source code and project documentation
Publisher: AccessKit contributors
Version: accesskit 0.24.1 at commit a55d3e1a18bb9ef0e4bccc9083fb13c3e0ad8969
MSRV: Rust 1.85
License: MIT OR Apache-2.0, with separately noted Chromium-derived code
Accessed: 2026-08-07
URLs:

- https://github.com/AccessKit/accesskit/blob/a55d3e1a18bb9ef0e4bccc9083fb13c3e0ad8969/README.md
- https://github.com/AccessKit/accesskit/blob/a55d3e1a18bb9ef0e4bccc9083fb13c3e0ad8969/Cargo.toml
- https://github.com/AccessKit/accesskit/blob/a55d3e1a18bb9ef0e4bccc9083fb13c3e0ad8969/common/README.md
- https://github.com/AccessKit/accesskit/blob/a55d3e1a18bb9ef0e4bccc9083fb13c3e0ad8969/common/Cargo.toml
- https://github.com/AccessKit/accesskit/blob/a55d3e1a18bb9ef0e4bccc9083fb13c3e0ad8969/LICENSE.chromium

## Relevance

AccessKit core is a candidate schema between Fenestra's logical or semantic tree
and platform accessibility adapters.

## Documented facts

- AccessKit defines a cross-platform semantic tree schema with integer node IDs,
  roles, properties, actions, and incremental tree updates.
- A provider sends a complete initial tree and later updates. The adapter retains
  the complete current tree.
- The documentation permits immediate-mode providers when they preserve stable
  node IDs across updates.
- The core schema is separate from the platform adapter crates.
- The project describes released adapter support as incomplete and does not yet
  claim rich-text or hypertext parity across platforms.
- The manifest records Rust 1.85 and dual MIT or Apache-2.0 licensing. The
  repository also identifies Chromium-derived portions under a BSD-style notice.

## Inferences for Fenestra

- Stable AccessKit IDs can be derived from, but should not replace, Fenestra's
  logical identity contract.
- Incremental semantic updates can be produced from committed UI generations,
  subject to EXP-0005 validation of focus, actions, text ranges, and teardown.
- The retained adapter tree makes semantic invalidation and update ordering part
  of Fenestra's correctness contract.

## Limitations

- AccessKit core does not provide text shaping, layout, editing, widget
  semantics, native windows, or rendering.
- A schema record cannot establish correctness of Windows UI Automation or Linux
  AT-SPI behavior; those require adapter and assistive-technology tests.
- The Chromium-derived license notice needs normal dependency-license review.
