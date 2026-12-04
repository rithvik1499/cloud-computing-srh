# Session 8: one table, two ways (Lambda vs Kappa)

| | Lambda: Spark batch job | Kappa: Kafka replay |
|---|---|---|
| How long to rebuild the table? | about 10 min: cluster creation about 4 min + job 5 min 20 s | about 17 min: lag 0 within 7 min of launch, then a drain of about 10 min, then the query runs in seconds |
| What does it cost to run? | 1,160 vCore-seconds on one e2-standard-4 node, cluster up about 15 min | one Dataflow worker for about 18 min; both are cents, exact figures in Billing |
| How much code to maintain? | run-batch.sh (16 lines) + reliability_job.py (58 lines) + cluster setup + reliability.sql (39 lines, shared) | run-replay.sh (6 lines) + build-stream-table.sh (17 lines) + reliability.sql (39 lines, shared); the Beam pipeline is already maintained for the speed layer |
| Do the tables match? | 18 of 19 rows identical to the stream table | 18 rows identical; one batch-only row is missing, see below |

## Why they differ
Batch has one extra row, `NULL | NULL`, with 191 arrivals. These are schema-version-2 events (a second carrier feed): they use `occurred_at` and `carrier_code` instead of `event_time` and `carrier`. Spark reads them raw from the archive, so carrier and date are NULL. The replay runs them through `parse_event`, which requires `event_time`, so it drops them. The SQL is identical in both paths; the difference is what each path does with these events. Both tables therefore undercount real carriers for the schema-2 shipments.

## Which one I would keep for Greenleaf
Kappa. The Dataflow pipeline already runs for the 60 s freshness target (measured 3 s), so one code path serves both live data and rebuilds, and a rebuild adds only 23 lines of scripts. Lambda adds a second code path (the Spark job and a cluster) that has to stay in sync with the streaming code, and this workshop shows how they diverge: the same events are handled differently by each. The fix for the schema-2 events belongs in one place, `parse_event` (map `occurred_at` to `event_time` and `carrier_code` to `carrier`), followed by a replay. I would keep the raw archive as a backup of every message.
