# Risk traceability

Status: active
Decision: ADR-0001
Last updated: 2026-08-07

This is the canonical crosswalk from each risk in
[risk-register.md](risk-register.md) to affected questions, requirements,
feasibility gates, related threats, and platform scope. `to` denotes an
inclusive range within one ID family.

| Risk | Questions | Requirements | Gates | Threats | Platform or boundary |
| --- | --- | --- | --- | --- | --- |
| RSK-0001 | RQ-0003; RQ-0004; RQ-0007; RQ-0042 | REQ-AUTH-001; REQ-AUTH-002; REQ-AUTH-007; REQ-STYLE-001; REQ-STYLE-002; REQ-STYLE-004 | FG-0001; FG-0002 | none | Authoring core; platform-neutral |
| RSK-0002 | RQ-0002; RQ-0023; RQ-0024 | REQ-PLAT-002; REQ-LINUX-002 | FG-0006 | none | Wayland by compositor |
| RSK-0003 | RQ-0012; RQ-0022; RQ-0023; RQ-0025; RQ-0041 | REQ-HIT-001; REQ-INPUT-001; REQ-A11Y-001 to REQ-A11Y-002; REQ-PLAT-001 to REQ-PLAT-002; REQ-WIN-001 to REQ-WIN-002; REQ-LINUX-001 to REQ-LINUX-002; REQ-WIDGET-001 | FG-0005; FG-0006 | TM-0012 | Windows; Wayland; native X11; XWayland |
| RSK-0004 | RQ-0012; RQ-0041; RQ-0054 | REQ-AUTH-006; REQ-WIDGET-001; REQ-DESIGN-001; REQ-A11Y-001 to REQ-A11Y-002 | FG-0003 | TM-0013 | Every claimed UI environment |
| RSK-0005 | RQ-0010; RQ-0011; RQ-0043; RQ-0048 | REQ-TEXT-001 to REQ-TEXT-002; REQ-IME-001 | FG-0003 | none | Every claimed UI and input-method environment |
| RSK-0006 | RQ-0005; RQ-0008; RQ-0009; RQ-0014; RQ-0015; RQ-0017 | REQ-REACT-002; REQ-LAYOUT-001 to REQ-LAYOUT-004; REQ-INV-001; REQ-RENDER-003 | FG-0002; FG-0004 | none | Platform-neutral core; validate on every backend |
| RSK-0007 | RQ-0019; RQ-0027; RQ-0028; RQ-0051 | REQ-EXPORT-001; REQ-EXPORT-002; REQ-COPY-001; REQ-BP-001; REQ-RECOVERY-001 | FG-0004; FG-0005; FG-0006; FG-0007 | none | Every GPU and export route |
| RSK-0008 | RQ-0002; RQ-0023; RQ-0024; RQ-0037 to RQ-0039; RQ-0044; RQ-0045; RQ-0048 | REQ-PLAT-001; REQ-PLAT-002; REQ-LINUX-001; REQ-LINUX-002; REQ-IME-001; REQ-NOTIFY-001; REQ-DEP-001; REQ-TEST-001 | FG-0006; FG-0010 | none | Wayland; native X11; XWayland; Linux desktops |
| RSK-0009 | RQ-0019; RQ-0021; RQ-0035; RQ-0036; RQ-0051 | REQ-PLAT-001; REQ-RESOURCE-001; REQ-RECOVERY-001; REQ-EXPORT-002; REQ-EXPORT-003; REQ-BP-001 | FG-0004; FG-0005; FG-0006; FG-0007; FG-0009 | TM-0004 | Every GPU, monitor, and export backend |
| RSK-0010 | RQ-0026; RQ-0029; RQ-0031 to RQ-0033; RQ-0046; RQ-0049 to RQ-0051 | REQ-EXPORT-001; REQ-CAP-001 to REQ-CAP-002; REQ-FRAMEABI-001; REQ-ENC-001; REQ-AUDIO-001; REQ-AV-001; REQ-MEDIA-001 | FG-0007; FG-0008; FG-0010 | none | Cross-platform core/external boundary |
| RSK-0011 | RQ-0029; RQ-0050 | REQ-ENC-001; REQ-DEP-001; REQ-MEDIA-001 | FG-0008 | none | Future Windows and Linux media ecosystem; closed for core |
| RSK-0012 | RQ-0005; RQ-0006; RQ-0009; RQ-0016; RQ-0017; RQ-0021; RQ-0035; RQ-0036; RQ-0051 | REQ-REACT-001 to REQ-REACT-002; REQ-LAYOUT-003 to REQ-LAYOUT-004; REQ-FRAME-001; REQ-RESOURCE-001; REQ-EXPORT-003; REQ-BP-001; REQ-OBS-001 | FG-0001; FG-0002; FG-0004; FG-0007; FG-0009 | TM-0001; TM-0004; TM-0015; TM-0019 | Platform-neutral core; run on every backend |
| RSK-0013 | RQ-0027; RQ-0034; RQ-0035; RQ-0051 | REQ-EXPORT-001 to REQ-EXPORT-003; REQ-SEC-001 to REQ-SEC-002; REQ-BP-001; REQ-RECOVERY-001 | FG-0007; FG-0009 | TM-0003 to TM-0006; TM-0009; TM-0015 | Every export backend and local consumer |
| RSK-0014 | RQ-0037 to RQ-0039 | REQ-DEP-001; REQ-TEST-001 | FG-0010 | TM-0001; TM-0016; TM-0017 | Build hosts and distribution targets |
| RSK-0015 | RQ-0006; RQ-0011 to RQ-0013; RQ-0016; RQ-0035; RQ-0043 | REQ-AUTH-003; REQ-REACT-001; REQ-IME-001; REQ-INPUT-001; REQ-A11Y-002; REQ-FRAME-001; REQ-BP-001 | FG-0001; FG-0003; FG-0004; FG-0009 | TM-0002 | Every event loop and UI backend |
| RSK-0016 | RQ-0004; RQ-0007; RQ-0042 | REQ-AUTH-001; REQ-AUTH-002; REQ-AUTH-005; REQ-AUTH-007; REQ-STYLE-001; REQ-STYLE-004 | FG-0001; FG-0002; FG-0010 | none | Build hosts; runtime-neutral |
| RSK-0017 | RQ-0002; RQ-0038 | REQ-PLAT-001; REQ-A11Y-002; REQ-TEST-001 | FG-0005; FG-0006; FG-0010 | none | Complete hardware, compositor, driver, and AT matrix |
| RSK-0018 | RQ-0001; RQ-0003; RQ-0026; RQ-0033; RQ-0040; RQ-0051 | REQ-CAP-001 to REQ-CAP-002; REQ-FRAMEABI-001; REQ-ENC-001; REQ-AUDIO-001; REQ-AV-001; REQ-MEDIA-001 | FG-0007; FG-0008; FG-0010 | none | Complete program; core plus deferred ecosystem |
| RSK-0019 | RQ-0002; RQ-0022; RQ-0039; RQ-0045; RQ-0051 | REQ-PLAT-001; REQ-PLAT-002; REQ-WIN-001; REQ-WIN-002; REQ-NOTIFY-001; REQ-EXPORT-001; REQ-EXPORT-002; REQ-TEST-001 | FG-0005 | TM-0010 limited to Windows secure desktop | Windows by build, package, identity, integrity, and session |
| RSK-0020 | RQ-0024; RQ-0044; RQ-0047 | REQ-INPUT-001; REQ-PLAT-002; REQ-LINUX-002 | FG-0006; FG-0009 | TM-0011 | Native X11 and XWayland |
| RSK-0021 | RQ-0011; RQ-0024; RQ-0045; RQ-0048 | REQ-IME-001; REQ-INPUT-001 to REQ-INPUT-002; REQ-NOTIFY-001; REQ-PLAT-002 | FG-0003; FG-0005; FG-0006 | TM-0014 | Windows and Linux desktop, portal, and input-method environments |
| RSK-0022 | RQ-0026; RQ-0033; RQ-0051 | REQ-EXPORT-001; REQ-CAP-001; REQ-CAP-002; REQ-MEDIA-001 | FG-0007; FG-0008; FG-0009 | TM-0010 | Every core export and future capture route |
| RSK-0023 | RQ-0019; RQ-0028; RQ-0051 | REQ-EXPORT-002; REQ-COPY-001; REQ-OBS-001 | FG-0004; FG-0007; FG-0009 | none | Every GPU, export, and consumer edge |
| RSK-0024 | RQ-0019; RQ-0020; RQ-0022; RQ-0027; RQ-0028; RQ-0030; RQ-0051 | REQ-RENDER-002; REQ-WIN-001; REQ-LINUX-001; REQ-EXPORT-002; REQ-COPY-001; REQ-COLOR-001 | FG-0004; FG-0005; FG-0006; FG-0007 | none | Every render, presentation, and export backend |
| RSK-0025 | RQ-0031; RQ-0046; RQ-0049 | REQ-FRAMEABI-001; REQ-AUDIO-001; REQ-AV-001; REQ-MEDIA-001 | FG-0008 | none | Future external Windows and Linux media; closed for core |
| RSK-0026 | RQ-0029; RQ-0032; RQ-0050 | REQ-FRAMEABI-001; REQ-ENC-001; REQ-AV-001; REQ-MEDIA-001 | FG-0008 | none | Future external media and transport; closed for core |
| RSK-0027 | RQ-0027; RQ-0034; RQ-0035; RQ-0051 | REQ-EXPORT-001 to REQ-EXPORT-003; REQ-SEC-001; REQ-BP-001; REQ-RECOVERY-001 | FG-0007; FG-0009 | TM-0009 | Every export backend and local consumer |
| RSK-0028 | RQ-0005; RQ-0006; RQ-0009; RQ-0016; RQ-0035; RQ-0036 | REQ-AUTH-003; REQ-REACT-001 to REQ-REACT-002; REQ-FRAME-001; REQ-RESOURCE-001; REQ-BP-001 | FG-0001; FG-0002; FG-0004; FG-0009 | TM-0019 | Core runtime in every environment |
| RSK-0029 | RQ-0015; RQ-0018; RQ-0020; RQ-0021; RQ-0053 | REQ-AUTH-006; REQ-GFX-001; REQ-GFX-002; REQ-INV-001; REQ-RENDER-001; REQ-RENDER-003; REQ-RESOURCE-001 | FG-0004; FG-0010 | TM-0001; TM-0016 | Core renderer and every GPU backend |
| RSK-0030 | RQ-0002; RQ-0025; RQ-0052 | REQ-PLAT-002; REQ-PLAT-003; REQ-TEST-001 | FG-0004; FG-0010 | none | Desktop core plus fake mobile adapter; no mobile support |
| RSK-0031 | RQ-0019; RQ-0027; RQ-0037; RQ-0051 | REQ-PLAT-002; REQ-EXPORT-001; REQ-EXPORT-002; REQ-DEP-001; REQ-RECOVERY-001 | FG-0004; FG-0007; FG-0009; FG-0010 | none | Every renderer and export backend |
| RSK-0032 | RQ-0007; RQ-0012; RQ-0041; RQ-0054 | REQ-AUTH-006; REQ-STYLE-001; REQ-STYLE-003; REQ-STYLE-004; REQ-WIDGET-001; REQ-DESIGN-001; REQ-A11Y-001; REQ-A11Y-002; REQ-RESOURCE-001 | FG-0001 to FG-0006; FG-0010 | none | Every claimed UI environment plus design review |

## Update rules

- Keep gate links reciprocal with
  [gate-traceability.md](gate-traceability.md).
- A platform name is a validation boundary, not evidence or a support promise.
- Closed external risks remain present because they protect the core boundary.
- Evidence, owners, probability, impact, mitigation, and residual status remain
  canonical in [risk-register.md](risk-register.md).
