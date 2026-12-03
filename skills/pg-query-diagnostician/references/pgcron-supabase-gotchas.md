# pg_cron + Supabase Gotchas

## Confirming a job actually ran (don't trust "scheduled")
```sql
SELECT jobid, jobname, schedule, active FROM cron.job;

SELECT job_run_details.jobid, status, return_message, start_time, end_time
FROM cron.job_run_details
JOIN cron.job USING (jobid)
WHERE jobname = 'your_job_name'
ORDER BY start_time DESC
LIMIT 10;
```
`status = 'succeeded'` only means the SQL ran without throwing — it says nothing about whether it did anything meaningful (e.g. `REFRESH MATERIALIZED VIEW` on a view whose base table hasn't changed "succeeds" every time while data stays stale).

## search_path inside cron jobs
`pg_cron` jobs run with the `search_path` of the role that scheduled them (usually `postgres`), NOT the `search_path` of your session. Unqualified table names in a cron job that work fine when you run them manually can fail or silently hit the wrong schema when run via cron. Always schema-qualify table/view names inside `cron.schedule()` bodies.

## Timeout tuning
Default `statement_timeout` for the role running the job applies. A refresh that takes longer than the role's timeout gets killed mid-refresh — with `CONCURRENTLY` this rolls back cleanly (old view stays intact), without it you can be left with a half-populated view. Check:
```sql
SELECT rolname, rolconfig FROM pg_roles WHERE rolname = 'postgres';
```
for a `statement_timeout` entry, and raise it specifically for the refresh job via `SET LOCAL statement_timeout` at the top of the job body rather than globally.

## Concurrent refresh requirements
`REFRESH MATERIALIZED VIEW CONCURRENTLY` requires:
1. A `UNIQUE` index on the materialized view (on a column set with no NULLs, no duplicates).
2. Enough disk headroom — it builds a full new copy before swapping, roughly doubling storage momentarily.
It will error immediately (not hang) if the unique index is missing — if it's hanging instead, something else holds a conflicting lock (another refresh in flight, or a long-running query holding `AccessShareLock` on the view).

## pgbouncer transaction-mode pooling (Supabase default)
Breaks anything relying on session state persisting across statements in the same "session" if pgbouncer is in transaction pooling mode:
- Temp tables with `ON COMMIT DROP` used across multiple round trips from n8n (each HTTP-level statement can land on a different backend connection) → `relation already exists` or `does not exist` errors that look random.
- `SET` statements meant to persist (e.g. `SET search_path`) don't survive to the next statement.
- Advisory locks (`pg_advisory_lock`) tied to a session don't work as expected.
Fix: use the **direct connection** (port 5432, not the pooled 6543) for anything needing session semantics — n8n workflows using temp tables should target the direct connection string, not the pgbouncer pooled one.

## Watermark-column staleness check (ingestion vs refresh isolation)
When a materialized view looks stale, check the *base table's* watermark, not the view's refresh timestamp:
```sql
SELECT MAX(last_signal_scraped_at) FROM lead_property_v2.source_table;
```
If this hasn't advanced, the view is refreshing correctly against genuinely stale source data — the bug is upstream in ingestion, not in the refresh job or the view definition.
