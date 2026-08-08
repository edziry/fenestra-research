# FND-0009: Wayland overlay capabilities are separately negotiated

Status: complete
Questions: RQ-0023, RQ-0024, RQ-0025
Platform scope: Native Wayland desktops
Confidence: high

## Statement

Wayland alpha, pointer and touch input regions, keyboard interactivity, global
placement, and desktop layer are separate capabilities. `xdg-shell` does not
provide a portable overlay or always-on-top contract, while layer-shell is an
optional compositor protocol rather than a universal desktop baseline.

## Evidence

- SRC-0045 documents alpha-related surface state, opaque regions, and pointer or
  touch input regions independently.
- SRC-0048 documents the `xdg-shell` toplevel and popup roles and their
  compositor-controlled placement contract.
- SRC-0049 documents layer-shell layers, anchors, exclusive zones, and keyboard
  interactivity.
- SRC-0047 distinguishes standard protocol maturity categories; layer-shell is
  maintained separately by wlroots.

## Analysis

An empty input region can provide pointer and touch pass-through for a surface,
but it does not itself define keyboard focus, activation, layer, or global
placement. A proposed click-through overlay can combine layer-shell, an input
region, and non-interactive keyboard policy only when each capability is
advertised and verified.

## Counterevidence and limitations

- Protocol availability and combined behavior differ by compositor.
- An ordinary `xdg_toplevel` may visually approximate some overlay scenarios but
  is not semantically equivalent.
- No compositor matrix has yet produced observed results.

## Architecture impact

- Model visual alpha, input region, keyboard policy, placement, and layer
  separately.
- Keep layer-shell optional and capability-discovered.
- Report fallback behavior as degraded or unavailable rather than portable.
