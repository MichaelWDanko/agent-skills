# Query and index fitness

Trace changed database operations through actual callers. Record filters, joins, ordering, pagination, cardinality, growth, access frequency, repeated work, and possible N+1 behavior. Compare the shape with current indexes, including composite column order and selectivity, before proposing another index.

Do not treat an index as free. Consider storage, write amplification, maintenance, migration, and planner statistics. Preserve result semantics and ordering.

For search, distinguish token matching, prefix matching, and arbitrary substring semantics. A conventional B-tree generally cannot accelerate a leading-wildcard substring search. Do not change search semantics or assume full-text indexing provides substring behavior without evidence.

When the question warrants it, inspect generated SQL and installed indexes in an isolated synthetic database. Use the database's query-plan tool and compare representative workloads before and after. Record the database version, workload, scale, repetitions, and important variability. A scan alone does not prove a defect, and a plan string is not a portable contract across database versions.

For ORM-managed indexes, verify that the project's actual migration mechanism installs or updates indexes in existing stores. A model declaration alone may affect only fresh stores.
