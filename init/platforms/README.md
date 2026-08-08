# Platform research

Platform research must describe capabilities, not merely list APIs. Windows,
Wayland, native X11, and XWayland have separate behavior and security models.
Linux desktop, portal, compositor, packaging, and driver differences remain
visible in every support claim.

## Capability taxonomy

Record three orthogonal axes instead of combining them into one support label:

- Commitment: `core`, `optional`, `experimental`, or `unsupported`.
- Availability: `portable`, `platform-specific`, `compositor-specific`, or
  `permission-gated`.
- Observed result: `full`, `partial`, `degraded`, `unavailable`, or `unknown`.

An `unknown` result cannot be converted to supported or unsupported without
evidence.

## Required capability record

Each capability records:

- Concrete API or protocol family.
- Exact execution context and version validated.
- Minimum OS, protocol, compositor, portal, desktop, or package requirement.
- Runtime discovery method.
- Permission, consent, application identity, and sandbox requirements.
- Commitment, availability, and observed-result axes.
- Evidence state: `documented`, `measured`, or `inferred`.
- Confidence and last validation date.
- Thread, apartment, event-loop, and callback restrictions.
- Fallback and user-visible degradation.
- Known semantic difference from other backends.
- Direct evidence links and reproducible tests for environments that passed or
  failed it.
- Maintenance and estimated implementation cost.

## Required matrices

### Environment

- Supported Windows versions and exact build boundaries, packaged and
  unpackaged identity, elevated and unelevated integrity levels, local and RDP
  sessions, locked and secure desktops, and relevant DWM and driver-model state.
- Wayland on representative GNOME, KDE, and wlroots environments.
- Native X11 with representative window managers and compositors.
- XWayland as a separate compatibility environment for scaling, input, global
  coordinates, composition, resource export, and security.
- Native Linux host and sandboxed packaging where claimed.
- Integrated, discrete, hybrid, and cross-adapter GPU configurations.
- Mesa and proprietary driver families where claimed.
- Mixed DPI, scale, refresh, orientation, HDR, hotplug, remote, virtual, and
  headless sessions where claimed.

### Windows and surfaces

- Normal, modal, popup, transparent, topmost, tool, no-activate, and click-through
  behavior.
- Decoration, blur, shadow, taskbar, workspace, monitor, DPI, and activation.
- Visual transparency, input regions, focus, ordering, and accessibility as
  independent capabilities.

### Input and semantics

- Physical and logical keys, keyboard layouts, dead and compose keys, IME,
  high-rate pointer, touch, pen, gestures, pointer capture, multiple seats,
  clipboard, drag-and-drop, and global shortcuts.
- Windows TSF and IME, Wayland text-input with IBus or Fcitx, and X11 XIM and XKB
  for preedit, commit, reconversion, candidate UI, repeat, layout changes, and
  focus transitions.
- Accessibility roles, names, states, actions, relations, text ranges, caret,
  selection, live regions, focus, virtualization, and event coalescing.

### System integration

- Notifications, actions, activation after process exit, application identity,
  menus, status items, dialogs, file associations, startup, packaging, and
  sandbox interaction.
- Owned offscreen and presentable-resource export, descriptor rights,
  synchronization, cancellation, and device or consumer loss.

Native capture, audio, encoding, and transport platform matrices are retained
as deferred evidence and require a future external ecosystem goal.

## Early platform spikes

1. Transparent and click-through behavior as separate visual, input, focus,
   activation, ordering, and accessibility tests.
2. Overlay placement and capability discovery on supported Wayland compositors,
   with X11 and Windows comparisons.
3. IME and accessibility providers for a custom-drawn editable control,
   verified end to end with Narrator and Orca as well as platform inspectors.
   Cover caret, selection, live regions, dynamic mutation, virtualization, focus,
   candidate UI, reconversion, and reentrancy.
4. DPI, scale, monitor hotplug, resize, suspend, and device-loss recovery.
5. Safe owned-surface export to a synthetic local consumer with a bounded copy
   fallback.
6. Notification activation and identity across packaging models.

## Artifact categories

- Support policy and global capability matrix.
- Windows, Wayland, native X11, and XWayland API maps.
- Windowing, transparency, overlay, and input-region findings.
- Input, text, IME, global-shortcut, and accessibility matrices.
- Owned-surface export capability matrix linked to WS-08 evidence.
- Notification capability matrix.
- Security, permission, identity, and packaging findings.
- Desktop, compositor, hardware, driver, and CI test matrix.
- Platform risks, open questions, experiments, and decisions.

No capability is marked supported until its record identifies a concrete path,
minimum environment, detection, permission behavior, fallback, semantic limits,
and reproducible evidence. Deferred capture and audio records cannot establish
or block core support.
