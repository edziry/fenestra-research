# Experiment index

Experiments resolve questions that documentation and source inspection cannot
answer with enough confidence. Probes should be minimal, reproducible, and safe
to discard.

The executable order, dependencies, environment lanes, telemetry contract, and
entry and exit criteria are defined in
[`priority-and-measurement-plan.md`](priority-and-measurement-plan.md).

## Index

| ID | Owner | Questions | Hypothesis | Environments | Status | Result |
| --- | --- | --- | --- | --- | --- | --- |
| EXP-0001 | unassigned | RQ-0005, RQ-0006, RQ-0009, RQ-0013 to RQ-0019, RQ-0021 to RQ-0025, RQ-0035, RQ-0036, RQ-0041, RQ-0044, RQ-0047 | Focused platform backends can host a coherent minimal retained reactive UI pipeline | Windows, Wayland, native X11, XWayland | proposed | pending |
| EXP-0002 | unassigned | RQ-0019, RQ-0027, RQ-0028, RQ-0030, RQ-0034, RQ-0035, RQ-0051 | Owned offscreen and presentable resources can use safe typed bounded export leases | Windows, Wayland, native X11, XWayland | proposed | pending |
| EXP-0003 | OWN-ECOSYSTEM | RQ-0026 historical | Native capture source plan retained for a future external-adapter goal | Future goal | deferred | deferred by ADR-0001 |
| EXP-0004 | OWN-ECOSYSTEM | RQ-0029, RQ-0031, RQ-0032, RQ-0046, RQ-0049, RQ-0050 | Media pipeline plan retained for a future external-media goal | Future goal | deferred | deferred by ADR-0001 |
| EXP-0005 | unassigned | RQ-0010 to RQ-0013, RQ-0043, RQ-0048 | Editable international text and semantic controls interoperate with native IME and assistive technology | Windows, Wayland, native X11, XWayland | proposed | pending |
| EXP-0006 | unassigned | RQ-0005, RQ-0006, RQ-0008, RQ-0009, RQ-0013 to RQ-0019, RQ-0021, RQ-0035, RQ-0036 | Layout semantics conform and reactive relayout, invalidation, and resource policies remain correct and bounded at scale | Supported UI environments | proposed | pending |
| EXP-0007 | unassigned | RQ-0004 to RQ-0007, RQ-0009, RQ-0037, RQ-0042 | `.fen` and `ui!` can share typed schemas and a bounded high-churn reactive runtime | Build hosts and supported UI environments | proposed | pending |
| EXP-0008 | unassigned | RQ-0018 to RQ-0021, RQ-0053 | A bounded rich 2D scene and custom-drawing contract can satisfy GFX-001 | Supported UI environments | proposed | pending |
| EXP-0009 | unassigned | RQ-0052 | Desktop core contracts can remain mobile-aware without claiming a mobile backend | Fake platform adapter plus architecture review | proposed | pending |
| EXP-0010 | unassigned | RQ-0041, RQ-0054 | A shared drawn-control library can provide coherent native-quality defaults, bounded adaptation, and full theming | Supported UI environments plus design review | proposed | pending |

## Primary requirement coverage

This table mirrors each experiment's `Primary requirements` metadata. These are
the requirements for which the experiment owns a direct proof lane. Other
cross-cutting requirements may receive partial evidence through a gate or
threat record; no coverage entry implies that a requirement has passed.

| Experiment | Requirements |
| --- | --- |
| EXP-0001 | REQ-AUTH-003, REQ-REACT-002, REQ-WIDGET-001, REQ-TREE-001, REQ-INV-001, REQ-HIT-001, REQ-FRAME-001, REQ-RESOURCE-001, REQ-RECOVERY-001, REQ-PLAT-001 to REQ-PLAT-002, REQ-WIN-001 to REQ-WIN-002, REQ-LINUX-001 to REQ-LINUX-002, REQ-INPUT-001, REQ-BP-001, REQ-OBS-001 |
| EXP-0002 | REQ-EXPORT-001 to REQ-EXPORT-003, REQ-COPY-001, REQ-COLOR-001, REQ-BP-001, REQ-SEC-001 to REQ-SEC-002, REQ-RESOURCE-001, REQ-RECOVERY-001, REQ-OBS-001 |
| EXP-0003 | REQ-CAP-001 to REQ-CAP-002 and REQ-FRAMEABI-001 deferred |
| EXP-0004 | REQ-FRAMEABI-001, REQ-ENC-001, REQ-AUDIO-001, and REQ-AV-001 deferred |
| EXP-0005 | REQ-TEXT-001 to REQ-TEXT-002, REQ-IME-001, REQ-INPUT-001 to REQ-INPUT-002, REQ-A11Y-001 to REQ-A11Y-002 |
| EXP-0006 | REQ-REACT-002, REQ-LAYOUT-001 to REQ-LAYOUT-004, REQ-TREE-001, REQ-INV-001, REQ-HIT-001, REQ-FRAME-001, REQ-RENDER-003, REQ-RESOURCE-001, REQ-RECOVERY-001, REQ-BP-001, REQ-OBS-001 |
| EXP-0007 | REQ-AUTH-002, REQ-AUTH-003, REQ-AUTH-005, REQ-AUTH-007, REQ-REACT-001 to REQ-REACT-002, REQ-STYLE-001, REQ-STYLE-003 to REQ-STYLE-004 |
| EXP-0008 | REQ-AUTH-006, REQ-GFX-001 to REQ-GFX-002, REQ-HIT-001, REQ-RENDER-001 to REQ-RENDER-002, REQ-RESOURCE-001, REQ-RECOVERY-001 |
| EXP-0009 | REQ-PLAT-003, REQ-TEST-001 |
| EXP-0010 | REQ-WIDGET-001, REQ-DESIGN-001, REQ-STYLE-003, REQ-A11Y-001 to REQ-A11Y-002, REQ-RESOURCE-001 |

## Required experiment record

Every experiment records:

- Accountable owner, question, feasibility gate, hypothesis, and numeric success
  and failure conditions linked to a ratified budget version.
- Commit SHA and exact build instructions.
- OS, kernel or Windows build, display server, compositor, portal, desktop,
  sandbox, Rust toolchain, GPU, driver, adapter topology, display mode, and power
  mode where relevant.
- Versions and features for crates and native APIs; deferred ecosystem runs add
  codec and encoder versions under their future goal.
- Workload, warmup, sample count, duration, instrumentation, frame-correlation
  method, clock source and calibration, and raw-data format.
- Correctness checks before performance interpretation.
- Raw data with checksums or a stable derivation, analysis, limitations, and
  negative results.
- Cleanup, permission, privacy, and failure behavior.

Ratify numeric budgets before benchmark results are used for a decision. A
pre-ratification run may debug a probe but cannot resolve a gate. Report
distributions such as p50, p95, and p99 where latency varies; do not report only
an average.
