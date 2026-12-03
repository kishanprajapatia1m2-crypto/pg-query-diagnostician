# EXPLAIN (ANALYZE, BUFFERS) Node Cheatsheet

Always read `actual time=X..Y` (X=first row, Y=last row) and `loops=N`. Total time contributed by a node = `(Y actual time) * loops`, minus children's contribution.

## Scan nodes
- **Seq Scan**: full table read. Fine for small tables or when returning >~15-20% of rows. On a large table with a selective filter, this means no usable index exists.
- **Index Scan**: uses index to find rows, then fetches heap for each (random I/O). Watch `Rows Removed by Filter` — nonzero means the index got you to roughly the right area but a residual filter is still discarding rows; index isn't fully selective for this predicate.
- **Index Only Scan**: index-only, no heap fetch, fastest. `Heap Fetches` > 0 means the visibility map is stale — run `VACUUM` on the table.
- **Bitmap Heap Scan / Bitmap Index Scan**: used when multiple indexes combine or a single index scan would touch too many random pages; efficient for medium selectivity. `Rows Removed by Index Recheck` high = bitmap became lossy (ran out of `work_mem`), increase `work_mem`.

## Join nodes
- **Nested Loop**: fine when outer side is small (few loops). If `loops` is large AND inner side is a Seq Scan, this is catastrophic — O(n*m). Look for a missing index on the inner join key.
- **Hash Join**: builds hash table from smaller side. `Batches > 1` means the hash table spilled to disk — `work_mem` too small for this join.
- **Merge Join**: needs both sides sorted; efficient for large equi-joins if inputs are already sorted (e.g. by index). A Sort node feeding a Merge Join negates the benefit — consider an index that produces the order for free.

## Other nodes
- **Sort**: check `Sort Method`. `quicksort` in memory = fine. `external merge Disk: NkB` = spilled, increase `work_mem` or add an index matching ORDER BY.
- **Aggregate / HashAggregate**: HashAggregate needs `work_mem` proportional to distinct groups; if group count is underestimated (check row estimate vs actual), it can spill and degrade badly.
- **Gather / Gather Merge**: parallel query. If `Workers Launched` < `Workers Planned`, the instance ran out of worker slots (`max_parallel_workers` exhausted by concurrent queries).

## Buffers interpretation
- `shared hit` = served from cache (good). `shared read` = physical I/O (cache miss). A high `read` on a query that runs frequently means the working set doesn't fit in `shared_buffers`/OS cache — either the query touches too much data or the instance is undersized.
- `temp read/written` on any node = spilled to disk temp files, always a `work_mem` signal.

## Row estimate sanity check
Compare `rows=N` (planner estimate) in the node header to `rows=M` in `actual` output (M is per-loop average, multiply by loops for total). Off by >10x means:
1. Stats are stale → `ANALYZE table_name`
2. Correlated columns the planner can't model → `CREATE STATISTICS` (extended stats, PG 12+)
3. A function/expression in the predicate the planner can't estimate → consider an expression index with matching stats

