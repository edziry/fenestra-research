# Initial risk register

These risks are hypotheses at the start of research. Probability and impact are
provisional until evidence is recorded.

Security and privacy risks are expanded into assets, trust boundaries, abuse
cases, and verification work in
[security/threat-model.md](security/threat-model.md).
[risk-traceability.md](risk-traceability.md) is the canonical crosswalk to
questions, requirements, gates, and platform boundaries.

Status values are `open`, `mitigating`, `accepted`, `closed`, or `realized`.

| ID | Track | Risk | Probability | Impact | Owner | Trigger or indicator | Initial mitigation | Residual risk | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RSK-0001 | WS-00/01/02 | HTML-like syntax and CSS inspiration expand the Fenestra DSL into browser compatibility work | high | critical | unassigned | Required behavior is justified only by browser parity or adds DOM, CSSOM, dynamic property bags, or browser error recovery | Enforce ADR-0001, typed schemas, specialized IRs, and adopted, adapted, and rejected semantics | unknown | open |
| RSK-0002 | WS-07 | Wayland cannot provide portable overlay or global-position behavior required by a UI use case | high | critical | unassigned | A P0 scenario requires an unavailable portable protocol | Separate commitment, availability, and observed-result axes | unknown | open |
| RSK-0003 | WS-06/07 | Visual transparency, click-through input, focus, activation, ordering, and accessibility cannot share one portable abstraction | high | high | unassigned | One abstraction requires hidden backend emulation or semantic drift | Model separate capabilities and spike each backend early | unknown | open |
| RSK-0004 | WS-03 | Custom-drawn controls provide incomplete accessibility | medium | critical | unassigned | A ratified widget or text pattern fails end-to-end assistive-technology tests | Design a stable semantic tree and prototype providers before UI breadth | unknown | open |
| RSK-0005 | WS-03 | Text shaping, fallback, editing, and IME behavior dominate framework complexity | high | high | unassigned | Required scripts, range conversions, or IME flows cannot share a coherent model | Reuse mature text components and run editable-text spikes early | unknown | open |
| RSK-0006 | WS-02/04 | Layout dependencies cannot satisfy high-churn reactive relayout correctly and incrementally | high | high | unassigned | Conformance or invalidation tests require repeated global work or architectural exceptions | Test local reconciliation, dirty roots, equality cutoffs, full-layout fallback, and sustained churn before selection | unknown | open |
| RSK-0007 | WS-05/08 | Renderer resources and external owned-surface consumers require incompatible resources or costly copies | medium | critical | unassigned | Export copy or wait ledger exceeds a ratified surface-export gate | Test leases and synthetic consumers before closing the GPU decision and retain bounded fallbacks | unknown | open |
| RSK-0008 | WS-07/10 | Linux compositor, portal, desktop, packaging, and driver fragmentation makes support cost unbounded | high | high | unassigned | Required matrix or CI coverage exceeds the ownership budget | Adopt an explicit environment matrix and capability discovery policy | unknown | open |
| RSK-0009 | WS-05/09 | Multi-GPU, device loss, resize, and hotplug break resource ownership or synchronization | medium | high | unassigned | Corruption, leak, deadlock, or unrecoverable surface loss occurs under injection | Define leases and retirement, then inject failures in early spikes | unknown | open |
| RSK-0010 | WS-00/08 | Capture, audio, encoding, or transport responsibility leaks back into the Fenestra core | medium | high | unassigned | Core APIs begin owning native capture, codecs, encoder policy, audio clocks, transport feedback, or remote-session semantics | Enforce ADR-0001; the core boundary ends at an owned-surface lease | low | mitigating |
| RSK-0011 | External ecosystem | Hardware encoding or codec distribution has vendor, driver, patent, or license gaps | medium | high | OWN-ECOSYSTEM | A future external adapter claims a distributable encoder path | Reopen in a separate media goal with its own matrix | external to core | closed |
| RSK-0012 | WS-01/04/05/08/09 | Unbounded reactive work, queues, caches, retained state, or leases cause latency and memory growth | high | critical | unassigned | Dependency work, queue age, allocation, lease age, or memory grows beyond a ratified bound | Require batching, cycle behavior, bounded pools, cancellation, eviction, and soak tests | unknown | open |
| RSK-0013 | WS-05/08/09 | Shared GPU handles, exported memory, or stale leases expose unauthorized or uninitialized pixels | medium | critical | unassigned | Unauthorized pixels, excessive rights, stale handles, or unbounded leases cross the export boundary | Threat-model handle rights, initialization, redaction, synchronization, and lease lifecycle | unknown | open |
| RSK-0014 | WS-10 | Dependency maturity, governance, unsafe code, or maintenance creates unacceptable ownership cost | medium | high | unassigned | No replaceable candidate meets required feature and risk gates | Score candidates consistently and preserve replaceable subsystem boundaries | unknown | open |
| RSK-0015 | WS-04/09 | Event-loop affinity, reentrancy, async integration, or callbacks cause deadlocks and UI stalls | medium | critical | unassigned | Lock inversion, blocked platform loop, or unbounded callback latency is observed | Define thread and reentrancy contracts and inject blocking and nested callbacks | unknown | open |
| RSK-0016 | WS-01/02 | The `.fen`, `ui!`, and style DSL family fails ergonomics, typing, macro expansion, diagnostics, source mapping, tooling, or build-time budgets | medium | high | unassigned | Representative tasks diverge across frontends or miss ratified usability or build gates | Compare complete fixtures, schemas, generated artifacts, and measured workflows in EXP-0007 | unknown | open |
| RSK-0017 | WS-10 | Required hardware, compositor, accessibility, and driver CI coverage is unaffordable | high | high | unassigned | Support claims cannot be continuously reproduced within the CI budget | Tier support, share fixtures, and narrow guarantees to maintained environments | unknown | open |
| RSK-0018 | all | The research grows without bound by combining a UI toolkit with deferred capture and media capabilities | medium | high | unassigned | New core work does not end at the owned-surface lease or map to a ratified core scenario | Enforce ADR-0001, active versus deferred gates, and explicit new-goal criteria | low | mitigating |
| RSK-0019 | WS-06 | Windows API availability changes with build, packaging, identity, integrity, or session state | medium | high | unassigned | A capability works only in an unrecorded Windows context | Make exact context part of every capability record and test matrix | unknown | open |
| RSK-0020 | WS-07/09 | Native X11 or XWayland global observation and injection authority violates the UI security model | medium | critical | unassigned | A backend connection enables observation or input beyond the product authorization model | Separate availability from product commitment and define least-privilege policy | unknown | open |
| RSK-0021 | WS-03/06/07 | IME, notification, shortcut, or portal behavior diverges beyond a maintainable contract | high | high | unassigned | A P0 behavior has incompatible backend semantics or no runtime detection | Use per-environment matrices and explicit degraded or unsupported results | unknown | open |
| RSK-0022 | WS-08 | Owned-surface export success is generalized incorrectly into native window, monitor, region, or desktop capture support | high | critical | unassigned | A core conclusion cites an exported lease as evidence for platform capture | Keep native capture questions, experiments, and gates deferred under ADR-0001 | low | mitigating |
| RSK-0023 | WS-08 | A zero-copy export claim hides GPU blits, cross-adapter transfers, waits, or downstream copies beyond the measured lease edge | high | high | unassigned | Copy ledger is incomplete or reports absolute zero-copy outside its boundary | Report zero CPU pixel copies only through the named consumer edge and enumerate known operations | unknown | open |
| RSK-0024 | WS-05/08 | Alpha, color, HDR, or exported formats cannot preserve required transparent-surface semantics | medium | critical | unassigned | No tested native or bounded-copy path meets the color corpus | Ratify an export color contract and corpus before the renderer closes | unknown | open |
| RSK-0025 | External ecosystem | Required system or per-application audio is unavailable, permission-gated, or drifts out of sync | medium | high | OWN-ECOSYSTEM | A future media goal requires the source | Reopen with separate availability and clock matrices | external to core | closed |
| RSK-0026 | External ecosystem | Transport feedback and encoder control cannot adapt without stale frames or unbounded latency | medium | high | OWN-ECOSYSTEM | A future streaming goal requires the pipeline | Reopen with one adaptation owner and measured contract | external to core | closed |
| RSK-0027 | WS-08/09 | Redaction, cancellation, or policy changes leave sensitive pixels in exported leases | medium | critical | unassigned | Previously allowed pixels remain visible through a lease after invalidation | Redact before export, bound leases, cancel compatible access, and document unavoidable consumer ownership | unknown | open |
| RSK-0028 | WS-01/04/09 | Reactive cycles, stale subscriptions, effect leaks, or update storms produce inconsistent state or unbounded work | high | critical | unassigned | An epoch never stabilizes, disposed state receives updates, or input starves | Define cycle, disposal, priority, batching, and bounded-backlog semantics and test sustained churn | unknown | open |
| RSK-0029 | WS-02/05 | Rich 2D scope grows without bounds or custom drawing makes damage and resource lifetime unknowable | high | high | unassigned | A required canvas feature bypasses declared bounds, damage, fallback, or lifetime | Ratify a bounded primitive corpus and require explicit custom-draw contracts plus full fallback | unknown | open |
| RSK-0030 | WS-00/04/10 | Mobile awareness becomes fictitious parity or distorts the Windows and Linux core before a mobile backend is studied | medium | high | unassigned | Desktop abstractions acquire untested mobile branches or claimed portability | Limit work to explicit assumption audits and disposable EXP-0009 simulations | unknown | open |
| RSK-0031 | WS-05/08/10 | The public surface-export contract leaks D3D, DMA-BUF, or one renderer model and prevents backend replacement | medium | high | unassigned | Application code depends on backend handle details without capability negotiation | Separate backend-neutral lease semantics from typed platform escape hatches and test replacement boundaries | unknown | open |
| RSK-0032 | WS-00/02/03/05 | Drawn controls look incoherent or require platform-specific widget forks, dynamic per-instance style objects, or private-tree overrides | medium | high | unassigned | The UI-001 corpus cannot pass the defined design-quality, accessibility, memory, or customization gates through public schemas | Test shared appearance recipes, typed tokens, bounded platform inputs, complete states, and custom themes in EXP-0010 | unknown | open |

## Risk update rules

Every update links evidence and records:

- Date and owner.
- Affected requirements, platforms, and questions.
- Probability and impact change.
- Trigger or observed failure.
- Mitigation, fallback, and residual risk.
- Decision or conclusion affected.

Update the reciprocal gate and risk crosswalks when an affected question,
requirement, gate, or platform changes.
