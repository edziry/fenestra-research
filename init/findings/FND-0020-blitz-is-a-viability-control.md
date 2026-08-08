# FND-0020: Blitz is a viability control, not a production baseline

Status: complete
Questions: RQ-0003, RQ-0007, RQ-0008, RQ-0009, RQ-0037
Platform scope: cross-platform architecture
Confidence: high

## Statement

Blitz demonstrates one Rust-native integration of HTML parsing, DOM state,
Stylo, Taffy, Parley, painting, and accessibility. Its explicit pre-alpha and
not-for-applications warning makes it suitable as a feasibility and scope
control, not as Fenestra's production baseline.

## Evidence

- SRC-0111 records the modular Blitz architecture and its DOM, style, layout,
  text, paint, shell, networking, and accessibility boundaries.
- SRC-0111 records the project's pre-alpha label and explicit recommendation not
  to build applications with it.
- SRC-0111 records a beta package whose VCS source has no matching repository
  release tag and a cross-platform accessibility component with its own warning.

## Analysis

Blitz can answer whether a representative HTML-like and CSS-like fixture is
technically achievable with existing Rust components. It can also expose the
cost of general HTML, DOM, and Stylo semantics that Fenestra intends to bound.
Feature overlap alone is not maintenance, stability, or product-readiness
evidence.

## Counterevidence and limitations

- Blitz may mature during Fenestra research.
- A focused subset of its packages may have a different risk profile than the
  full stack.
- No shared Fenestra fixture or measurement has run against the recorded commit.

## Architecture impact

- Use Blitz as a control in scope, behavior, and integration comparisons.
- Pin the package VCS commit for reproducibility.
- Require a separate, evidence-backed production dependency decision before any
  Blitz package enters a baseline architecture.
