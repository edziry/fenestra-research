# Windows initial capability map

Status: active
Workstreams: WS-03, WS-05, WS-06, WS-08, WS-09
Questions: RQ-0011, RQ-0012, RQ-0016, RQ-0019, RQ-0021, RQ-0022,
RQ-0025, RQ-0027, RQ-0028, RQ-0030, RQ-0034, RQ-0045, RQ-0051
Last updated: 2026-08-07

This map is based on Microsoft documentation in SRC-0005 to SRC-0044. It is an
architecture hypothesis and experiment plan, not a Windows support commitment.

ADR-0001 keeps owned-resource export active and defers native capture, audio,
and encoding to a future external ecosystem goal. Their source-backed sections
remain below as historical evidence but do not feed the initial core verdict.

## Candidate subsystem map

| Capability or subsystem | Candidate Windows family | Evidence | Status |
| --- | --- | --- | --- |
| Window, event loop, focus, activation | Win32 HWND and thread message queue | SRC-0005 | documented candidate |
| DPI and coordinate conversion | Process and thread DPI contexts plus WM_DPICHANGED | SRC-0006 to SRC-0008 | documented candidate |
| Transparent and special windows | Layered windows, extended styles, explicit hit testing | SRC-0009 to SRC-0011 | experiment required |
| Capture exclusion hint | Window display affinity | SRC-0012 | conditional and non-DRM |
| Surface composition | DirectComposition visual target and commits | SRC-0013, SRC-0014 | documented candidate |
| Presentation | DXGI composition or HWND swapchains and flip model | SRC-0015 to SRC-0017 | experiment required |
| Native 2D and text alternative | Direct2D and DirectWrite interop | SRC-0018, SRC-0019 | comparison candidate |
| Pointer input | WM_POINTER family | SRC-0020 | integration required |
| Physical device input | Raw Input | SRC-0021 | optional and application-coordinated |
| Editing and IME | TSF text store | SRC-0022 to SRC-0024 | high-risk required integration |
| Accessibility | UI Automation provider tree | SRC-0025, SRC-0026 | high-risk required integration |
| Notifications | App notifications plus identity model | SRC-0027, SRC-0028 | optional adapter |
| Window and monitor capture | Windows.Graphics.Capture | SRC-0029 to SRC-0031 | deferred external ecosystem evidence |
| Per-output desktop capture | Desktop Duplication | SRC-0032, SRC-0033 | deferred external ecosystem evidence |
| System and process audio | WASAPI loopback | SRC-0034, SRC-0035 | deferred external ecosystem evidence |
| GPU sharing | NT shared handles plus keyed mutex or fence | SRC-0036 to SRC-0039 | experiment required |
| Hardware encoding | Media Foundation or D3D12 Video Encode | SRC-0040 to SRC-0044 | deferred external ecosystem evidence |

## Architectural distinctions

### Message loop and reentrancy

Windows has per-GUI-thread message queues, queued and directly sent messages, and
documented cross-thread deadlock hazards. Fenestra cannot treat the platform loop
as an ordinary asynchronous stream. The Windows backend needs explicit rules for
thread affinity, nested callbacks, synchronous sends, task wakeups, and shutdown.

Evidence: SRC-0005.

### Transparency is not click-through

Layered alpha, transparent painting order, hit-test continuation, activation,
focus, topmost order, taskbar behavior, and capture affinity have different APIs
and constraints. In particular, documented transparent styles and
`HTTRANSPARENT` do not establish universal cross-process region click-through.

Evidence: SRC-0009 to SRC-0012.

Required experiment:

- Compare layered windows with DirectComposition-backed transparent windows.
- Test per-pixel and explicit-region behavior separately.
- Test same-process and cross-process targets.
- Change click-through dynamically while preserving accessible interactive
  regions.
- Record focus, activation, pointer, touch, pen, ordering, event routing, and
  pointer-capture behavior.

### Composition and incremental present

DirectComposition can host a visual tree for an HWND, while DXGI composition
swapchains and `Present1` expose composition and dirty-region paths. This does not
prove that Fenestra's scene damage maps profitably to platform dirty rectangles;
rotating buffers, renderer behavior, and DWM composition require measurement.

Evidence: SRC-0013 to SRC-0018.

### Candidate custom text route uses TSF and UI Automation

In the recorded candidate route, TSF supplies the editable text-service contract
and UI Automation supplies semantic accessibility. Neither replaces the other.
A custom-drawn editable control following this route needs stable text storage
and range conversion, selection, geometry, locks, semantic text ranges,
reentrant callbacks, and HWND-hosted provider behavior. The source set does not
yet eliminate compatibility or hosted native-control alternatives.

Evidence: SRC-0022 to SRC-0026.

This makes EXP-0005 a Windows architecture gate rather than a polish task.

### Deferred external ecosystem evidence: capture families

Windows.Graphics.Capture supplies window or monitor capture through D3D11 frame
surfaces and a session model. Desktop Duplication supplies per-output desktop
frames with move, dirty, and cursor metadata. Neither is direct evidence for
exporting a Fenestra-owned render target.

Evidence: SRC-0029 to SRC-0033. These facts are retained for a future capture
goal and do not define a core Fenestra implementation.

Required result rows:

- Direct export of a Fenestra offscreen target.
- Export or bounded copy from a safely shareable Fenestra presented target.

Deferred future-goal rows:

- Platform capture of a Fenestra window.
- Third-party window capture.
- Monitor capture through WGC.
- Output duplication through DDA.
- Region post-crop and any OS-selected-region capability.

### Shared texture is not shared ownership

Windows exposes shareable D3D resources and synchronization mechanisms. A shared
handle alone does not define ownership, access rights, adapter compatibility,
acquire and release order, or compatibility with a synthetic external consumer.
Cross-adapter resource behavior remains a core export measurement question;
encoder acceptance remains deferred downstream evidence.

Evidence: SRC-0036 to SRC-0039.

### Deferred external ecosystem evidence: encoding

Media Foundation distinguishes hardware and asynchronous transforms and can
receive a DXGI device manager. D3D12 Video Encode requires querying the complete
configuration. A future external media integration cannot infer an encoder path
from codec name or GPU model alone.

Evidence: SRC-0040 to SRC-0044.

## Initial Windows architecture hypothesis

The first probe should compare, not assume:

1. A winit-based HWND shell with direct windows-rs escape hatches versus a direct
   focused Win32 backend.
2. A D3D11 and DXGI presentation and interop spine versus wgpu's D3D12 backend
   and a mature native renderer path.
3. DirectComposition-backed transparent composition versus layered-window
   presentation.
4. A Fenestra text engine connected to TSF and UIA versus deeper DirectWrite
   layout reuse.
5. D3D resource export to a bounded synthetic consumer, comparing direct
   sharing, same-adapter copies, cross-adapter behavior, synchronization, and a
   CPU or shared-memory fallback.

D3D11 is a useful export-interoperability baseline because Windows exposes
shareable D3D11 resources and synchronization primitives. That is an inference
to test against D3D12 or wgpu paths, not a renderer decision. WGC, Media
Foundation, DDA, and D3D12 Video Encode remain deferred comparison evidence.

## Minimum-version question

Windows 10 version 2004, build 19041 remains an API-availability investigation
floor because several optional capabilities cluster at or before that
generation. It is not the proposed product baseline: general Windows 10 support
ended before this study, while current Windows 11 releases have distinct and
changing servicing windows.

As of 2026-08-07, the proposed reference set is Windows 11 25H2 as the primary
broad servicing lane, Windows 11 24H2 as a near-term compatibility row, and
Windows 11 26H1 only where its new-device hardware scope is relevant. Exact
edition, build, update, packaging, and hardware are pinned per run.

Evidence: SRC-0105 and FND-0016.

The product minimum stays open until:

- Exact required-scenario fixtures and environment rows are ratified.
- Exact API minimums are verified in source records.
- Servicing policy and user needs are compared.
- Packaged and unpackaged modes are tested.
- The hardware and driver matrix is affordable.
- Target users and any LTSC or ESU requirement are understood.

## Priority experiments

1. EXP-0001 Windows surface, DPI, transparency, hit testing, frame pacing, and
   recovery run.
2. EXP-0005 TSF, UIA, and global-shortcut capability with Narrator and
   automation clients.
3. DirectComposition versus layered-window transparency and click-through probe.
4. EXP-0002 D3D resource export with a complete copy and synchronization ledger.
5. Notification identity and activation across packaged, sparse-identity, and
   fully unpackaged modes.
6. Device loss, resize, adapter change, session lock, RDP, and permission
   revocation fault matrix.

Deferred experiments for a future external ecosystem goal:

- EXP-0003 WGC and DDA source-class matrix.
- EXP-0004 WGC to color conversion to hardware MFT, WASAPI clock drift, and
  media backpressure.

## Open questions

- Can winit expose enough lifecycle and window control without a parallel Win32
  abstraction leaking through most APIs?
- Which transparent presentation path preserves alpha, resize behavior, latency,
  and owned-resource export behavior?
- What cross-process click-through behavior is reliable and supportable?
- Can wgpu expose the required D3D share and synchronization paths without
  unstable internal coupling?
- Which DirectWrite responsibilities should be reused if the cross-platform text
  engine remains authoritative?
- Which Windows identity modes are worth supporting for notifications?

Deferred questions for a future external ecosystem goal:

- Which identity modes are required for native capture capabilities?
- What bounded software and copy fallbacks are acceptable for capture and
  encoding?
