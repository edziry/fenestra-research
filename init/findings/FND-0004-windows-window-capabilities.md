# FND-0004: Windows special-window capabilities are orthogonal

Status: complete
Questions: RQ-0022, RQ-0025
Platform scope: Windows
Confidence: high

## Statement

Windows visual transparency, transparent painting order, hit-test continuation,
activation, focus, topmost ordering, taskbar presence, and capture affinity have
separate API semantics. Fenestra must not represent them as one portable
`overlay` or `click-through` flag.

## Evidence

- SRC-0009 documents layered-window alpha and hit-test behavior.
- SRC-0010 documents distinct extended styles for painting, activation, layered
  windows, and tool-window behavior.
- SRC-0011 limits `HTTRANSPARENT` continuation to underlying windows in the same
  thread.
- SRC-0012 documents display affinity as an own-process top-level window feature
  and explicitly not a DRM guarantee.

## Analysis

A Fenestra window capability model needs separate requested and observed states.
Cross-process click-through, per-region behavior, and DirectComposition
interaction remain experiment results rather than documented universal support.

## Counterevidence and limitations

- Documentation describes API pieces, not every combined style and compositor
  interaction.
- Winit or another shell may expose some combinations under different names.

## Architecture impact

- Model alpha, input region, activation, focus, ordering, desktop presence, and
  capture affinity independently.
- Require runtime and experimental capability records for combined behavior.
