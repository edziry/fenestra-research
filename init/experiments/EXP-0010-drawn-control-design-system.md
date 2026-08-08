# EXP-0010: Drawn-control design system

Status: proposed
Owner: unassigned
Questions: RQ-0041, RQ-0054
Primary requirements: REQ-WIDGET-001, REQ-DESIGN-001, REQ-STYLE-003,
REQ-A11Y-001 to REQ-A11Y-002, REQ-RESOURCE-001
Feasibility gates: FG-0001, FG-0002 partial, FG-0003 partial, FG-0004 partial,
FG-0005 partial, FG-0006 partial, FG-0010 partial
Decision: ADR-0001

## Hypothesis

A shared Fenestra-drawn control library can provide a coherent, accessible,
native-quality visual identity with bounded platform adaptation and complete
custom theming, without copying operating-system pixels, forking semantic
behavior, or storing a dynamic style object on every control.

## Control and state corpus

- Button, checkbox, radio group, toggle, slider, progress indicator, text input,
  scroll view, selectable list, menu or command surface, dialog, and popup.
- Rest, hover, focus-visible, pressed, selected, checked, disabled, validation,
  loading, and indeterminate states where applicable.
- Typography, iconography, spacing, density, shape, border, elevation, color,
  motion, and focus treatment.
- Light, dark, high-contrast, reduced-motion, coarse-input, and scale inputs.
- Keyboard, pointer, touch, pen, IME, and assistive-technology behavior.
- Side-by-side Fenestra-drawn and explicitly hosted native controls, preserving
  their real styling and composition differences.
- The hosted lane uses an actual named control technology selected in each
  platform manifest or records `unsupported`; Qt, Fluent, GNOME, and Slint style
  references cannot substitute for that fixture.

## Strategy lanes

1. One semantic behavior core plus immutable typed appearance recipes and theme
   tokens shared across instances.
2. Platform-adaptive defaults expressed through bounded environment inputs,
   tokens, and metrics rather than separate widget implementations.
3. A framework identity that remains consistent across platforms while adapting
   interaction conventions that affect usability or accessibility.
4. A fully custom application theme that replaces appearance without forking
   focus, input, semantics, lifecycle, or layout contracts.
5. Hosted native controls as an explicit interop lane, never a hidden fallback
   for a drawn control.

Compare selected maintained native and cross-platform design systems as design
references. Their pixels, private metrics, names, or platform resources are not
Fenestra compatibility contracts.

Documentary comparison inputs are SRC-0133 to SRC-0136 and FND-0036. Freeze the
exact reference versions used by a run; live design pages are not stable oracles.

## Dynamic cases

- Swap theme, density, contrast, scale, and reduced-motion inputs at runtime.
- Animate permitted visual and layout properties, then interrupt or cancel them.
- Resize labels, localize text, change direction, and exercise long or missing
  glyph content.
- Virtualize large control collections while preserving identity and semantics.
- Apply component-scoped overrides and a complete custom theme without reaching
  into private widget children.

## Measurements and review

- Shared style-program bytes, per-control instance bytes, computed-style bytes,
  allocations, cache behavior, and retained CPU and GPU memory.
- Style resolution, intrinsic measurement, relayout, scene update, raster, and
  animation cost for local state, local theme, and global theme changes.
- Binary and build contribution of the default library and optional themes.
- Contrast, focus visibility, target geometry, text scaling, semantic pattern,
  keyboard, touch, reduced-motion, and high-contrast conformance.
- Override coverage: tasks completed through public parts, tokens, variants, and
  properties versus tasks requiring a widget fork.
- Structured review by named designers and developers using the same scenarios,
  screenshots, interaction recordings, rubric, and written rationale.
- A versioned rubric defines objective state-completeness, consistency,
  accessibility, adaptation, and customization thresholds before the run.
- General usability or familiarity claims require task-based sessions with
  representative users. Without them, conclusions remain bounded to expert
  review and measured conformance rather than user preference.

Subjective preference alone cannot pass the experiment. A visually coherent
result that fails input, accessibility, memory, relayout, or customization gates
also fails.

## Success conditions

- The core control corpus has coherent defaults and complete declared states on
  each claimed environment.
- Platform adaptation changes only documented appearance or interaction inputs;
  it does not fork semantic identity or silently substitute hosted controls.
- A custom theme can materially change appearance without private-tree access or
  behavioral reimplementation.
- Theme and state data are shared and compact enough to meet ratified memory,
  build, binary, update, and relayout budgets.
- High contrast, reduced motion, text scaling, keyboard, touch, focus, and
  assistive-technology behavior pass the ratified corpus.
- Unsupported hosted-control composition or styling returns a truthful
  capability result.

## Artifacts

- Versioned control, state, theme, platform-input, and review corpora.
- Typed appearance recipe and token schemas with memory-layout reports.
- Fenestra default, platform-adaptive, and fully custom theme fixtures.
- Accessibility and interaction conformance results.
- Raw build, binary, style, relayout, render, allocation, and memory traces.
- Design-system finding and ADR input with rejected alternatives.
