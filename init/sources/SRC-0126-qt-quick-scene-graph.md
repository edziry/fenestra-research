# SRC-0126: Qt Quick scene graph invalidation and rendering

Status: complete
Source tier: maintained project documentation and source code
Publisher: The Qt Company and Qt Project contributors
Documentation version: Qt 6.11.1, with renderer details from Qt 6.8.8
Source version: commit 0d889348768b9f1db8198b5809a9e4c4f440b694
Snapshot date: 2026-08-07
Accessed: 2026-08-07
License: LicenseRef-Qt-Commercial OR LGPL-3.0-only OR GPL-2.0-only OR
GPL-3.0-only for the inspected QSGNode source
URLs:

- https://doc.qt.io/qt-6/qsgnode.html
- https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html
- https://doc.qt.io/qt-6.8/qtquick-visualcanvas-scenegraph-renderer.html
- https://doc.qt.io/qt-6.8/qsgrendernode.html
- https://github.com/qt/qtdeclarative/blob/0d889348768b9f1db8198b5809a9e4c4f440b694/src/quick/scenegraph/coreapi/qsgnode.h
- https://github.com/qt/qtdeclarative/blob/0d889348768b9f1db8198b5809a9e4c4f440b694/src/quick/scenegraph/coreapi/qsgrendernode.h

## Relevance

Qt Quick provides a maintained retained scene graph, typed dirty-state model,
threaded rendering sequence, and documented partial-update constraints.

## Documented facts

- A QSGNode tree is a complete description of a frame and does not retain
  references back to the QQuickItem objects that populated it.
- Geometry nodes render according to scene-graph order.
- DirtyStateBit distinguishes matrix, node addition, node removal, geometry,
  material, opacity, and blocked-subtree changes.
- Mutating node methods commonly mark the corresponding dirty state, while
  custom mutations must call markDirty with accurate flags.
- QSG classes have render-thread affinity. The threaded loop synchronizes
  changed UI items into scene nodes before processing and recording draw calls.
- BoundedRectRendering promises that custom drawing stays within its reported
  rectangle. The software backend can keep its partial-update path only when
  every custom render node provides this guarantee.
- An unbounded custom render node causes the software backend to use fullscreen
  updates instead of partial-update optimizations.
- The default renderer retains geometry on the GPU and documents that even
  unique frames uploaded from scratch can perform well.
- The renderer deliberately omits general CPU-side viewport clipping and
  occlusion detection because that bookkeeping would also cost applications
  whose scenes already avoid unnecessary content.

## Inferences for Fenestra

- Typed dirty causes and render boundaries are candidates for Fenestra's
  internal protocol, not evidence that Qt's exact flags are sufficient.
- Custom drawing needs a conservative bounds contract. Unknown bounds require a
  correctness-preserving full-damage path.
- Retention and CPU culling should be evaluated independently because either
  optimization can cost more than the work it avoids.

## Limitations

- Qt's node types, renderer, threading, and licensing are not Fenestra's public
  API or dependency decision.
- The documentation does not provide crossover values for Fenestra workloads,
  renderer backends, adapters, or native presentation paths.
- The partial-update example specifically describes Qt's software backend and
  does not prove partial presentation support on every target.

## Follow-up

- Reproduce typed dirty states, bounded and unbounded drawing, retained
  geometry, and full redraw in EXP-0001 and EXP-0006.
- Record the cost of culling, dirty propagation, batching, and upload rather
  than assuming every retained optimization is beneficial.
