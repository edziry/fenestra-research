# Linux desktop official source catalog

Status: complete
Source tier: official specifications and maintained project documentation
Publishers: freedesktop.org projects, Wayland, X.Org, PipeWire, WirePlumber,
wlroots, and GNOME
Accessed: 2026-08-07

Each row is an independent source record. The versions below are research
snapshots, not Fenestra support commitments. Protocol availability and bound
versions must be discovered and recorded at runtime.

Snapshot context: Wayland 1.26.0, wayland-protocols 1.49, xorgproto 2025.1,
xdg-desktop-portal 1.22.1, and PipeWire documentation 1.6.8. Links to `main`,
`master`, or generated current documentation can advance after the access date.

## Verified revision anchors

| Project | Exact revision verified on 2026-08-07 | Source IDs covered |
| --- | --- | --- |
| Wayland | [`ed0b9f17118653df9867b109fb521c59f09069ab`](https://gitlab.freedesktop.org/wayland/wayland/-/commit/ed0b9f17118653df9867b109fb521c59f09069ab) | SRC-0045 |
| wayland-protocols | [`afb614d5fcbd02d261a6ae91920aa91cf3915a8a`](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/commit/afb614d5fcbd02d261a6ae91920aa91cf3915a8a) | SRC-0047, SRC-0048, SRC-0050 to SRC-0059 |
| wlr-protocols | [`bf4fc79abc359eea5a0edec0ac6d4a2b2955f82a`](https://gitlab.freedesktop.org/wlroots/wlr-protocols/-/commit/bf4fc79abc359eea5a0edec0ac6d4a2b2955f82a) | SRC-0049 |
| xdg-desktop-portal | [`1d20fadc304f6601452b5db65ed91197dba77041`](https://github.com/flatpak/xdg-desktop-portal/commit/1d20fadc304f6601452b5db65ed91197dba77041) (`1.22.1`, peeled commit) | SRC-0060 to SRC-0066 |
| PipeWire | [`b741e0c74f5436f0c925f7741140db0efd32cf4e`](https://gitlab.freedesktop.org/pipewire/pipewire/-/commit/b741e0c74f5436f0c925f7741140db0efd32cf4e) (`1.6.8`) | SRC-0067 to SRC-0075 |
| WirePlumber | [`a60f445f2217634b79a440c0920238c17741fad8`](https://gitlab.freedesktop.org/pipewire/wireplumber/-/commit/a60f445f2217634b79a440c0920238c17741fad8) | SRC-0076, SRC-0077 |
| xorgproto | [`fcb7e9a1a0b593a44740d83b0babddd331fea830`](https://gitlab.freedesktop.org/xorg/proto/xorgproto/-/commit/fcb7e9a1a0b593a44740d83b0babddd331fea830) | SRC-0078, SRC-0083 to SRC-0085, SRC-0087 to SRC-0089 |
| Xserver | [`5541a5c8befbb3975f69c1d7666a2ba76a57b682`](https://gitlab.freedesktop.org/xorg/xserver/-/commit/5541a5c8befbb3975f69c1d7666a2ba76a57b682) | SRC-0092 |
| at-spi2-core | [`234d2213ae4cb5c387050ce1afb8bf1c333f4af8`](https://gitlab.gnome.org/GNOME/at-spi2-core/-/commit/234d2213ae4cb5c387050ce1afb8bf1c333f4af8) | SRC-0094 to SRC-0102 |

## Wayland core, shells, presentation, and input

| ID | Area | Official source | Documented relevance |
| --- | --- | --- | --- |
| SRC-0045 | Wayland core | [Wayland core protocol XML](https://gitlab.freedesktop.org/wayland/wayland/-/blob/main/protocol/wayland.xml) | Registry discovery, surfaces, pending state, atomic commit, damage, frame callbacks, input regions, SHM formats, and buffer lifetime |
| SRC-0046 | Wayland model | [Wayland protocol model](https://wayland.freedesktop.org/docs/book/Protocol.html) | Object, request, event, global, version, and interface model |
| SRC-0047 | Protocol maturity | [wayland-protocols README](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/README.md) | Stable, staging, and unstable protocol maturity and compatibility policy |
| SRC-0048 | Desktop shell | [xdg-shell](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/stable/xdg-shell/xdg-shell.xml) | Toplevel and popup roles, configure handshake, window geometry, state, and client positioning limits |
| SRC-0049 | Desktop layers | [wlr-layer-shell v1](https://gitlab.freedesktop.org/wlroots/wlr-protocols/-/blob/master/unstable/wlr-layer-shell-unstable-v1.xml) | Compositor-specific background, bottom, top, and overlay layers, anchors, exclusive zones, and keyboard interactivity |
| SRC-0050 | Fractional scale | [fractional-scale-v1](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/staging/fractional-scale/fractional-scale-v1.xml) | Preferred fractional scale in units of 1/120 |
| SRC-0051 | Viewport | [viewporter](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/stable/viewporter/viewporter.xml) | Buffer source cropping and destination scaling for logical surface size |
| SRC-0052 | Presentation | [presentation-time](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/stable/presentation-time/presentation-time.xml) | Presented or discarded feedback, presentation clock, refresh estimate, and presentation flags |
| SRC-0053 | GPU buffers | [linux-dmabuf](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/stable/linux-dmabuf/linux-dmabuf-v1.xml) | DMA-BUF planes, formats, modifiers, feedback tranches, import failure, and scanout preference |
| SRC-0054 | Explicit synchronization | [linux-drm-syncobj](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/staging/linux-drm-syncobj/linux-drm-syncobj-v1.xml) | DRM timeline acquire and release points for surface buffers |
| SRC-0055 | Legacy synchronization | [linux explicit synchronization](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/unstable/linux-explicit-synchronization/linux-explicit-synchronization-unstable-v1.xml) | Superseded sync-file based acquire and release contract |
| SRC-0056 | Text input | [text-input-v3](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/unstable/text-input/text-input-unstable-v3.xml) | Seat-scoped IME state, UTF-8 surrounding text, preedit, commit, delete, cursor geometry, and atomic `done` batches |
| SRC-0057 | Capture source | [ext-image-capture-source-v1](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/staging/ext-image-capture-source/ext-image-capture-source-v1.xml) | Staging abstraction for compositor-provided image capture sources |
| SRC-0058 | Image copy capture | [ext-image-copy-capture-v1](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/staging/ext-image-copy-capture/ext-image-copy-capture-v1.xml) | Staging frame capture into client-provided buffers |
| SRC-0059 | XWayland integration | [xwayland-shell-v1](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/staging/xwayland-shell/xwayland-shell-v1.xml) | Private compositor-to-XWayland surface association, not a normal application protocol |

## XDG Desktop Portal

| ID | Area | Official source | Documented relevance |
| --- | --- | --- | --- |
| SRC-0060 | Screen capture | [ScreenCast portal](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.ScreenCast.html) | Session creation, source selection, user-facing start, cursor modes, restore tokens, stream properties, and restricted PipeWire remote |
| SRC-0061 | Async requests | [Portal requests](https://flatpak.github.io/xdg-desktop-portal/docs/requests.html) | Request handles, response signals, cancellation, and race-safe handle prediction |
| SRC-0062 | Parent windows | [Portal window identifiers](https://flatpak.github.io/xdg-desktop-portal/docs/window-identifiers.html) | X11 and Wayland parent-window identifiers for portal dialogs |
| SRC-0063 | Backend selection | [Portal configuration](https://flatpak.github.io/xdg-desktop-portal/docs/portals.conf.html) | Desktop-specific portal backend selection and preference order |
| SRC-0064 | Remote control | [RemoteDesktop portal](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.RemoteDesktop.html) | Permission-mediated remote desktop session and input capabilities |
| SRC-0065 | Global shortcuts | [GlobalShortcuts portal](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.GlobalShortcuts.html) | Session, shortcut binding, activation, and deactivation contract |
| SRC-0066 | Notifications | [Notification portal](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Notification.html) | Application-scoped notification IDs, actions, buttons, priorities, and activation tokens |

## PipeWire and WirePlumber

| ID | Area | Official source | Documented relevance |
| --- | --- | --- | --- |
| SRC-0067 | Stream lifecycle | [PipeWire streams](https://docs.pipewire.org/page_streams.html) | Stream creation, negotiation, buffer ownership, process callbacks, graph timing, and disconnect |
| SRC-0068 | Stream API | [PipeWire stream API](https://docs.pipewire.org/group__pw__stream.html) | Flags, events, dequeue and queue operations, controls, and timing functions |
| SRC-0069 | Buffer payloads | [SPA buffer API](https://docs.pipewire.org/group__spa__buffer.html) | Buffer data blocks, metadata, chunks, and memory types |
| SRC-0070 | GPU memory | [PipeWire 1.6.8 DMA-BUF source](https://gitlab.freedesktop.org/pipewire/pipewire/-/blob/1.6.8/doc/dox/internals/dma-buf.dox) | Modifier negotiation, import constraints, mapping cost, and DMA-BUF fallback considerations |
| SRC-0071 | Explicit synchronization | [SPA sync timeline metadata](https://docs.pipewire.org/structspa__meta__sync__timeline.html) | Acquire and release timeline points for explicit synchronization |
| SRC-0072 | Frame metadata | [SPA metadata definitions](https://docs.pipewire.org/meta_8h_source.html) | Header, crop, damage, cursor, transform, and synchronization metadata |
| SRC-0073 | Authorization | [PipeWire access control](https://docs.pipewire.org/page_access.html) | Client permissions, access modules, and restricted graph visibility |
| SRC-0074 | Object identity | [PipeWire keys](https://docs.pipewire.org/group__pw__keys.html) | Stable object targeting, media roles, classes, and stream properties |
| SRC-0075 | Policy ownership | [PipeWire session manager](https://docs.pipewire.org/page_session_manager.html) | Separation between media graph transport and policy or device management |
| SRC-0076 | Link policy | [WirePlumber linking policy](https://pipewire.pages.freedesktop.org/wireplumber/policies/linking.html) | Target selection, linking, permissions, and policy behavior |
| SRC-0077 | Monitor sources | [WirePlumber monitor-port settings](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/settings.html) | Configuration governing monitor-port exposure for audio capture |

## Native X11 and XWayland

| ID | Area | Official source | Documented relevance |
| --- | --- | --- | --- |
| SRC-0078 | X11 core | [X11 core protocol](https://gitlab.freedesktop.org/xorg/proto/xorgproto/-/blob/master/specs/xproto/x11protocol.xml) | Windows, events, properties, selections, input, and image requests |
| SRC-0079 | Window management | [ICCCM](https://www.x.org/releases/X11R7.7/doc/xorg-docs/icccm/icccm.html) | Client and window-manager conventions, selections, focus, and inter-client communication |
| SRC-0080 | Desktop window management | [EWMH 1.5](https://specifications.freedesktop.org/wm-spec/latest/) | Window types, states, stacking requests, work areas, and struts |
| SRC-0081 | Alpha rendering | [X Render](https://www.x.org/releases/X11R7.7/doc/renderproto/renderproto.txt) | Premultiplied alpha compositing and picture formats |
| SRC-0082 | Window regions | [SHAPE](https://www.x.org/releases/X11R7.7/doc/xextproto/shape.html) | Bounding, clip, and input shape regions |
| SRC-0083 | Regions and cursor | [XFixes](https://gitlab.freedesktop.org/xorg/proto/xorgproto/-/blob/master/fixesproto.txt) | Regions, window shape helpers, cursor image, and cursor notifications |
| SRC-0084 | Offscreen window storage | [Composite](https://gitlab.freedesktop.org/xorg/proto/xorgproto/-/blob/master/compositeproto.txt) | Window redirection and naming redirected window pixmaps |
| SRC-0085 | Change tracking | [Damage](https://gitlab.freedesktop.org/xorg/proto/xorgproto/-/blob/master/damageproto.txt) | Changed-region notification without pixel payload |
| SRC-0086 | Shared-memory images | [MIT-SHM](https://www.x.org/releases/X11R7.7/doc/xextproto/shm.html) | Shared-memory image transfer and capability discovery |
| SRC-0087 | Direct rendering | [DRI3](https://gitlab.freedesktop.org/xorg/proto/xorgproto/-/blob/master/dri3proto.txt) | Buffer import and export by file descriptor, modifiers, and fences |
| SRC-0088 | Presentation | [Present](https://gitlab.freedesktop.org/xorg/proto/xorgproto/-/blob/master/presentproto.txt) | Pixmap presentation, timing, completion, idle, and region semantics |
| SRC-0089 | Input | [XI2](https://gitlab.freedesktop.org/xorg/proto/xorgproto/-/blob/master/specs/XI2proto.txt) | Device hierarchy, raw and processed events, touch, and grabs |
| SRC-0090 | X11 security | [XSECURITY](https://www.x.org/releases/X11R7.7/doc/xextproto/security.html) | Trusted and untrusted authorization and resource-access restrictions |
| SRC-0091 | XWayland architecture | [X11 application support in Wayland](https://wayland.freedesktop.org/docs/book/Xwayland.html) | XWayland as an X server and Wayland client, rootless integration, XWM, and client isolation boundary |
| SRC-0092 | XWayland runtime | [Xwayland manual source](https://gitlab.freedesktop.org/xorg/xserver/-/blob/main/hw/xwayland/man/Xwayland.man) | Runtime modes, options, display setup, and rootless behavior |
| SRC-0093 | X11 IME | [XIM protocol](https://www.x.org/releases/X11R7.6/doc/libX11/specs/XIM/xim.html) | Input methods, input contexts, focus, preedit styles, filtering, and lookup |

## AT-SPI accessibility and notifications

| ID | Area | Official source | Documented relevance |
| --- | --- | --- | --- |
| SRC-0094 | Accessibility architecture | [AT-SPI architecture](https://gnome.pages.gitlab.gnome.org/at-spi2-core/devel-docs/architecture.html) | D-Bus accessibility bus, registry, applications, and object model |
| SRC-0095 | Accessibility interfaces | [AT-SPI XML interfaces](https://gnome.pages.gitlab.gnome.org/at-spi2-core/devel-docs/xml-interfaces.html) | Generated D-Bus interface documentation and normative XML relationship |
| SRC-0096 | Accessible objects | [AT-SPI Accessible](https://gnome.pages.gitlab.gnome.org/at-spi2-core/devel-docs/doc-org.a11y.atspi.Accessible.html) | Roles, names, states, relations, parents, children, and supported interfaces |
| SRC-0097 | Application root | [AT-SPI Application](https://gnome.pages.gitlab.gnome.org/at-spi2-core/devel-docs/doc-org.a11y.atspi.Application.html) | Application-level accessibility identity and toolkit metadata |
| SRC-0098 | Registration | [AT-SPI Socket](https://gnome.pages.gitlab.gnome.org/at-spi2-core/devel-docs/doc-org.a11y.atspi.Socket.html) | Embedding an application accessibility root in the desktop tree |
| SRC-0099 | Accessibility cache | [AT-SPI Cache](https://gnome.pages.gitlab.gnome.org/at-spi2-core/devel-docs/doc-org.a11y.atspi.Cache.html) | Cache population, removal, and object property snapshots |
| SRC-0100 | Accessibility registry | [AT-SPI Registry](https://gnome.pages.gitlab.gnome.org/at-spi2-core/devel-docs/doc-org.a11y.atspi.Registry.html) | Event registration and desktop accessibility tree access |
| SRC-0101 | Accessible text | [AT-SPI Text](https://gnome.pages.gitlab.gnome.org/at-spi2-core/devel-docs/doc-org.a11y.atspi.Text.html) | Character offsets, text ranges, selections, caret, boundaries, and geometry |
| SRC-0102 | Normative accessibility schema | [AT-SPI XML source tree](https://gitlab.gnome.org/GNOME/at-spi2-core/-/tree/main/xml) | Authoritative interface schemas behind generated documentation |
| SRC-0103 | Notification model | [Desktop Notifications specification](https://specifications.freedesktop.org/notification-spec/latest/) | Server discovery, capabilities, markup, icons, actions, persistence, and lifecycle |
| SRC-0104 | Notification protocol | [Desktop Notifications D-Bus protocol](https://specifications.freedesktop.org/notification-spec/latest/protocol.html) | Notify, CloseNotification, capabilities, actions, close reasons, and replacement IDs |

## Limitations

- Protocol text documents contracts, not availability in a particular desktop,
  compositor, portal backend, session manager, driver, sandbox, or package.
- Stable, staging, unstable, and project-specific protocols have different
  compatibility expectations. Their presence in a repository does not make them
  a portable baseline.
- X11 window-manager conventions are requests subject to window-manager policy.
- DMA-BUF, a shared file descriptor, or explicit synchronization support does
  not prove direct scanout, zero-copy processing, or encoder import.
- Current documentation does not replace tests for permission revocation,
  compositor restarts, screen lock, multi-GPU transfer, IME behavior, assistive
  technology, or notification activation.
- The generated PipeWire 1.6 DMA-BUF page returned HTTP 404 on the access date,
  so SRC-0070 anchors the corresponding source document at the verified 1.6.8
  revision instead of preserving a broken generated-documentation link.
