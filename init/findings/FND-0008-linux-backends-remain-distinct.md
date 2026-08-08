# FND-0008: Linux display backends remain distinct

Status: complete
Questions: RQ-0024, RQ-0025, RQ-0044, RQ-0047
Platform scope: Native Wayland, native X11, and XWayland
Confidence: high

## Statement

Native Wayland, native X11, and XWayland have different object, window-policy,
coordinate, global-observation, input-authority, and security contracts.
Fenestra must record them as separate backends or execution environments rather
than one generic Linux desktop capability.

## Evidence

- SRC-0045, SRC-0046, and SRC-0048 document Wayland registry, surface, role, and
  compositor-mediated window contracts.
- SRC-0078 to SRC-0080 document X11 resources and window-manager conventions.
- SRC-0091 and SRC-0092 document XWayland as an X server that is also a Wayland
  client, with a compositor-owned X window manager in rootless operation.
- SRC-0059 documents `xwayland-shell-v1` as compositor-to-XWayland integration,
  not a normal application protocol.

## Analysis

It is an inference that implementation may share internal traits, event types,
and rendering code. Those common pieces cannot erase runtime protocol discovery,
window-manager policy, coordinate limits, or the X11 and Wayland security
boundary. `$DISPLAY` alone does not establish native Xorg.

## Counterevidence and limitations

- Individual abstractions such as winit may normalize useful common behavior.
- Exact XWayland translation behavior remains compositor-specific and requires
  observation.

## Architecture impact

- Preserve separate native Wayland and native X11 backend capability records.
- Treat XWayland as an explicit test dimension and translation boundary.
- Do not infer native Xorg behavior from a successful XWayland test.
