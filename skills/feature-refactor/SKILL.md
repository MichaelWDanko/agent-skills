---
name: feature-refactor
description: Coordinate a behavior-preserving refactor that changes ownership, consolidates implementations, or replaces a feature structure. Use for an explicitly authorized structural change or a review of a proposed refactor.
---

# Feature Refactor

Keep the refactor bounded, preserve approved behavior and retire code made obsolete by the change. A review request produces recommendations and does not authorize edits.

## Establish the preservation contract

Read the project's agent instructions, product requirements, architecture and validation guidance. Record the checkout, revision, existing edits and feature boundaries. State the requested result, non-goals, affected entrypoints and behaviors that must remain unchanged.

Trace the complete feature through presentation, state, domain logic, services, providers, storage, composition, tests and alternate entrypoints such as automation or protocol adapters. Identify authoritative state, task ownership, authorization, persisted identities and compatibility requirements. Use existing tests to identify intended contracts. Only report a test as passed after observing its result.

For authorized implementation, run impact-appropriate baseline checks and add characterization or regression coverage for risky behavior where practical. For review only, identify the evidence needed and flag any unverified baseline. Resolve product-contract conflicts before dependent edits. Do not turn an existing defect into a new requirement.

## Choose the target ownership

Compare the current design with a concrete target and one realistic future change. Identify the update sites that would change in each design. Prefer an existing cohesive owner when it can safely own the complete workflow. Introduce a separate component only for a concrete benefit such as independent state or lifetime, distinct dependencies or failure handling, meaningful reuse, or a useful testing boundary.

Preserve real boundaries around presentation, business operations, authorization, transactions, cancellation, accepted work, recovery and persistence. Do not add a forwarding layer, protocol, ViewModel, service or shared mutable state only to satisfy a pattern. Keep differences explicit where variants share a workflow.

If the goal is performance, investigate the measured cost first with a performance-investigation workflow. Structural consolidation alone does not prove faster behavior.

## Plan replacement and retirement together

For every material replacement, name the old entrypoints, types, state and registrations, the new owner, affected callers, tests, configuration and documentation. Check factories, dynamic registrations, feature flags, scripts, build references, previews and external or persisted contracts. A no-reference search alone does not prove code is obsolete.

Retire superseded implementations, callers, helpers, state, imports, flags, tests and build references in the same complete slice when they are no longer required. Retain an old path only for an identified active caller, test seam, migration or compatibility contract. A temporary transition needs an explicit retirement condition. Do not delete stored data or weaken a failing contract assertion to make a check pass.

Before dependent implementation, apply any independent read-only plan review required by the project or user for substantial or high-risk work. The primary agent retains decisions and resolves evidenced blockers. Coordinate only the reviews the new design needs. Check component reuse for a shared control, state ownership for a binding, workflow ownership for a new service, cancellation for a task, and compatibility for a persisted identity. Apply available specialist skills or the corresponding local guidance. Share the caller trace and return one summary.

## Implement and verify

When implementation is authorized, update the common owner and necessary callers, tests, wiring and documentation together. Recheck ownership as the design changes. Verify that active callers reach the intended owner and that retained compatibility code has an evidenced reason.

Validate behavior and structure separately. Use focused and broader checks in proportion to impact. Include failure, cancellation, retry, recovery, migration, accessibility or alternate-entrypoint cases when relevant. Re-run affected checks after retirement. Report local, runtime, live-provider, publication and user-testing evidence separately.

## Handoff

Report the target ownership, behavior preserved, changes made, obsolete paths removed, paths retained with reasons, exact checks and results, material deviations from the plan, blocked evidence and remaining risks. Leave changes in the requested Git state. This skill does not authorize product-contract changes, live mutations, commits, merges, pushes or publication beyond existing authorization.
