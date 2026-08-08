# SRC-0135: Slint compiled language and reactive runtime

Status: complete
Source tier: maintained project documentation and source
Publisher: Slint project contributors
Declared package version: 1.17.1
Version: commit cf62c975c311e7036d599ed8ed0b7e6a8386a934
Snapshot date: 2026-08-07
Accessed: 2026-08-07
Rust version: 1.92
Framework license: GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR
LicenseRef-Slint-Software-3.0; exact file and distribution review required
URLs:

- https://github.com/slint-ui/slint/blob/cf62c975c311e7036d599ed8ed0b7e6a8386a934/Cargo.toml
- https://docs.slint.dev/latest/docs/rust/slint/
- https://docs.slint.dev/latest/docs/rust/slint_build/fn.compile
- https://docs.slint.dev/latest/docs/rust/slint/macro.slint
- https://docs.slint.dev/latest/docs/slint/guide/language/concepts/reactivity/
- https://docs.slint.dev/latest/docs/slint/reference/std-widgets/style/
- https://github.com/slint-ui/slint/blob/cf62c975c311e7036d599ed8ed0b7e6a8386a934/api/rs/slint/lib.rs
- https://github.com/slint-ui/slint/blob/cf62c975c311e7036d599ed8ed0b7e6a8386a934/api/rs/build/lib.rs
- https://github.com/slint-ui/slint/blob/cf62c975c311e7036d599ed8ed0b7e6a8386a934/api/rs/macros/lib.rs
- https://github.com/slint-ui/slint/blob/cf62c975c311e7036d599ed8ed0b7e6a8386a934/docs/astro/src/content/docs/guide/language/concepts/reactivity.mdx
- https://github.com/slint-ui/slint/blob/cf62c975c311e7036d599ed8ed0b7e6a8386a934/docs/astro/src/content/docs/reference/std-widgets/style.mdx
- https://github.com/slint-ui/slint/blob/cf62c975c311e7036d599ed8ed0b7e6a8386a934/LICENSE.md

## Relevance

Slint is a maintained Rust UI comparison control that combines external markup,
inline macro authoring, generated Rust, property dependency tracking, and
compile-time-selectable widget styles. These boundaries closely test several
Fenestra authoring hypotheses without selecting Slint as the implementation.

## Documented facts

- Slint accepts inline markup through `slint!`, external `.slint` files compiled
  in a Cargo build script, or dynamic loading through a separate interpreter
  API.
- The inline and build-script routes translate markup into Rust code and expose
  generated Rust component structures and property or callback functions.
- The build API compiles an external `.slint` file into generated Rust under the
  Cargo build output directory.
- Inline markup passes through Rust tokenization and therefore has documented
  syntax limitations that standalone `.slint` files do not share.
- Property bindings register dependencies for values read during evaluation.
  A changed property notifies dependencies and marks dependent bindings dirty.
- Binding evaluation is lazy, and the compiler enforces purity in binding and
  other pure contexts.
- Slint provides compile-time-selectable widget styles. Its documentation says
  that named styles follow or emulate specified design systems, while the Qt
  style renders widgets using Qt. The `native` alias maps to different style
  selections by platform, and the Qt style requires Qt.
- The framework and language tooling are triple licensed. The royalty-free
  route has use and disclosure conditions, GPLv3 has reciprocal obligations,
  and a commercial route is also available.

## Inferences for Fenestra

- A shared external-file and inline-macro authoring model that produces Rust AOT
  artifacts is demonstrably implementable in a maintained Rust UI project.
- Shared semantics do not imply byte-for-byte grammar parity: host-language
  tokenization can force explicit inline restrictions and parity tests.
- Direct dependency tracking with pure derived bindings is a credible reference
  lane for Fenestra's typed slots, but it does not answer structural identity,
  keyed reconciliation, transaction ordering, memory, or relayout cost.
- Slint should be used as an architectural and workflow control. Adoption would
  import language, runtime, renderer, widget, licensing, and distribution
  contracts that must be assessed against Fenestra's ownership boundary and
  deliberately bounded.

## Limitations

- Documentation establishes behavior and API shape, not performance under
  Fenestra's high-churn, large-tree, rich-graphics, or relayout workloads.
- Slint's production runtime, generated representation, and style system are not
  proven to match Fenestra semantics or two-family control boundary.
- Rendered `latest` documentation is included for convenience and can move;
  decision use must rely on the immutable source URLs, pinned features, license
  route, and reproduced dependency graph.

## Follow-up

- Add a pinned Slint 1.17.1 comparison fixture at the recorded commit and Rust
  version to EXP-0007 for diagnostics, build time, generated artifacts,
  reactive fanout, memory, and source mapping.
- Include standalone versus inline lexer differences in the parity corpus.
- Complete license, features, dependencies, binary, and replacement analysis
  before considering any reuse.
