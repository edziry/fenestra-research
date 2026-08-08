# FND-0003: Taffy does not decide the Fenestra style model

Status: complete
Questions: RQ-0007, RQ-0008, RQ-0009
Platform scope: cross-platform layout
Confidence: high

## Statement

Taffy is a credible candidate for selected CSS-derived layout algorithms, but
adopting it would not decide Fenestra's grammar, selectors, cascade, inheritance,
computed values, pseudo-states, invalidation, text formatting, painting, or
scrolling contracts.

## Evidence

- SRC-0004 documents Taffy as a reusable layout library implementing Block,
  Flexbox, and Grid with explicit style inputs and layout computation.
- The inspected source does not claim the broader style and UI engine
  responsibilities listed in this finding.

## Analysis

The public Fenestra style contract must be chosen before treating a Taffy mapping
as complete. A conformance corpus should drive the mapping rather than exposing
Taffy structures directly by default.

## Counterevidence and limitations

- Taffy's lower-level integration traits and cache behavior require deeper source
  inspection.
- This finding does not decide whether Fenestra needs Block, Flexbox, Grid, or all
  three.

## Architecture impact

- Separate style resolution from layout-engine data.
- Compare bounded custom style resolution with deeper Stylo or Blitz reuse.
