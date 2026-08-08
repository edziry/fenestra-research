# SRC-0131: Salsa incremental computation

Status: complete
Source tier: maintained source code and project documentation
Publisher: Salsa project contributors
Declared package version: 0.28.2
Version: commit 3c5786ab320c3d7c06844110c4c266aa67a2012f
Snapshot date: 2026-08-07
Accessed: 2026-08-07
License: MIT OR Apache-2.0
URLs:

- https://github.com/salsa-rs/salsa/blob/3c5786ab320c3d7c06844110c4c266aa67a2012f/book/src/reference/algorithm.md
- https://github.com/salsa-rs/salsa/blob/3c5786ab320c3d7c06844110c4c266aa67a2012f/book/src/overview.md
- https://github.com/salsa-rs/salsa/blob/3c5786ab320c3d7c06844110c4c266aa67a2012f/Cargo.toml
- https://github.com/salsa-rs/salsa/blob/3c5786ab320c3d7c06844110c4c266aa67a2012f/LICENSE-APACHE
- https://github.com/salsa-rs/salsa/blob/3c5786ab320c3d7c06844110c4c266aa67a2012f/LICENSE-MIT

## Relevance

Salsa is a Rust candidate for dependency-tracked incremental recomputation of
pure derived data such as bounded computed-style or intrinsic calculations.

## Documented facts

- Salsa maintains a database revision that increments when an input is set.
- A tracked function memoizes its result and records tracked dependencies and
  the revisions when their values last changed.
- If dependencies remain unchanged in a later revision, Salsa returns the
  memoized result without re-executing the function.
- If recomputation produces the same value, backdating records that the output
  did not change so dependent computations can remain reusable.
- Durability groups inputs by expected change frequency and can avoid traversing
  individual dependency edges when only lower-durability inputs changed.
- The programming model assumes tracked computation is a deterministic function
  of its inputs and that input mutation occurs outside tracked computation.
- Interned values receive canonical IDs that support cheap copying and equality.

## Inferences for Fenestra

- Salsa can be evaluated for pure projections whose inputs and equality are
  explicit, including selected computed-style and intrinsic-size results.
- It should be compared with explicit dirty flags and full recomputation rather
  than assumed to own the mutable UI, frame scheduler, input, or renderer.
- Backdating may reduce downstream work when an input changes syntactically but
  preserves an equal derived value; equality and memo storage still have costs.

## Limitations

- UI layout, input routing, painting, native callbacks, and GPU submission
  contain mutation and side effects outside Salsa's pure-query model.
- The sources do not establish memory or latency under Fenestra tree shapes,
  mutation rates, or frame deadlines.
- Fine query granularity can add dependency edges, equality work, and retained
  memo state that a direct traversal may avoid.

## Follow-up

- Build a narrow Salsa variant for computed style or intrinsic measurement in
  EXP-0006 and record dependency, equality, allocation, and memory costs.
- Keep all side effects behind explicit committed-generation boundaries.
