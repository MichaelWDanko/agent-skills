---
name: principal-plan-review
description: Provide an independent, read-only review of a substantial implementation plan before coding begins. Use when an independent plan review is requested or required for substantial features, cross-cutting refactors, data migrations, high-risk operations or substantial performance fixes.
---

# Principal plan review

Use this skill to obtain independent technical scrutiny before dependent implementation. The review examines the problem, current source, requirements, plan, risks, reuse, migration, lifecycle, retirement and validation. It produces advice. It does not authorize implementation, product changes, live-data mutation, commits or publication.

## Decide whether the gate applies

Use the review for substantial features, cross-cutting refactors, persistent format or schema changes, material concurrency or accepted-work changes, recovery changes, authorization or trust-boundary changes, and substantial implementation plans produced by performance investigations. Use it when the user explicitly requests it.

Routine copy, documentation and narrow low-risk changes skip independent review by default. Follow the applicable project and user review policy. Judge risk by affected behavior and contracts.

If you are already the assigned reviewer, inspect the brief and relevant source, then return findings. Never launch another reviewer. As the primary agent, use one independent subagent with its own context by default. Keep a request to critique a plan yourself distinct from a request for independent review.

## Preserve roles and authority

- The primary agent owns the problem framing, plan, decisions, implementation, cleanup and actual validation.
- The principal reviewer is an independent, read-only advisor. It inspects the real source and reports evidence, uncertainty and recommendations. It must not edit, implement, commit, merge, publish, mutate live data or launch shared environments. Suggest tests and measurements. Do not run builds or tests with side effects unless separately authorized.
- The user retains product, scope, authorization and exception decisions.

Do not frame the review as an approval request. Ask the reviewer to derive requirements, risks and the simplest plausible approach from the original problem and source before comparing the proposed plan.

## Prepare a bounded brief

Give the reviewer the original request, desired outcome, acceptance criteria, constraints, non-goals, source checkout and revision, relevant local edits, governing requirements, applicable project guidance, proposed plan, evidence and open decisions. Include reproducible baseline evidence for performance claims. Provide paths to actual relevant source. Exclude secrets, credentials, private records and unnecessary diagnostics.

Keep the brief bounded. Choose only the review dimensions that the changed behavior needs. Combine overlapping evidence instead of commissioning duplicate audits.

## Select an independent reviewer

Before launch, follow [reviewer selection](references/reviewer-selection.md). Wait for the user's verified choice unless already settled or explicitly delegated for this plan. If independent review is required and unavailable, pause dependent implementation for an alternative or explicit waiver. Continue unrelated authorized work. Record a waiver as a waiver.

## Ask for an independent assessment

Inspect current requirements, representative callers, tests and applicable project review criteria before judging the plan. Check that it meets the following conditions where relevant.

- solves the actual problem simply, comparing a concrete alternative when the plan adds complexity
- reuses appropriate owners and components without forwarding layers, duplicate state or speculative abstractions
- preserves dependency direction, state identity, independent windows, accepted-work lifetimes, cancellation, authorization and persistent contracts
- includes necessary callers, tests, wiring, compatibility, recovery and retirement of superseded code
- separates measured performance findings from hypotheses and proposes comparable evidence
- tests the actual failure paths rather than only compiling or exercising implementation details

Material findings need source or requirement evidence, a concrete consequence and the narrowest correction or experiment. Mark unsupported possibilities as hypotheses or missing evidence. A finding that no material concern exists is valid.

## Classify and resolve findings

Separate material findings into the following categories. Omit empty sections and trivial nits. State what you inspected and what remains unknown.

- **Blockers** are evidenced correctness, safety, contract or feasibility problems that must be resolved before dependent implementation.
- **Worthwhile improvements** reduce material risk or complexity without blocking the plan.
- **Optional preferences** are nonblocking choices.
- **Missing evidence** states what remains unknown, confidence and the smallest useful investigation.

The primary agent checks each material finding against current source, accepts, rejects or defers it with a short reason, and revises the plan when needed. Resolve evidenced blockers before dependent work. Escalate unresolved blockers to the user with evidence and options. Deferring a blocker cannot clear it. Do not iterate until agents agree or add complexity to satisfy preferences.

Default to one review and one plan revision. Re-review only an unresolved blocker or materially changed direction. Read [exceptional peer input](references/peer-input.md) before using an additional peer. Additional peers require a specific unresolved material disagreement or an explicit user request.

## Handoff

Record the review scope, independent reviewer and actual configuration when known, material findings and dispositions, revised decisions, unresolved risks, and whether implementation is authorized. Compare the eventual diff with the reviewed decisions. Re-review a materially changed high-risk direction. Use the project's validation procedure for tests, measurements, runtime checks and retirement. Review results never substitute for those checks.
