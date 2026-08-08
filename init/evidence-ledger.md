# Evidence ledger

This ledger prevents a final recommendation from relying on untraceable claims.
Each feasibility gate links to the questions, findings, experiments, and
decisions that resolve it.

Gate status is `open`, `supported`, `conditional`, `failed`, or `deferred`. A
gate cannot be `supported` by a source alone when the claim depends on platform
behavior or performance; it also requires a reproducible experiment on every
claimed environment.

| Gate | Feasibility claim | Questions | Findings | Experiment plan or evidence | Decisions | Status |
| --- | --- | --- | --- | --- | --- | --- |
| FG-0001 | The authoring, native-widget boundary, and state model can provide measurable web-like ergonomics without browser runtime semantics | RQ-0003 to RQ-0006, RQ-0041, RQ-0042 | FND-0019 to FND-0021 partial | authoring study and EXP-0001 planned; no results | pending | open |
| FG-0002 | The chosen style and layout contract is useful, bounded, correct, and incrementally maintainable | RQ-0007 to RQ-0009 | FND-0003, FND-0020, and FND-0030 partial | comparison and scale experiments pending; no results | pending | open |
| FG-0003 | Text, IME, input, and accessibility can meet the ratified native application matrix | RQ-0010 to RQ-0013, RQ-0043, RQ-0048 | FND-0006, FND-0013, FND-0017, FND-0018, and FND-0033 partial | EXP-0001 and EXP-0005 planned; no results | pending | open |
| FG-0004 | The retained UI, invalidation, scheduler, renderer, and owned-surface interop architecture is correct and efficient | RQ-0014 to RQ-0021 | FND-0001, FND-0002, FND-0007, FND-0011, FND-0021, FND-0025, and FND-0030 to FND-0035 partial | EXP-0001, EXP-0002, and EXP-0006 planned; no results | pending | open |
| FG-0005 | Required Windows surfaces and integrations have concrete, recoverable implementation paths | RQ-0002, RQ-0022, RQ-0025, RQ-0045, RQ-0046 | FND-0004 to FND-0007 and FND-0016 partial | EXP-0001 and EXP-0003 planned; no results | pending | open |
| FG-0006 | Required Wayland, native X11, and XWayland capabilities have honest commitment, availability, and result classifications | RQ-0002, RQ-0023 to RQ-0025, RQ-0044 to RQ-0048 | FND-0008 to FND-0015 partial | EXP-0001, EXP-0003, and EXP-0005 planned; no results | pending | open |
| FG-0007 | Every required capture source class has a permission-correct frame path and bounded fallback | RQ-0026 to RQ-0030, RQ-0034 | FND-0005, FND-0007, FND-0010 to FND-0012, and FND-0025 partial | EXP-0002 and EXP-0003 planned; no results | pending | open |
| FG-0008 | Audio, encoding, backpressure, and media-adapter boundaries can satisfy ratified real-time budgets | RQ-0029 to RQ-0033, RQ-0046, RQ-0049, RQ-0050 | FND-0007, FND-0011, FND-0014, FND-0023, FND-0024, FND-0025, FND-0026, FND-0027, FND-0028, and FND-0029 partial | documentary candidate coverage recorded; EXP-0004 planned; no measured results | pending | open |
| FG-0009 | Ownership, memory, resilience, security, and privacy risks are controllable | RQ-0034 to RQ-0036, RQ-0047 | FND-0010 to FND-0012, FND-0014, FND-0025, FND-0027, FND-0028, FND-0030, FND-0034, and FND-0035 partial | EXP-0002, EXP-0003, EXP-0004, and EXP-0006 planned; no results | pending | open |
| FG-0010 | Dependencies, testing, packaging, licensing, and long-term ownership are sustainable | RQ-0037 to RQ-0039 | FND-0001, FND-0017 to FND-0026, FND-0028, FND-0029, and FND-0035 partial | pinned native graphs, plugin inventory, codec and distribution review, and verification matrix pending | pending | open |
| FG-0011 | The complete evidence supports a scoped go, conditional-go, or no-go recommendation | RQ-0001, RQ-0040 | pending | scenario and budget ratification plus complete gate synthesis pending | pending | open |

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
