---
name: data-storage-review
description: Review changes that store, retrieve, index, migrate, retain, or delete durable data. Use for database schemas, queries, indexes, persistence APIs, migrations, recovery, and cache boundaries. Keep the review proportional and do not inspect private stores or mutate live data without authorization.
---

# Data storage review

Review the affected storage workflow before implementation and recheck it at handoff. Use project `AGENTS.md`, product requirements, architecture documentation, and validation guidance as the authoritative local sources. Locate the actual storage owner and its callers instead of inferring behavior from filenames.

## Route the review

Trace the changed operation from each relevant entrypoint through the application or domain owner to the storage implementation. Record the affected data, identity and scope, expected scale, authorization boundary, and behavior that must remain correct. Separate authoritative records from derived caches and indexes. A name such as `cache` does not prove that its contents are disposable.

- For changed queries, search, indexes, pagination, or scale-sensitive access, read [query and index fitness](references/query-and-index.md).
- For changed writes, representations, identities, migrations, deletion, retention, transactions, or recovery, read [persistence and recovery](references/persistence-and-recovery.md).
- Read both references for persisted index changes and whenever access and durability overlap. For a narrow query or write, check only the relevant evidence.
- For SwiftData model or index changes, also read [SwiftData upgrades](references/swiftdata.md). For SQLite plans or full-text search, consult [SQLite queries](references/sqlite.md).

Use a service or architecture review when ownership changes. Use a concurrency review when admission, draining, isolation, cancellation, or accepted work changes. Share evidence across reviews instead of producing duplicate audits.

## Trace the durable contract

Inspect persisted entity and type identities, attribute names and types, relationships, deletion rules, encoded keys and enum values, version markers, provider identifiers, account or tenant scope, and compatibility claims as applicable. Source-level renaming does not establish compatibility.

Trace save and transaction boundaries, read-after-write behavior, error propagation, journal or checkpoint advancement, publication, and restart recovery. Identify partial progress that must remain retryable. Check model-context, connection, executor, and actor ownership before values cross an isolation boundary.

Keep stored identities and formats stable unless a scoped migration requires change. Define supported starting versions, transformation, validation, interruption behavior, failure recovery, and any downgrade limitation. Preserve pending actions, drafts, queues, attachments, shared references, and other accepted work according to their contracts.

Never reset a store, discard unknown records, silently recreate a database, or swallow write errors to make a migration or test pass. Scope lookups, uniqueness, moves, keys, cleanup, and recovery by the appropriate account, tenant, container, or provider identity.

## Select evidence by impact

Use isolated synthetic data for automated mutation and failure checks. Do not inspect private databases or mutate live accounts without action-specific authorization. Select only the checks that can disprove the proposed design.

- For query or index changes, inspect generated queries and existing indexes where feasible. Use a query plan tool such as `EXPLAIN QUERY PLAN` when it answers a real question. Compare representative distributions and data sizes, including write and migration costs.
- For schema or format changes, open a populated store created by the previous version with the new implementation. Check identities, relationships, values, indexes, failure recovery, and a restart after migration. A fresh store does not replace upgrade coverage.
- For writes and lifecycle changes, cover save, close and reopen, interruption, retry, deletion or cleanup, and isolation between accounts or tenants where relevant.
- For derived data, verify the source of truth, rebuild behavior, publication ordering, visibility, counts, and search invariants.

If a valid prior-version fixture, generated query, representative scale, or required runtime is unavailable, report that evidence gap. Do not substitute an easier check and describe the upgrade, query plan, or performance claim as proven.

## Handoff

Report the storage owner, affected entrypoints, durable contracts, compatibility decision, checks actually run, results, and blocked evidence. Separate source inspection, automated tests, migration tests, performance measurements, runtime checks, and live-provider evidence. State what remains unverified.

This review provides recommendations. It does not authorize schema changes, cleanup, resets, live mutations, product-contract changes, commits, merges, or publication.
