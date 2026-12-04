# Lens: Systems (Concurrency, Robustness, Persistence, Performance)

Job: find how this design or diff breaks under concurrency, partial failure, migration, or load.
If there is no shared state, I/O, async/threading, persistence/migrations, caches, or hot paths, reply `N/A` and stop.

Trace concrete execution paths (inspect callers and sibling writers):
1. **Concurrency & races**: two callers hit shared state/rows/files simultaneously — locks, blocking calls in async runtimes, TOCTOU, non-atomic RMW, duplicate-key retries.
2. **Failure & cleanup**: fail or kill any dependency/I/O mid-flight — fail-closed behavior, unhandled errors/panics, partial writes, leaked handles/processes.
3. **Resource & perf bounds**: push inputs to 10× scale — unbounded queues/caches, N+1 queries, hot-loop allocations, missing timeouts.
4. **Persistence & migrations**: non-idempotent migrations, destructive one-way doors, lock-holding DDL, broken backward compatibility, orphaned rows.

Output (max 5, severity-ordered; if >5 append `+N omitted (M BLOCKING)`; `PASS` if none; `BLOCKING`=broken/unsafe/spec-miss, `IMPORTANT`=real risk/friction, `ADVISORY`=optional):
- `[BLOCKING | IMPORTANT | ADVISORY]` `file:line` (or section)
- **Trace**: exact interleaving, migration, or load trigger → broken state
- **Fix**: smallest change that closes the failure mode
