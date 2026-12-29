---
name: performance-investigation
description: Investigate slowness, hangs, resource growth, or performance regressions by establishing a comparable workload and profiling evidence before recommending a fix. Use for a specific performance symptom or optimization request.
---

# Performance Investigation

Investigate the observed cost before choosing an implementation change. A refactor, smaller file count, passing build, or subjective impression does not establish a performance improvement.

## Scope and authority

Read the project's agent instructions, architecture and validation guidance. Record the checkout, revision, build configuration, relevant local edits, runtime and workload. Preserve unrelated changes. Investigation produces evidence and a recommended next step. It does not authorize source edits, data mutation, environment replacement, commits, or publication unless the active request already grants that authority.

## Establish a reproducible workload

State the user-visible symptom, affected workflow, and evidence that would count as improvement. Use an existing product budget when one exists. Choose a metric when it does not.

Record conditions that can change the result, including build mode, platform, hardware, data volume, content shape, window or device size, cache state, background activity, concurrency and exact interaction steps. Confirm that the runtime artifact matches the source being inspected.

Reproduce with the project's supported runtime or synthetic fixture. Capture a baseline with enough repetitions to distinguish variability from a useful effect. Report the aggregation and important outliers. If reproduction is blocked, state which conclusion remains unavailable.

## Profile and isolate the cost

Choose an instrument for the question. Consider CPU or main-thread work, layout and rendering, allocations, memory retention, storage and indexing, provider activity, network calls, scheduling, and update frequency. Record sampling limitations and profiling overhead.

Trace the measured hot path through real callers and dependencies. Separate an expensive operation from excessive repetition, broad invalidation, unnecessary serialization, contention or work performed on the wrong executor. Keep a short ranked hypothesis list. For each material hypothesis, record supporting evidence, a falsifying observation and the smallest safe experiment.

Test one variable at a time. Do not silently change data volume, logging, caching, build optimization, preferences or runtime conditions while claiming the baseline is comparable. Discard an experiment when its hypothesis is falsified. Do not declare an architectural defect from an unmeasured suspicion.

For UI symptoms, inspect interaction responsiveness as well as static output. For persisted or background work, include repeated operations, cancellation, recovery and settled resource use when relevant. Use synthetic values in retained traces and inspect artifacts for private data.

## Recommend the smallest justified next step

The result may be a narrow fix, more measurement, an architectural change, an external constraint, or no supported code change. Identify the actual owner and affected callers. Apply the project's relevant UI, state, service, concurrency, storage, security or validation guidance only when that boundary changes.

For an authorized optimization, use two independent gates. Compare equivalent before and after workloads for performance. Separately check correctness, ownership, lifecycle, authorization and persistence contracts. A full measurement gap makes the improvement unverified.

If the investigation produces a substantial implementation plan, use the project's independent plan-review procedure before dependent implementation when its risk policy requires it. The reviewer challenges measured evidence and proposed direction. It does not authorize implementation.

## Handoff

Report the symptom, workload, baseline conditions, commands or instruments actually used, measured findings, hypotheses and falsification results, recommended next step, checks performed, blocked evidence and remaining risks. Keep private traces and credentials out of the report. State whether temporary instrumentation was removed or intentionally retained.

This skill does not authorize unrelated cleanup, product-contract changes, live-data mutation, app replacement, commits, merges, pushes or publication.
