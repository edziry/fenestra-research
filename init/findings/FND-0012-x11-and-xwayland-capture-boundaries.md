# FND-0012: X11 and XWayland have different capture boundaries

Status: complete
Scope disposition: retained external capture and backend-security evidence;
capture implementation deferred by ADR-0001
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

A future external native-Xorg desktop source could use the root pixmap, MIT-SHM,
Damage, and separate cursor state. A future individual-window source could use
Composite, a named pixmap, and Damage. Those paths require lifecycle and
security tests and must not be reused as the Wayland desktop path.

## Counterevidence and limitations

- `GetImage`, redirected pixmaps, and root capture have visibility, occlusion,
  cursor, performance, and lifecycle constraints that remain to be measured.
- XWayland behavior can differ among compositors and runtime configurations.
- XSECURITY deployment is not evidence that ordinary desktop clients are
  isolated in practice.

## Architecture impact

- A future capture goal must separate native Xorg, XWayland, and portal rows.
- The active X11 UI backend still treats broad observation and input injection
  authority as a security concern.
- Record server vendor, version, extensions, WM, compositor, and authorization
  context for every relevant X11 experiment.
