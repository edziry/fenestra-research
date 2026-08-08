# Evidence ledger

This ledger prevents a final recommendation from relying on untraceable claims.
Each feasibility gate links to the questions, findings, experiments, and
decisions that resolve it.

[gate-traceability.md](gate-traceability.md) is the reciprocal crosswalk from
these gates to requirements, risks, and threats.

Gate status is `open`, `supported`, `conditional`, `failed`, or `deferred`. A
gate cannot be `supported` by a source alone when the claim depends on platform
behavior or performance; it also requires a reproducible experiment on every
claimed environment.

| Gate | Feasibility claim | Questions | Findings | Experiment plan or evidence | Decisions | Status |
| --- | --- | --- | --- | --- | --- | --- |
| FG-0001 | `.fen`, `ui!`, explicit control families, and the reactive state model can provide measurable web-like ergonomics without browser runtime semantics | RQ-0003 to RQ-0006, RQ-0041, RQ-0042, RQ-0054 | FND-0019 to FND-0021 and FND-0036 to FND-0037 partial | authoring study, EXP-0001, EXP-0006, EXP-0007, and EXP-0010 planned; no results | ADR-0001 fixes the product boundary; implementation pending | open |
| FG-0002 | The typed Fenestra style language and dynamic layout contract are useful, bounded, correct, and incrementally maintainable | RQ-0007 to RQ-0009, RQ-0054 | FND-0003, FND-0020, FND-0030, FND-0036, and FND-0037 partial | EXP-0001, EXP-0006, EXP-0007, and EXP-0010 plus conformance comparison pending; no results | ADR-0001 fixes language ownership; semantics pending | open |
| FG-0003 | Text, IME, input, accessibility, and drawn-control states can meet the ratified native application matrix | RQ-0010 to RQ-0013, RQ-0043, RQ-0048, RQ-0054 | FND-0006, FND-0013, FND-0017, FND-0018, FND-0033, and FND-0036 partial | EXP-0001, EXP-0005, and EXP-0010 planned; no results | pending | open |
| FG-0004 | The retained reactive UI, relayout, scheduler, rich 2D renderer, owned-surface export, mobile-aware core, and drawn-control library are correct and efficient | RQ-0014 to RQ-0021, RQ-0051 to RQ-0054 | FND-0001, FND-0002, FND-0007, FND-0011, FND-0021, FND-0025, FND-0030 to FND-0036 partial | EXP-0001, EXP-0002, EXP-0006, EXP-0008, EXP-0009, and EXP-0010 planned; no results | ADR-0001 fixes scope; implementation pending | open |
| FG-0005 | Required Windows UI, presentation, resource-export, drawn-control, and system integrations have concrete recoverable paths | RQ-0002, RQ-0010 to RQ-0013, RQ-0018 to RQ-0022, RQ-0025, RQ-0027, RQ-0028, RQ-0030, RQ-0043, RQ-0045, RQ-0048, RQ-0051, RQ-0053, RQ-0054 | FND-0004, FND-0006, FND-0007, FND-0016, and FND-0036 partial | EXP-0001, EXP-0002, EXP-0005, EXP-0008, and EXP-0010 planned; no results | pending | open |
| FG-0006 | Required Wayland and native X11 capabilities plus separate XWayland compatibility and drawn-control results have honest classifications | RQ-0002, RQ-0010 to RQ-0013, RQ-0018 to RQ-0021, RQ-0023 to RQ-0025, RQ-0027, RQ-0028, RQ-0030, RQ-0035, RQ-0044, RQ-0045, RQ-0047, RQ-0048, RQ-0051, RQ-0053, RQ-0054 | FND-0008, FND-0009, FND-0011 to FND-0013, FND-0015, and FND-0036 partial | EXP-0001, EXP-0002, EXP-0005, EXP-0008, and EXP-0010 planned; no results | ADR-0001 fixes Tier A families; exact rows pending | open |
| FG-0007 | Required owned offscreen and presentable-resource exports have safe typed leases and bounded fallback | RQ-0019, RQ-0027, RQ-0028, RQ-0030, RQ-0034, RQ-0035, RQ-0051 | FND-0007, FND-0011, FND-0025, and FND-0034 partial | EXP-0002 planned; no results | ADR-0001 excludes native capture and media | open |
| FG-0008 | External capture, audio, encoding, and media pipelines are feasible | RQ-0026, RQ-0029, RQ-0031 to RQ-0033, RQ-0046, RQ-0049, RQ-0050 | FND-0014 and FND-0023 to FND-0029 retained as future evidence | EXP-0003 and EXP-0004 deferred without decision runs | ADR-0001 supersedes RQ-0026, completes RQ-0033, and moves the capability outside the core goal | deferred |
| FG-0009 | Core ownership, memory, resilience, shared-resource security, and privacy risks are controllable | RQ-0005, RQ-0006, RQ-0012, RQ-0013, RQ-0034 to RQ-0036, RQ-0043, RQ-0047, RQ-0048, RQ-0051, RQ-0053 | FND-0011, FND-0012, FND-0025, FND-0030, FND-0034, and FND-0035 partial | EXP-0001, EXP-0002, EXP-0005 to EXP-0008 planned; no results | pending | open |
| FG-0010 | UI dependencies, DSL tooling, testing, packaging, licensing, design-system ownership, and long-term maintenance are sustainable | RQ-0037 to RQ-0039, RQ-0052 to RQ-0054 | FND-0001, FND-0017 to FND-0022, FND-0030, and FND-0035 to FND-0037 partial | EXP-0007, EXP-0008, EXP-0009, EXP-0010, pinned core graphs, tooling inventory, verification matrix, and ownership review pending | ADR-0001 excludes codec and transport ownership | open |
| FG-0011 | The complete core evidence supports a scoped go, conditional-go, or no-go recommendation | RQ-0001, RQ-0040 | pending | scenario and budget ratification plus complete active-gate synthesis pending | FG-0008 is scope-deferred, not a core failure | open |

## Update rules

- `partial` in the findings column means limited documentary or inference
  coverage, not a partial gate pass.
- A `planned` experiment contributes no result evidence until a versioned run
  and finding are linked explicitly.
- Link exact artifact IDs, not only directory names.
- Split a gate when evidence differs by platform or capability class.
- Use `conditional` when a required fallback, permission flow, environment, or
  product constraint narrows the claim.
- Use `failed` when a required claim cannot meet its ratified gate.
- Use `deferred` only with a reason, product impact, owner, and revisit trigger.
- A final conclusion must account for every ledger row.
- Keep requirement, risk, and threat links reciprocal with the gate crosswalk.
