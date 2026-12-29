# SQLite queries

Inspect the effective SQL and bound value shapes on an isolated fixture. Compare available indexes, collations, composite column order, filters, sort order and pagination with the actual workload. Use `EXPLAIN QUERY PLAN` to investigate scans, searches and temporary sorting. Report the SQLite version and representative data distribution. Avoid tests tied to exact planner output.

For text search, verify the tokenizer, prefix, normalization and substring behavior on examples where they differ. Preserve the product's semantics. Confirm that changes to indexed content and deletion are reflected in search and that derived search state can be rebuilt correctly.

Check upgraded and fresh databases separately for persisted index changes. Measure read latency, relevant writes and migration cost before recommending an index at scale.
