# SRC-0127: Flutter framework rendering pipeline

Status: complete
Source tier: maintained source code
Publisher: Flutter Authors
Version: commit 4ff86d444fb94c39c38111f4b9be649bb716dff7
Snapshot date: 2026-08-07
Accessed: 2026-08-07
License: BSD-3-Clause
URLs:

- https://github.com/flutter/flutter/blob/4ff86d444fb94c39c38111f4b9be649bb716dff7/packages/flutter/lib/src/rendering/object.dart
- https://github.com/flutter/flutter/blob/4ff86d444fb94c39c38111f4b9be649bb716dff7/packages/flutter/lib/src/rendering/layer.dart
- https://github.com/flutter/flutter/blob/4ff86d444fb94c39c38111f4b9be649bb716dff7/packages/flutter/lib/src/scheduler/binding.dart
- https://github.com/flutter/flutter/blob/4ff86d444fb94c39c38111f4b9be649bb716dff7/LICENSE

## Relevance

Flutter supplies a maintained example of phased invalidation, relayout and
repaint boundaries, retained layer ownership, and coalesced frame requests.

## Documented facts

- PipelineOwner flushes layout, compositing bits, paint, and semantics in a
  defined order.
- Dirty relayout boundaries are sorted from shallowest to deepest before layout.
  Dirty repaint boundaries are sorted from deepest to shallowest before paint.
- markNeedsLayout returns when an object is already dirty. Otherwise it queues a
  relayout boundary or propagates to a parent whose layout depends on it.
- parentUsesSize records whether a parent's layout depends on child layout and
  therefore whether child invalidation must reach the parent.
- markNeedsPaint queues an established repaint boundary or propagates to its
  parent. A composited-layer property can update without repainting children.
- Painting records commands into picture layers and constructs composited
  layers rather than requiring every render object to paint independently to
  the final target.
- Layers retain graphics resources while LayerHandle references exist and
  dispose their EngineLayer or Picture resources when the last handle releases.
- scheduleFrame returns if a frame is already scheduled or frames are disabled,
  then delegates scheduling to the platform dispatcher.
- Forced scheduling is documented as a higher-battery-cost path that should not
  replace ordinary frame scheduling.

## Inferences for Fenestra

- Separate queues and directional processing by phase are candidates for typed
  invalidation and mutation coalescing.
- Relayout and repaint boundaries should be measurable policy points because
  they can trade reduced work for extra retained state and composition.
- Layer-handle ownership informs CPU-side retention but does not replace GPU
  submission-completion tracking.

## Limitations

- Flutter's object, layer, and scheduler contracts are coupled to its framework
  and engine and are not a compatibility requirement for Fenestra.
- Source structure does not establish the best boundary placement or queue
  representation for Fenestra workloads.
- Coalescing requests does not by itself bound submissions, renderer mailboxes,
  retained memory, or work triggered during a frame.

## Follow-up

- Compare shallow layout and deep paint processing with a full traversal.
- Trace mutations that arrive before scheduling, during frame construction, and
  while presentation is delayed.
