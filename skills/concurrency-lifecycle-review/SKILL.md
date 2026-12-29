---
name: concurrency-lifecycle-review
description: Review asynchronous workflows, task ownership, isolation, cancellation, stale results, accepted work, and shutdown or replacement behavior. Use for background work, search, loading, account or session changes, retries, and lifecycle changes. Skip incidental use of an unchanged asynchronous dependency.
---

# Concurrency and lifecycle review

Review the affected workflow before implementation and recheck it at handoff. Read project `AGENTS.md`, product requirements, architecture documentation, and validation guidance. Scope the review to the changed operation, its owner, and its callers.

## Trace execution and ownership

For each operation, identify who accepts it, owns its task, tracks completion, can cancel or retire it, and publishes its result. Record actor or executor isolation and the mutable state protected by it. Capture the identity at admission, such as account, session, item, selection, request, generation, or storage revision.

Mark when the system promises to complete an operation independently of the caller. Walk each suspension point where another operation can change the assumptions. Trace where results commit to persistence or publish to presentation, and how obsolete results are rejected. Include failure, caller cancellation, window or screen closure, account or session replacement, retry, process shutdown, and restart.

Async syntax does not prove that work leaves the UI executor. Inspect the actual callee and inherited isolation. Require an explicit safety argument for bypassing isolation checks or using detached work and blocking waits. Explain each affected unstructured task's owner, lifetime, error path, completion observation, and cleanup.

## Review ordering and cancellation

Revalidate mutable assumptions after suspension before publishing or committing. Use existing generation, identity, admission, transaction, and retirement mechanisms before adding parallel bookkeeping.

Cancellation signals a request to stop. Do not assume that it stops an accepted provider request, undoes a durable write, or prevents a late completion. Reject obsolete presentation while preserving accepted-work completion and recovery guarantees.

Check for self-waiting drains, work admitted during retirement, double completion, duplicate retries, lock or actor cycles, capacity released before work actually returns, and state published after its owner has been replaced. Keep durable work out of a short-lived view or request lifetime unless the contract explicitly requires that behavior.

Keep task keys tied to real input or operation identity. Do not key work to transient loading state or progress values that can cause avoidable cancellation and restart.

## Exercise adversarial ordering

Use controlled continuations, barriers, clocks, or existing test doubles. Do not use sleeps as synchronization. Select the cases relevant to the changed workflow.

- Start A, start B, finish B, then finish A. The older result must not replace B.
- Change selection, account, session, or generation while a load is suspended. The old completion must not populate the new owner.
- Cancel or close the caller after work is accepted. Completion must follow the accepted-work contract without duplicate effects or lost writes.
- Close admission and drain earlier work during removal or shutdown. The owner must not await itself, and new work must be rejected according to the contract.
- Fail a request or make a dependency ignore cancellation. Retry, recovery, and capacity accounting must remain correct.

Use synthetic fixtures for destructive or failure tests. Do not execute live mutations without action-specific authorization.

## Handoff

Report the operation owner, isolation, captured identity, stale-result guard, cancellation and accepted-work contract, affected entrypoints, checks actually run, results, and unverified behavior. Compiler success does not prove runtime ordering. Performance claims require comparable measurements.

Use a storage review for durable lifecycle changes, a presentation or MVVM review for screen state, and a service or architecture review when ownership changes. Share evidence instead of repeating the same audit.

This review provides recommendations. It does not authorize concurrency rewrites, changed product semantics, live mutations, commits, merges, or publication.
