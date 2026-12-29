# Persistence, compatibility, and recovery

## Durable representation

Inspect entity identities, columns or attributes, relationships, deletion rules, serialized keys and enum values, schema markers, and account or tenant scoping. Trace the transaction boundary and when durable publication becomes visible. Keep presentation snapshots and derived indexes consistent with committed storage.

For each migration, define the supported source versions, transformation, validation, interruption behavior, failure recovery, restart behavior, and whether downgrade is supported. Preserve durable identities unless a deliberate migration changes them. Unknown records and schemas need an explicit policy. Do not silently discard them.

## Existing-store verification

When a persisted model, index, encoded format, or migration path changes, use an isolated on-disk fixture from the previous implementation if the project can produce one.

1. Record the previous and current schema or format identity using the project's supported mechanism.
2. Open a populated previous-version fixture with the new implementation.
3. Verify representative records, relationships, identifiers, values, indexes, pending work, and local-only data.
4. Interrupt or fail the migration at a meaningful boundary when the project exposes such a seam. Restart and verify recovery.
5. Close and reopen the upgraded store. Verify that the migration marker or journal is consistent and that normal reads and writes continue.
6. Run focused migration and storage tests. Report fixture-dependent checks separately when they could not run.

A fresh current-version store can check initialization. It cannot prove an upgrade from a prior version. An in-memory fake cannot prove file migration, transaction durability, reopen behavior, or recovery.

## Cleanup and accepted work

Before deleting stored data or derived resources, identify active references and already accepted operations. Close admission or drain work when required by the project contract. Preserve recoverable work after interruption and make ambiguous provider outcomes visible. Do not claim an externally confirmed effect merely because a local queue accepted it.
