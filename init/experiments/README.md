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
| EXP-0001 | unassigned | RQ-0013 to RQ-0016, RQ-0018, RQ-0019, RQ-0021 to RQ-0025, RQ-0035, RQ-0036 | Focused platform UI backends can host a coherent minimal retained UI pipeline | Windows, Wayland, native X11, XWayland | proposed | pending |
| EXP-0002 | unassigned | RQ-0019, RQ-0026 to RQ-0030, RQ-0034 | An owned render target can feed presentation and encoding without CPU pixel copies on a fast path | Windows, Wayland, native X11, XWayland | proposed | pending |
| EXP-0003 | unassigned | RQ-0026 to RQ-0028, RQ-0034 | Each mandatory native capture source has a permission-correct path and bounded fallback | Windows, Wayland, native X11, XWayland | proposed | pending |
| EXP-0004 | unassigned | RQ-0028 to RQ-0034, RQ-0046, RQ-0049, RQ-0050 | The media adapter contracts support bounded low-latency encoding, audio sync, and transport feedback | Selected hardware and impaired networks | proposed | pending |
| EXP-0005 | unassigned | RQ-0010 to RQ-0013, RQ-0043, RQ-0048 | Editable international text and semantic controls interoperate with native IME and assistive technology | Windows, Wayland, native X11, XWayland | proposed | pending |
| EXP-0006 | unassigned | RQ-0013 to RQ-0019, RQ-0021, RQ-0035, RQ-0036 | Invalidation and resource policies remain correct and bounded across representative scale workloads | Supported UI environments | proposed | pending |

## Required experiment record

Every experiment records:

- Accountable owner, question, feasibility gate, hypothesis, and numeric success
  and failure conditions linked to a ratified budget version.
- Commit SHA and exact build instructions.
- OS, kernel or Windows build, display server, compositor, portal, desktop,
  sandbox, Rust toolchain, GPU, driver, adapter topology, display mode, and power
  mode where relevant.
- Versions and features for crates, native APIs, codecs, and encoders.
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
