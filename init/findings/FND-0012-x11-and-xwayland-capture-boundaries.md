# FND-0012: X11 and XWayland have different capture boundaries

Status: complete
Questions: RQ-0024, RQ-0026, RQ-0034, RQ-0044, RQ-0047
Platform scope: Native X11 and XWayland
Confidence: high

## Statement

Native X11 exposes server resources and extensions that can support root or
individual X-window capture, while an XWayland client remains outside native
Wayland surface resources. Capturing an XWayland root or X pixmap is not evidence
of complete Wayland desktop capture.

## Evidence

- SRC-0078 documents the X11 resource and image model.
- SRC-0083 to SRC-0086 document cursor access, redirected window pixmaps, damage
  regions, and shared-memory images.
- SRC-0090 documents X11 trusted and untrusted authorization distinctions.
- SRC-0091 documents shared XWayland client space and isolation from native
  Wayland clients.
- SRC-0092 documents XWayland runtime modes.

## Analysis

A candidate native Xorg desktop source uses the root pixmap, MIT-SHM, Damage,
and separate cursor state. A candidate individual-window source uses Composite,
a named pixmap, and Damage. These paths require lifecycle and security tests and
must not be reused as the Wayland desktop path.

## Counterevidence and limitations

- `GetImage`, redirected pixmaps, and root capture have visibility, occlusion,
  cursor, performance, and lifecycle constraints that remain to be measured.
- XWayland behavior can differ among compositors and runtime configurations.
- XSECURITY deployment is not evidence that ordinary desktop clients are
  isolated in practice.

## Architecture impact

- Separate native Xorg, XWayland, and portal capture rows.
- Treat X11 capture and input injection as sensitive capabilities.
- Record server vendor, version, extensions, WM, compositor, and authorization
  context for every X11 experiment.
