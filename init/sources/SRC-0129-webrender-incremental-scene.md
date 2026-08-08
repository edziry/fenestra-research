# SRC-0129: WebRender incremental scene and hit testing

Status: complete
Source tier: maintained source code
Publisher: Servo project contributors
Declared package version: 0.62.0
Version: commit e1c924ebad9ffdfe8c8c606aba77eb3f888c396a
Snapshot date: 2026-08-07
Accessed: 2026-08-07
License: MPL-2.0
URLs:

- https://github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888c396a/webrender/src/tile_cache.rs
- https://github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888c396a/webrender/src/scene_builder_thread.rs
- https://github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888c396a/webrender/src/hit_test.rs
- https://github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888c396a/webrender/src/render_task_graph.rs
- https://github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888c396a/webrender/Cargo.toml
- https://github.com/servo/webrender/blob/e1c924ebad9ffdfe8c8c606aba77eb3f888c396a/LICENSE

## Relevance

WebRender is a mature reference for retained tiles, scene-build separation,
interning, immutable per-frame render tasks, and frame-consistent hit testing.

## Documented facts

- TileCacheConfig contains the information needed to construct the next scene
  while retaining tiles from the previous frame.
- Dirty-rectangle tracking handles changes within cache slices and scrolling
  regions.
- MAX_CACHE_SLICES is twelve. Its source comment explicitly calls the threshold
  arbitrary and ties it to assumed GPU-memory and composition overhead.
- The scene builder chooses scroll roots using heuristics intended to reduce
  invalidations during scrolling.
- Interners share clips, primitives, and pictures between display lists so GPU
  cache handles can remain valid and comparisons can occur during scene build.
- Hit-testing spatial data is copied from the spatial tree so it remains
  consistent with the currently rendered frame while another frame is built.
- The inspected hit tester checks items in reverse order and then applies exact
  rectangle, transform, and clip tests; it is not an R-tree query.
- RenderTaskGraph is built once per frame and then treated as immutable. Its
  passes track when intermediate surfaces can return to a render-target pool.

## Inferences for Fenestra

- Frame-consistent hit-test snapshots and interned immutable scene records are
  bounded candidates independent of browser DOM or CSS compatibility.
- A reverse-order hit-test walk is a credible baseline that spatial indexes must
  beat after including their update cost.
- Intra-frame render-target reuse and post-submission GPU retirement are
  different lifecycle problems.

## Limitations

- WebRender serves browser display lists and imports browser-specific scene,
  clipping, scrolling, and resource requirements.
- Its tile and slice heuristics do not establish Fenestra crossover values.
- The source does not imply that Fenestra should implement DOM, navigation,
  JavaScript, web APIs, or general browser CSS behavior.

## Follow-up

- Compare retained tiles, retained display-list segments, and full redraw using
  Fenestra fixtures.
- Test hit-test snapshot publication and reverse traversal against candidate
  indexes under static, dynamic, sparse, and overlapping scenes.
