# SRC-0134: Fluent 2 design tokens and control guidance

Status: complete
Source tier: official versioned design-system source and documentation
Publisher: Microsoft
Version or publication date: @fluentui/react-components 9.74.5, source commit
ed4755ccac221940831ae809959b73f14c6273ec
Accessed: 2026-08-07
URLs:

- https://github.com/microsoft/fluentui/releases/tag/%40fluentui%2Freact-components_v9.74.5
- https://github.com/microsoft/fluentui/blob/ed4755ccac221940831ae809959b73f14c6273ec/docs/architecture/design-tokens.md
- https://github.com/microsoft/fluentui/blob/ed4755ccac221940831ae809959b73f14c6273ec/packages/react-components/react-theme/library/README.md
- https://github.com/microsoft/fluentui/blob/ed4755ccac221940831ae809959b73f14c6273ec/packages/react-components/react-button/stories/src/Button/ButtonAccessibilitySpec.mdx
- https://github.com/microsoft/fluentui/blob/ed4755ccac221940831ae809959b73f14c6273ec/packages/react-components/react-button/stories/src/ToggleButton/ToggleButtonAccessibility.md
- https://github.com/microsoft/fluentui/blob/ed4755ccac221940831ae809959b73f14c6273ec/apps/public-docsite-v9/src/Concepts/Accessibility/AccessibleExperiences.mdx
- https://github.com/microsoft/fluentui/blob/ed4755ccac221940831ae809959b73f14c6273ec/apps/public-docsite-v9/src/Concepts/Accessibility/AccessibleComponents.mdx

Readable live Fluent 2 pages inspected as supplementary context:

- https://fluent2.microsoft.design/design-tokens
- https://fluent2.microsoft.design/components/web/react/core/button/usage
- https://fluent2.microsoft.design/accessibility

## Relevance

Fluent 2 documents how one maintained design system uses semantic tokens rather
than hardcoded values and combines theming, component behavior, interaction
states, accessibility, and adaptive layout. It is a design reference for
EXP-0010, not a Fenestra API or visual compatibility target.

## Documented facts

- The versioned architecture document uses tokens instead of hardcoded values
  and separates color, spacing, radius, typography, stroke, shadow, duration,
  and easing categories.
- Its theme examples cover light, dark, Teams, and high-contrast variants; the
  theme library also supports a custom brand ramp.
- The versioned button accessibility material distinguishes Button, Compound,
  Menu, Split, and Toggle contracts rather than treating appearance as the
  complete control model.
- A persistent toggle state must not rely on color alone; the guidance calls for
  an additional accessible visual distinction.
- The accessibility material covers mouse, touch, keyboard, screen readers,
  semantics, focus, contrast, high contrast, and zoom or reflow.

## Inferences for Fenestra

- Shared typed semantic tokens and brand-derived themes are credible candidates
  for compact styling, but Fenestra still needs typed ownership, invalidation,
  and memory measurements.
- A design-system corpus must test semantics, state transitions, input, focus,
  accessibility, content, and adaptive layout alongside pixels.
- High contrast and scaling are environment inputs that can change layout and
  paint; they cannot be reduced to a static color palette.

## Limitations

- The inspected component implementation is for Fluent's web React family and
  does not prove native Windows or Linux integration.
- The live `fluent2.microsoft.design` pages expose no public source revision.
  The claims above therefore rely on the pinned official Fluent UI repository
  release; live wording is not a frozen decision oracle.
- Fluent terminology, token names, values, and pixels are not Fenestra
  compatibility contracts.
- Normative design guidance does not establish Fenestra performance, memory,
  accessibility conformance, or user preference.

## Follow-up

- Use semantic tokens, brand-derived themes, and the complete control-state
  corpus as EXP-0010 comparison lanes.
- Version Fenestra's own accessibility, reflow, theme, and state oracles.
