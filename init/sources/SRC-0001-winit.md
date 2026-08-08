# SRC-0001: winit repository and README

Status: complete
Source tier: maintained source code and project documentation
Publisher: rust-windowing
Version: commit 4e6525b4b75864fa1648064bd56896756a171481
Commit date: 2026-08-07
Accessed: 2026-08-07
URL: https://github.com/rust-windowing/winit/blob/4e6525b4b75864fa1648064bd56896756a171481/README.md
License: Apache-2.0
License evidence: https://github.com/rust-windowing/winit/blob/4e6525b4b75864fa1648064bd56896756a171481/LICENSE

## Relevance

winit is a candidate focused UI backend building block for cross-platform window
creation and event delivery.

## Documented claims

- The project describes itself as cross-platform window creation and management
  in Rust.
- It creates windows and delivers window, keyboard, and pointer-related events.
- It describes itself as a low-level building block and states that rendering
  requires platform-specific getters or another library.
- The inspected README advertises `0.31.0-beta.2` and an MSRV of Rust 1.86.
- The repository contains distinct Win32, Wayland, and X11 implementation crates
  in the inspected tree.

## What this source does not establish

- Complete support for Fenestra transparency, overlay, click-through, IME,
  accessibility, notification, capture, or packaging requirements.
- Compatibility of the beta API with a long-lived Fenestra backend contract.
- Correct behavior on the environment matrix proposed by Fenestra.
- Suitability of its event-loop ownership for Fenestra async and scheduling.

## Follow-up

- Inspect the feature and platform modules at the same commit.
- Compare direct platform backends with a winit-based backend.
- Prototype window lifecycle, transparency, input regions, IME, accessibility
  integration, and raw rendering handles.
