# SRC-0112: Xilem and Masonry 0.4 release

Status: complete
Source tier: maintained source code and project documentation
Publisher: Linebender
Version: xilem 0.4.0 and masonry 0.4.0 at commit 001282df3635352ad2756e5711c6e8385e7a4e5f
Release date: 2025-10-29
MSRV: Rust 1.88
License: Apache-2.0
Accessed: 2026-08-07
URLs:

- https://github.com/linebender/xilem/tree/001282df3635352ad2756e5711c6e8385e7a4e5f
- https://github.com/linebender/xilem/blob/001282df3635352ad2756e5711c6e8385e7a4e5f/README.md
- https://github.com/linebender/xilem/blob/001282df3635352ad2756e5711c6e8385e7a4e5f/Cargo.toml
- https://github.com/linebender/xilem/blob/001282df3635352ad2756e5711c6e8385e7a4e5f/xilem/README.md

## Relevance

The 0.4 release provides a reproducible point for evaluating a reactive Rust
authoring layer over a retained native widget engine.

## Documented facts

- Masonry supplies a retained widget tree and event, update, layout, paint, and
  accessibility responsibilities.
- Xilem supplies a typed reactive view system that diffs view descriptions into
  retained widget updates.
- The repository stack uses winit, Vello, wgpu, Parley, and AccessKit.
- Xilem emphasizes idiomatic typed Rust with limited macro use rather than an
  HTML-like authoring language.
- The project describes the overall stack as experimental and Xilem 0.4 as an
  alpha release.
- The release manifest records Rust 1.88 and Apache-2.0 licensing.

## Inferences for Fenestra

- The release is a candidate architecture reference for separating declarative
  authoring from retained runtime state.
- Reuse of Masonry or Xilem remains a hypothesis because their widget and view
  contracts may not match Fenestra's component, style, surface-export, and
  backend requirements.
- EXP-0001, EXP-0002, and EXP-0006 should compare reuse with a bounded owned
  spine using the same fixtures.

## Limitations

- Experimental and alpha labels do not establish production stability.
- The source does not provide HTML-like syntax or CSS semantics as Fenestra
  defines them.
- The 0.4 release is a historical snapshot and does not describe every current
  main-branch architecture change.
