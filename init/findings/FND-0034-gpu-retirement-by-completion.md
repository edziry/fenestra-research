# FND-0034: GPU retirement depends on observed completion

Status: complete
Questions: RQ-0019, RQ-0021, RQ-0035, RQ-0036
Platform scope: GPU resource lifecycle
Confidence: high

## Statement

Resources referenced by submitted GPU work remain live until that work is known
to be complete. CPU ownership, cache eviction eligibility, and a fixed number of
elapsed frames do not independently establish safe destruction or reuse.

## Evidence

- SRC-0002 records that wgpu ActiveSubmission retains command state and resource
  trackers until the device fence reaches the submission index.
- SRC-0002 records ordered lifetime triage, deferred mapping, work-done callback
  ordering, and the requirement to drive cleanup through submission or polling.
- SRC-0130 records separate Graphite cache states for budgeted, purgeable, and
  non-purgeable resources and LRU ordering.
- SRC-0127 records retained layer handles, which protect framework resources but
  do not claim to be GPU fence completion.

## Analysis

A renderer can mark an unused cache entry as evictable while keeping its backing
allocation in a deferred-retirement queue keyed by the latest submission that
used it. Completion then permits actual destruction or pool reuse. These states
need independent byte counts and bounds so slow GPU progress cannot create
unbounded retired memory.

## Counterevidence and limitations

- The safe completion primitive and threading rules differ by abstraction and
  native backend.
- Waiting synchronously for every submission would be safe but can stall the UI
  and destroy throughput.
- wgpu's implementation does not choose Fenestra's in-flight, cache, or retired
  byte budgets.

## Architecture impact

- Key deferred destruction and reuse to observed completion, not frame age.
- Keep callbacks short and perform bounded cleanup under renderer ownership.
- Fault-test delayed completion, device loss, resize churn, and shutdown in
  EXP-0001 and scale resource pressure in EXP-0006.
