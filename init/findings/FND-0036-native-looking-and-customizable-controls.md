# FND-0036: Native-looking and customizable controls are separate strategies

Status: complete
Questions: RQ-0041, RQ-0054
Platform scope: cross-platform drawn controls and hosted native controls
Confidence: high

## Statement

Primary design-system and toolkit documentation shows that platform-native
appearance and unrestricted customization are distinct strategies, and that
control quality also depends on semantic behavior, accessibility, and adaptive
layout. This is consistent with, but does not independently prove, ADR-0001's
owned drawn-control system and explicit hosted-native family.

## Evidence

- SRC-0133 documents that Qt's native-looking Windows style follows platform
  appearance but is unsuitable as the basis for arbitrary customization, while
  portable or custom styles are separate routes.
- SRC-0134 documents Fluent's semantic tokens, theming, behavior, states,
  accessibility, scaling, and reflow.
- SRC-0136 documents GNOME's treatment of inclusion, established interaction
  patterns, device form factors, and adaptive structure as design concerns.
- SRC-0135 documents that Slint maps a `native` style name to platform-dependent
  selections, with its Qt style explicitly toolkit-backed, rather than defining
  one universal native mechanism.

## Analysis

The sources independently show that a control's quality is a system property:
visual recipes, state coverage, semantic behavior, focus, input, accessibility,
content, adaptation, and resource cost must agree. A route that maximizes exact
platform appearance can narrow customization or portability. A portable drawn
route can provide consistent ownership and theming but must earn usability and
accessibility through an explicit corpus and review.

This evidence supports evaluating ADR-0001's two families. The family boundary
itself is a product decision and still needs EXP-0001, platform probes, and
EXP-0010 evidence. It does not require Fenestra to expose Qt, Fluent, GNOME, or
Slint terminology, values, pixels, or internal trees.

## Counterevidence and limitations

- The sources describe different products and contain normative guidance, not a
  controlled user study of Fenestra.
- A Fenestra design can still be unattractive or unfamiliar even if it follows
  a token and state architecture.
- Platform conventions conflict and evolve; adaptation inputs and review
  snapshots must be versioned.

## Architecture impact

- Keep Fenestra-drawn and hosted native controls explicit in type, composition,
  styling, semantics, diagnostics, and capability discovery.
- Evaluate shared typed tokens and immutable appearance recipes in EXP-0010.
- Include state, input, accessibility, high contrast, scaling, adaptive layout,
  memory, and relayout in the pass criteria; screenshots alone cannot pass.
