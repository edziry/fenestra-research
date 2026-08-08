# Initial feasibility research

This directory is the canonical record for the initial Fenestra feasibility
study. It stores the questions, evidence, experiments, decisions, and final
conclusions that justify whether and how the framework should be built.

The central question is:

> Can Fenestra provide an ergonomic HTML-like component model and CSS-inspired
> styling while owning its UI tree, layout, rendering, native surfaces, and
> system integrations on Windows and Linux, without becoming or embedding a
> browser engine?

See [goal.md](goal.md) for the complete goal, boundaries, and exit criteria.

## What we investigate first

The first investigation is the feasibility spine, not a choice of syntax or a
favorite renderer:

1. Define the required use cases, platform support policy, and measurable
   budgets.
2. Describe one end-to-end data flow from component authoring to native pixels,
   input, accessibility, invalidation, and frame presentation.
3. Identify where Windows, Wayland, and X11 require different capabilities or
   security models.
4. Test the highest-risk assumptions with a minimal vertical slice before
   committing to public APIs.

The initial experiment proposal is in
[experiments/EXP-0001-feasibility-spine.md](experiments/EXP-0001-feasibility-spine.md).

## Artifact flow

Research should remain traceable through this flow:

```text
question -> {source | experiment} -> finding -> decision -> conclusion
```

Sources and experiments are parallel evidence inputs. An experiment may also
create a new question or disprove a finding. Decisions must link to the findings
and evidence that support them. Negative results are retained.

## Directory map

| Path | Purpose |
| --- | --- |
| `goal.md` | Goal, hypotheses, scope, and completion gates |
| `scope-and-terms.md` | Normative research definitions and browser-engine tripwires |
| `scenarios.md` | Representative applications and capability scenarios |
| `requirements-and-gates.md` | Testable requirements, provisional budgets, and gate definitions |
| `ratification-slate.md` | Reviewable proposal for scenario, environment, widget, workload, and budget choices |
| `support-policy.md` | Rules for platform coverage and product support claims |
| `web-semantics-boundary.md` | Adopted, adapted, open, and rejected web concepts |
| `workstreams.md` | Ordered research tracks and expected outputs |
| `questions.md` | Initial question register and status vocabulary |
| `evidence-ledger.md` | Traceability from feasibility gates to evidence and decisions |
| `architecture/` | Architecture alternatives, diagrams, contracts, and recommendation |
| `sources/` | Source records and evidence index |
| `findings/` | Evidence-backed observations and comparisons |
| `experiments/` | Reproducible probes, benchmarks, raw data, and results |
| `platforms/` | Windows, Wayland, native X11, XWayland, and desktop capability research |
| `capture-streaming/` | Capture, audio, frame sharing, encoding, and transport research |
| `security/` | Threat models, trust boundaries, abuse cases, and security evidence |
| `decisions/` | Architecture decision records |
| `conclusions/` | Final synthesis and go, conditional-go, or no-go assessment |

## Evidence rules

- Prefer official specifications, platform documentation, crate source, and
  measured results over secondary summaries.
- Record the access date, API or crate version, source tier, and stable URL for
  every external source.
- Label statements as documented fact, observed result, inference, or
  hypothesis.
- Record the tested OS, display server, compositor, portal, GPU, driver, toolchain,
  and relevant hardware for every experiment.
- Preserve raw measurements or a stable, reproducible derivation of them.
- State confidence, limitations, fallbacks, and unsupported combinations.
- Treat missing evidence as an open question, not a positive conclusion.
- Do not use one successful platform path as evidence for all platforms.

## Naming

Artifacts use a stable prefix and four-digit sequence:

- `RQ-0001` for a research question.
- `FG-0001` for a feasibility gate.
- `SRC-0001` for a source record.
- `FND-0001` for a finding.
- `EXP-0001` for an experiment.
- `ADR-0001` for a decision.
- `CON-0001` for a conclusion.
- `RSK-0001` for a risk.
- `TM-0001` for a threat-model entry.

Unless a register defines a narrower vocabulary, artifact status is one of
`proposed`, `active`, `complete`, `blocked`, `deferred`, `superseded`, or
`rejected`. Register-specific states include requirement ratification and gate
outcomes. Superseded artifacts remain versioned and link to their replacement.

## Completion

This research phase is complete only when every exit criterion in
[goal.md](goal.md) is backed by versioned evidence or explicitly deferred with a
reason and owner. The result may be a conditional-go or no-go; producing an
honest negative result is a successful research outcome.
