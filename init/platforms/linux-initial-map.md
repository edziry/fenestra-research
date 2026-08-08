# Linux desktop initial capability map

Status: active
Workstreams: WS-03, WS-05, WS-07, WS-08, WS-09
Questions: RQ-0011, RQ-0012, RQ-0016, RQ-0019, RQ-0023 to RQ-0035,
RQ-0044 to RQ-0049
Last updated: 2026-08-07

This map is based on official project documentation in SRC-0045 to SRC-0104.
It distinguishes documented contracts, architectural inference, and proposed
experiments. It is not a Linux support commitment.

## Evidence labels

- `documented`: stated by a cited protocol or maintained official project page.
- `inference`: an architecture consequence derived from documented contracts.
- `proposed`: a candidate policy, fallback, or experiment that is not yet a
  decision.
- `observed`: reserved for reproducible experiment output. This map contains no
  observed claims yet.

## Backend capability map

| Fenestra responsibility | Native Wayland | Native X11 | XWayland | Evidence state |
| --- | --- | --- | --- | --- |
| Conventional window | `xdg_toplevel` or `xdg_popup` | Core window plus ICCCM and EWMH | X11 request translated by compositor XWM | documented candidates |
| Visual alpha | Premultiplied alpha surface and correct opaque region | ARGB visual plus Render and an active compositor | X11 alpha translated into Wayland composition | documented mechanism; experiment required |
| Pointer and touch pass-through | Empty or reduced `wl_surface` input region | SHAPE or XFixes input region | X11 region subject to XWayland translation | documented mechanism; experiment required |
| Keyboard non-interactivity | Surface role and compositor policy; layer-shell has an explicit mode | Focus hints, window type, and WM policy | Translation through XWM | capability-specific; experiment required |
| Desktop overlay | Optional `wlr-layer-shell` | EWMH window types or override-redirect | No assumed parity with native Xorg | compositor-specific or WM-specific |
| Absolute placement | Not available to ordinary `xdg-shell` clients | Coordinates subject to WM management | Not reliable as native desktop coordinates | documented distinction |
| Always-on-top request | No portable `xdg-shell` request | `_NET_WM_STATE_ABOVE` request to WM | Subject to compositor translation | documented distinction |
| Frame pacing | `wl_surface.frame` callback | Present completion and idle events | X11 events translated through XWayland | documented candidates |
| Presentation measurement | `presentation-time` when advertised | Present timing when supported | Depends on XWayland and compositor path | runtime-negotiated |
| GPU buffer path | `linux-dmabuf` plus optional explicit sync | DRI3 plus Present | DRI3 import followed by XWayland composition | runtime-negotiated; experiment required |
| Desktop capture | ScreenCast portal plus PipeWire | Root pixmap with MIT-SHM, Damage, and cursor metadata | Portal for the real desktop | documented candidate paths |
| Individual window capture | Portal-selected source; direct protocols are staging | Composite named pixmap plus Damage | X11 windows only through X11 path | source-specific; experiment required |
| Text input and IME | `text-input-v3` when advertised | XIM input context | XIM through XWayland | environment-specific |
| Accessibility | AT-SPI provider tree | AT-SPI provider tree | AT-SPI provider tree | required integration |
| Notifications | Portal or desktop notification server | Portal or desktop notification server | Same desktop services | capability-negotiated |
| Global shortcuts | Portal where implemented | X11 grabs or portal, subject to policy | Do not assume native Xorg grab behavior | permission and environment dependent |
| Audio graph | PipeWire nodes selected under session-manager policy | PipeWire nodes selected under session-manager policy | Same host media graph | permission and policy dependent |

## Required backend separation

Evidence state: documented foundation, architecture inference.

Wayland, native X11, and XWayland require separate backend records:

- Wayland clients discover globals and versions through `wl_registry`, then use
  compositor-owned protocols and object lifetimes.
- Native X11 clients communicate with an X server and use ICCCM, EWMH, and X
  extensions under window-manager policy.
- XWayland is an X server that is also a Wayland client. In rootless mode the
  compositor contains the X window manager and translates X window state into
  its Wayland scene.

The inference is that a shared Fenestra window contract may normalize only
common lifecycle and input concepts. It must preserve backend capability queries
and semantic differences. `$DISPLAY` alone is not sufficient evidence of native
Xorg; experiments must record the server vendor, release, and explicit XWayland
detection.

Evidence: SRC-0045, SRC-0046, SRC-0048, SRC-0059, SRC-0078 to SRC-0080,
SRC-0091, SRC-0092.

## Wayland surface and scheduling contract

Evidence state: documented.

- Globals and interface versions are discovered at runtime. A client binds only
  advertised interfaces and no higher version than both sides support.
- `wl_surface` accumulates pending state and applies it atomically on `commit`.
- `damage_buffer` is a compositor damage hint in buffer coordinates. It does not
  replace Fenestra's logical, layout, scene, or semantic invalidation.
- A frame callback throttles redrawing. It is not a precise presentation clock.
- Presentation feedback can report presentation or discard, refresh estimates,
  the presentation clock, and flags such as VSync or zero-copy.
- An opaque region is an optimization and must not cover pixels with alpha.
- A surface input region affects pointer and touch targeting. Keyboard focus and
  activation remain separate capabilities.
- Wayland core SHM includes premultiplied ARGB8888 and XRGB8888 support.

Evidence: SRC-0045, SRC-0046, SRC-0052.

Proposed experiment consequence: EXP-0001 should correlate Fenestra invalidation,
frame callbacks, presentation feedback, discarded frames, and actual buffer
reuse rather than treating a callback as proof of presentation.

## Conventional windows, overlays, and click-through

Evidence state: documented contracts plus proposed support policy.

An `xdg-shell` first map follows the documented configure handshake:

1. Assign an `xdg_toplevel` or `xdg_popup` role.
2. Commit the initial surface without a buffer.
3. Receive `configure` events.
4. Acknowledge the applicable serial.
5. Attach and commit the first buffer.

`xdg-shell` does not provide arbitrary global positioning, a portable desktop
overlay layer, or a portable always-on-top request.

`wlr-layer-shell` documents background, bottom, top, and overlay layers plus
anchors, margins, exclusive zones, and keyboard interactivity. It is not part of
wayland-protocols and must therefore be an optional, runtime-discovered backend
capability. A proposed click-through overlay combines:

- An advertised layer-shell role.
- An empty or reduced Wayland input region.
- `keyboard_interactivity = none` where the role supports it.

That combination is a hypothesis until tested across named compositors. The
`xdg_toplevel` fallback is not semantically equivalent and must report degraded
or unavailable overlay behavior honestly.

Evidence: SRC-0045, SRC-0047 to SRC-0049.

## Fractional scale

Evidence state: documented mechanism, experiment required.

`fractional-scale-v1` reports preferred scale in units of 1/120. Together with
`viewporter`, a candidate path keeps integer `buffer_scale`, allocates a suitably
sized buffer, and declares the logical destination size through a viewport. Both
interfaces must be advertised. Integer scaling is the proposed fallback.

Required measurements include rounding, toplevel and subsurface agreement,
popup placement, transitions between outputs, buffer churn, pointer coordinates,
text sharpness, and damage conversion.

Evidence: SRC-0050, SRC-0051.

## DMA-BUF, presentation, and synchronization

Evidence state: documented contracts plus architecture inference.

- DMA-BUF import negotiates formats and modifiers. Version 4 feedback objects
  provide preference tranches, including a scanout preference.
- A scanout tranche is not a guarantee of direct scanout.
- Import success does not prove the absence of compositor, GPU, cross-adapter,
  color-conversion, or encoder copies.
- `create` permits recoverable import failure; `create_immed` can make a failure
  fatal to the protocol connection.
- Syncobj associates acquire and release points from DRM timelines with a
  surface commit.
- When explicit synchronization owns reuse, `wl_buffer.release` alone is not a
  sufficient reuse signal.
- The older sync-file protocol is superseded by syncobj.

The proposed fallback is a correct SHM path. Manual explicit synchronization
must not duplicate synchronization already owned by EGL or Vulkan WSI.

Evidence: SRC-0045, SRC-0052 to SRC-0055.

## Wayland desktop capture

Evidence state: documented contracts plus proposed baseline.

The proposed portable baseline for desktop-managed Wayland capture is:

1. `CreateSession`.
2. `SelectSources` using advertised source and cursor modes.
3. `Start`, normally with a user-facing selection and consent flow.
4. `OpenPipeWireRemote` and connect only to the exposed stream nodes.

The portal can advertise monitor, window, and virtual sources plus hidden,
embedded, or metadata cursor modes. Restore tokens are revocable and single-use.
With ScreenCast interface version 6, consumers should prefer the PipeWire serial
over a reusable node ID when targeting a stream.

This path does not establish:

- Programmatic selection without user consent.
- System-audio capture as part of ScreenCast.
- Direct capture of a Fenestra-owned render target.
- Identical behavior across portal backends and desktops.

The staging image-capture protocols remain experimental candidates. For a
Fenestra-owned surface, the proposed primary experiment is to tee the renderer
output before compositor submission, independently of desktop capture.

Evidence: SRC-0057, SRC-0058, SRC-0060 to SRC-0064.

## PipeWire transport, audio, and backpressure

Evidence state: documented contracts plus proposed queue policy.

- A consuming stream dequeues buffers and returns them for reuse by queueing
  them back to the stream.
- With real-time processing enabled, the process callback must not block, do
  file I/O, or call APIs that are not explicitly real-time safe.
- Memory and metadata are negotiated. MemPtr, MemFd, DMA-BUF, and synchronization
  metadata require different ownership and mapping behavior.
- Mapping buffers does not make an arbitrary tiled or compressed DMA-BUF a cheap
  linear CPU image.
- Useful video metadata includes header, crop, damage, cursor, transform, and
  synchronization timelines.
- PipeWire carries a media graph; the session manager owns selection and linking
  policy. Audio monitor-node visibility depends on policy and permissions.

Proposed backpressure policy for EXP-0004:

- Hand work from the process callback to a bounded queue.
- Return PipeWire buffers as soon as downstream ownership permits.
- Prefer replacing obsolete video frames for an interactive stream over growing
  an unbounded queue.
- Record discontinuities and request a keyframe when the encoder contract
  requires recovery.
- Correlate graph timestamps and clocks rather than arrival time at the UI
  thread.

Evidence: SRC-0067 to SRC-0077.

## Native X11 windowing and capture

Evidence state: documented mechanisms, experiment required.

ICCCM and EWMH define client and window-manager conventions. Window types,
`_NET_WM_STATE_ABOVE`, struts, and activation are requests; the window manager
keeps final policy. Override-redirect avoids normal management but loses normal
desktop integration.

Candidate mechanisms are:

- Premultiplied ARGB visual plus an active compositing manager for alpha.
- SHAPE or XFixes input regions for pointer click-through.
- Root pixmap plus MIT-SHM and Damage for an Xorg desktop source, with cursor
  state obtained separately through XFixes.
- Composite redirection, `NameWindowPixmap`, and Damage for an individual X11
  window. The named pixmap lifecycle must follow remap and resize.
- DRI3 and Present for file-descriptor buffers, modifiers, fences, and
  presentation events where the negotiated extension versions support them.

Damage reports changed regions, not pixels. Core `GetImage` is not a universal
capture fallback: window visibility, obscured regions, cursor inclusion, and
cost must be validated.

An ordinary trusted X11 connection can have broad visibility and input power
over other X clients. Capture and injection therefore require explicit security
classification rather than inheriting the Wayland permission model.

Evidence: SRC-0078 to SRC-0090.

## XWayland boundary

Evidence state: documented architecture plus experiment required.

XWayland is not native Xorg. In rootless mode, the Wayland compositor integrates
individual X windows and contains the X window manager. X clients in the same
XWayland instance may interact through their X server, while native Wayland
clients remain outside that X resource space.

Consequences:

- Capturing an XWayland root or named X pixmap does not capture native Wayland
  surfaces or establish complete-desktop capture.
- X11 global coordinates, stacking, struts, override-redirect, and scaling are
  translated into compositor policy and require separate observations.
- `xwayland-shell-v1` is for compositor-to-XWayland integration; a normal
  Fenestra application must not treat it as an application overlay API.

Evidence: SRC-0059, SRC-0091, SRC-0092.

## Text input and accessibility

Evidence state: documented contracts, integration experiment required.

Wayland `text-input-v3` is seat-scoped and follows keyboard focus. Its state
includes surrounding UTF-8 text, selection, content purpose and hints, and cursor
geometry. Preedit, commit, and deletion updates form an atomic batch at `done`.
The protocol remains unstable and may not be advertised by every compositor or
input-method environment.

Native X11 uses XIM input methods and input contexts with locale, focus, event
filtering, preedit style, and UTF-8 lookup. X keyboard mapping and compose support
do not replace full IME behavior.

Both backends need an AT-SPI semantic provider. The provider must expose stable
objects, roles, names, states, relations, actions, component geometry, editable
text, character-offset ranges, caret and selection state, cache updates, and
incremental events. Password contents must not be exposed.

An internal text contract must reconcile Wayland surrounding-text byte offsets
with AT-SPI character offsets and Fenestra grapheme-aware editing. This is an
architecture gate for EXP-0005, not a post-rendering adapter.

Evidence: SRC-0056, SRC-0093 to SRC-0102.

## Notifications

Evidence state: documented alternatives plus proposed common adapter.

The portal and `org.freedesktop.Notifications` expose overlapping but non-identical
capabilities. Actions, buttons, markup, persistence, sounds, activation tokens,
and process reactivation depend on the selected service and advertised
capabilities. Reusing a notification ID can update an existing notification in
the direct desktop specification.

The proposed Fenestra API is semantic and capability-based, with the portal as a
sandbox-aware candidate and the direct D-Bus service as an alternate backend.
No persistence or activation guarantee is made before environment tests.

Evidence: SRC-0066, SRC-0103, SRC-0104.

## Initial Linux architecture hypothesis

The first probes should compare, not assume:

1. A Wayland backend centered on `xdg-shell`, runtime registry negotiation, SHM
   fallback, and optional layer-shell, fractional scale, presentation, DMA-BUF,
   and explicit synchronization capabilities.
2. A native X11 backend with explicit ICCCM, EWMH, extension discovery, and a
   separate security posture.
3. XWayland as a test environment and translation boundary, never as a synonym
   for native Xorg or a fallback for native Wayland desktop capture.
4. Portal plus PipeWire capture against direct owned-surface export and native
   X11 capture, preserving separate source classes.
5. Wayland text-input, X11 XIM, and AT-SPI against one authoritative Fenestra
   text and semantic model.

These are research hypotheses. Dependency and backend decisions remain open.

## Required experiment environment record

- Distro, kernel, architecture, libc, package or sandbox, and session type.
- Desktop, compositor, portal frontend and backend, and exact versions.
- GPU, driver, Mesa, render node, Vulkan or EGL path, and hybrid-GPU state.
- All advertised Wayland globals and bound versions.
- Outputs, transforms, integer or fractional scale, refresh, and hotplug events.
- Buffer format, modifier, feedback tranche, synchronization mode, and pool size.
- Presentation clock, flags, discarded frames, and observed copy behavior.
- ScreenCast source and cursor modes, source type, mapping ID, and PipeWire
  serial.
- PipeWire, SPA, and WirePlumber versions; format, memory type, metadata, graph
  rate, quantum, latency, and target identity.
- Audio node, monitor source, sample layout, graph clock, and measured A/V skew.
- For X11: vendor, release, native Xorg or XWayland, WM, compositor, and extension
  versions for Render, Composite, Damage, XFixes, SHAPE, MIT-SHM, RandR, XI2,
  Present, and DRI3.
- Locale, IME, `XMODIFIERS`, AT-SPI runtime, assistive technology, notification
  server, and advertised notification capabilities.

## Priority experiments

1. Inventory protocols on representative GNOME, KDE, wlroots, and Weston
   environments.
2. Transparent and click-through windows, then layer-shell overlays and honest
   `xdg-shell` fallback behavior.
3. Fractional scales of 125, 150, and 175 percent plus output transitions.
4. SHM versus DMA-BUF, modifier, syncobj, buffer reuse, and multi-GPU behavior.
5. Frame callback versus presentation feedback latency and observed copy ledger.
6. Portal capture by source class, cursor mode, consent, restore, revocation,
   backend, and sandbox.
7. PipeWire MemFd and DMA-BUF handling, metadata, starvation, reconnection, and
   bounded backpressure.
8. Audio-node authorization and selection, clock correlation, and A/V drift.
9. Direct export of owned Fenestra surfaces versus compositor recapture.
10. Native Xorg and XWayland overlay, input, capture, coordinate, and security
    comparison.
11. Wayland IME and X11 XIM with IBus, Fcitx, complex scripts, compose, dead
    keys, candidate placement, and password fields.
12. AT-SPI behavior with Orca and Accerciser, including virtualization and bus
    restart.
13. Portal and direct notifications, capability degradation, and activation
    after process exit.
14. Screen lock, compositor or portal restart, permission revocation, Flatpak,
    and hostile-client tests.

## Open questions

- Which Wayland globals and versions form the minimum conventional-window tier?
- Which named compositors justify an optional layer-shell support tier?
- Can winit expose the required registry, lifecycle, and surface controls without
  a parallel native backend leaking through the public API?
- Which wgpu or native path exposes DMA-BUF formats, modifiers, import, export,
  and synchronization without unstable internal coupling?
- What is the bounded SHM and CPU-copy fallback for every required GPU path?
- Which portal and PipeWire versions are affordable to support and test?
- Is system or per-application audio a required Linux capability, and through
  which permission and policy path?
- Which X11 capabilities remain supported when the server is XWayland?
- Which text index model can serve UTF-8 storage, grapheme editing, Wayland IME,
  XIM, and AT-SPI without torn state or ambiguous conversion?
- Which notification behaviors are core, optional, degraded, or unavailable per
  package and desktop environment?
