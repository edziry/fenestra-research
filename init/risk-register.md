# Initial risk register

These risks are hypotheses at the start of research. Probability and impact are
provisional until evidence is recorded.

Security and privacy risks are expanded into assets, trust boundaries, abuse
cases, and verification work in
[security/threat-model.md](security/threat-model.md).

Status values are `open`, `mitigating`, `accepted`, `closed`, or `realized`.

| ID | Track | Risk | Probability | Impact | Owner | Trigger or indicator | Initial mitigation | Residual risk | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RSK-0001 | WS-00/02 | CSS and HTML familiarity expands into browser compatibility work | high | critical | unassigned | Required behavior is justified only by browser parity | Define adopted, adapted, and rejected semantics before implementation | unknown | open |
| RSK-0002 | WS-07 | Wayland cannot provide portable overlay, global-position, or silent capture behavior required by a use case | high | critical | unassigned | A P0 scenario requires an unavailable portable protocol | Separate commitment, availability, and observed-result axes | unknown | open |
| RSK-0003 | WS-06/07 | Visual transparency, click-through input, focus, activation, ordering, and accessibility cannot share one portable abstraction | high | high | unassigned | One abstraction requires hidden backend emulation or semantic drift | Model separate capabilities and spike each backend early | unknown | open |
| RSK-0004 | WS-03 | Custom-drawn controls provide incomplete accessibility | medium | critical | unassigned | A ratified widget or text pattern fails end-to-end assistive-technology tests | Design a stable semantic tree and prototype providers before UI breadth | unknown | open |
| RSK-0005 | WS-03 | Text shaping, fallback, editing, and IME behavior dominate framework complexity | high | high | unassigned | Required scripts, range conversions, or IME flows cannot share a coherent model | Reuse mature text components and run editable-text spikes early | unknown | open |
| RSK-0006 | WS-02/04 | Layout dependencies or a custom layout implementation cannot satisfy the selected style contract incrementally | medium | high | unassigned | Conformance or invalidation tests require architectural exceptions | Ratify the style subset, conformance cases, and mutation tests before selection | unknown | open |
| RSK-0007 | WS-05/08 | Renderer and capture or encoder APIs require incompatible resources or costly copies | medium | critical | unassigned | Copy ledger exceeds a ratified source or latency gate | Test shared resources before closing the GPU decision and retain bounded fallbacks | unknown | open |
| RSK-0008 | WS-07/10 | Linux compositor, portal, desktop, packaging, and driver fragmentation makes support cost unbounded | high | high | unassigned | Required matrix or CI coverage exceeds the ownership budget | Adopt an explicit environment matrix and capability discovery policy | unknown | open |
| RSK-0009 | WS-05/09 | Multi-GPU, device loss, resize, and hotplug break resource ownership or synchronization | medium | high | unassigned | Corruption, leak, deadlock, or unrecoverable surface loss occurs under injection | Define leases and retirement, then inject failures in early spikes | unknown | open |
| RSK-0010 | WS-08 | Capture, audio, encoding, and transport expand Fenestra into a media stack | medium | high | unassigned | Fenestra begins owning protocol, congestion, codec, or remote-session semantics | Keep explicit frame and adapter boundaries and reuse maintained media stacks | unknown | open |
| RSK-0011 | WS-08/10 | Hardware encoding or codec distribution has vendor, driver, patent, or license gaps | medium | high | unassigned | A support target lacks a distributable path within its budget | Build a vendor capability and license matrix with bounded fallback costs | unknown | open |
| RSK-0012 | WS-04/08/09 | Unbounded queues, caches, or retained state cause latency and memory growth | medium | critical | unassigned | Queue age, allocation, or memory grows beyond a ratified bound | Require bounded pools, backpressure, eviction, and soak tests | unknown | open |
| RSK-0013 | WS-08/09 | Shared GPU handles, raw capture, or media adapters create unacceptable security and privacy exposure | medium | critical | unassigned | Unauthorized pixels, handles, tokens, or session data cross a boundary | Threat-model permissions, handles, media inputs, redaction, and session lifecycle | unknown | open |
| RSK-0014 | WS-10 | Dependency maturity, governance, unsafe code, or maintenance creates unacceptable ownership cost | medium | high | unassigned | No replaceable candidate meets required feature and risk gates | Score candidates consistently and preserve replaceable subsystem boundaries | unknown | open |
| RSK-0015 | WS-04/09 | Event-loop affinity, reentrancy, async integration, or callbacks cause deadlocks and UI stalls | medium | critical | unassigned | Lock inversion, blocked platform loop, or unbounded callback latency is observed | Define thread and reentrancy contracts and inject blocking and nested callbacks | unknown | open |
| RSK-0016 | WS-01 | The web-like authoring model fails ergonomics, diagnostics, source mapping, or build-time budgets | medium | high | unassigned | Representative tasks miss ratified usability or build gates | Compare complete examples and measured workflows before selecting syntax | unknown | open |
| RSK-0017 | WS-10 | Required hardware, compositor, accessibility, and driver CI coverage is unaffordable | high | high | unassigned | Support claims cannot be continuously reproduced within the CI budget | Tier support, share fixtures, and narrow guarantees to maintained environments | unknown | open |
| RSK-0018 | all | The research grows without bound by combining a UI toolkit and optional media capabilities | high | high | unassigned | New questions do not map to a ratified scenario or feasibility gate | Enforce workstream boundaries, phase gates, and explicit deferral criteria | unknown | open |
| RSK-0019 | WS-06 | Windows API availability changes with build, packaging, identity, integrity, or session state | medium | high | unassigned | A capability works only in an unrecorded Windows context | Make exact context part of every capability record and test matrix | unknown | open |
| RSK-0020 | WS-07/09 | Native X11 or XWayland global observation and injection semantics violate the security model | medium | critical | unassigned | A backend exposes capture or input beyond the product authorization model | Separate availability from product commitment and define least-privilege policy | unknown | open |
| RSK-0021 | WS-03/06/07 | IME, notification, shortcut, or portal behavior diverges beyond a maintainable contract | high | high | unassigned | A P0 behavior has incompatible backend semantics or no runtime detection | Use per-environment matrices and explicit degraded or unsupported results | unknown | open |
| RSK-0022 | WS-08 | Owned-surface capture success is generalized incorrectly to windows, monitors, regions, or full composition | high | critical | unassigned | A conclusion combines distinct source classes without separate evidence | Give every source class a separate gate, experiment, and matrix row | unknown | open |
| RSK-0023 | WS-08 | A zero-copy claim hides GPU blits, cross-adapter transfers, or unobservable encoder copies | high | high | unassigned | Copy ledger is incomplete or reports absolute zero-copy without evidence | Report zero CPU pixel copies and enumerate known operations per edge | unknown | open |
| RSK-0024 | WS-05/08 | Alpha, color, HDR, or encoder formats cannot preserve required transparent-surface semantics | medium | critical | unassigned | No tested flatten, alpha-plane, or alpha-capable path meets correctness gates | Ratify an alpha strategy and color corpus before codec selection | unknown | open |
| RSK-0025 | WS-08 | Required system or per-application audio is unavailable, permission-gated, or drifts out of sync | medium | high | unassigned | A required source is absent or exceeds drift and lip-sync gates | Separate availability and clock matrices with resampling and bounded fallback policy | unknown | open |
| RSK-0026 | WS-08 | Transport feedback and encoder control cannot adapt without stale frames or unbounded latency | medium | high | unassigned | Impairment tests exceed queue, frame-age, recovery, or keyframe gates | Define one adaptation owner and a measured feedback contract | unknown | open |
| RSK-0027 | WS-08/09 | Redaction, revocation, or policy changes leak stale pixels from queues or reference frames | medium | critical | unassigned | Previously visible pixels appear after policy change or session stop | Redact before encoding, flush queued state, and force a clean recovery frame | unknown | open |

## Risk update rules

Every update links evidence and records:

- Date and owner.
- Affected requirements, platforms, and questions.
- Probability and impact change.
- Trigger or observed failure.
- Mitigation, fallback, and residual risk.
- Decision or conclusion affected.
