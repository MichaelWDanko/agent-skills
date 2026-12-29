# SwiftData upgrades

Trace the production container configuration, model versions, migration plan and any startup checks that run before or after the container opens. Compare persisted entity names, relationships, optionality, default values, delete rules and index definitions. If the app compares schema fingerprints or maintains a recovery journal, verify that every supported upgrade can pass those checks. Even an additive change can affect that path.

Seed an isolated, populated store with a supported prior build. Open through the normal startup path with the new build. Confirm the intended store was selected, identities, relationships and pending writes survived, and expected indexes exist. A silent fallback to a new location or an in-memory container can make startup appear successful. Reopen again and verify reads and writes. Where applicable, exercise interruption after migration and before the app records completion.

Check model-context ownership across tasks. Avoid retaining context-bound mutable records beyond their owner. Distinguish local migration evidence from any separate cloud or multi-device compatibility claims. Never open a user's private store to obtain a convenient fixture without permission.
