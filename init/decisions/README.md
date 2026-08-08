# Decision index

Decisions record why the research selected an option. A decision is provisional
until its evidence and reversal conditions are understood.

## Index

| ID | Title | Questions | Status | Confidence | Supersedes |
| --- | --- | --- | --- | --- | --- |
| ADR-0001 | [Ratify the initial Fenestra product direction](ADR-0001-initial-product-direction.md) | RQ-0001 to RQ-0007, RQ-0019, RQ-0020, RQ-0026 to RQ-0034, RQ-0041, RQ-0042, RQ-0046, RQ-0049 to RQ-0054 | complete | high for product intent | none |

## Record template

```markdown
# ADR-0000: Decision title

Status: proposed
Date: YYYY-MM-DD
Questions: RQ-0000
Confidence: low, medium, or high

## Context

Constraints and decision required.

## Alternatives

- Option and evidence.

## Decision

Selected option and bounded support claim.

## Consequences

- Benefit, cost, risk, fallback, and unsupported behavior.

## Evidence

- FND-0000
- EXP-0000

## Revisit when

- Concrete trigger that invalidates the decision.
```

Supersede decisions instead of rewriting their history.
