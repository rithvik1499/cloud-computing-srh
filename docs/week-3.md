# Week 3: Lambda, Kappa and the lakehouse

## Both versions, and that both work
- **Lambda:** a Spark batch job on Dataproc reads the raw archive in Cloud Storage and writes `carrier_reliability_batch` (job 5 min 20 s, plus about 4 min to create the cluster).
- **Kappa:** the whole Kafka log is replayed through the same Beam pipeline on Dataflow into `replay_events`, and the same SQL builds `carrier_reliability_stream` (lag 0 within about 7 min).
- Both ran end to end and wrote a table with 18 matching carrier-day rows.

## What the comparisons showed
- **Yesterday:** 18 of 19 rows identical. Batch had one extra row, `NULL | NULL`, with 191 arrivals. These are schema-2 events (`occurred_at` and `carrier_code` instead of `event_time` and `carrier`): Spark read them with NULLs, and `parse_event` dropped them in the streaming path.
- **Today's gold table** (bronze, silver, gold in Databricks) matches the stream table on all 18 rows. Silver dropped 1,676 of 14,089 rows: 89 duplicates, which deserved to go, and 1,587 valid schema-2 events, which did not (about 11% of the 14,000 distinct events).
- All three tables therefore leave out 191 of 1,651 arrived shipments (11.6%) from the carrier numbers. The fix belongs in one place: map `occurred_at` and `carrier_code` to `event_time` and `carrier` before filtering, then rebuild.
- **What gold adds:** typed, deduplicated data with a version history. Time travel restored silver from 2,446 rows back to 12,413 after a deliberate overwrite. The same silver table also fed a first model: lane only 0.532 accuracy (below the 0.55 always-on-time baseline), with carrier 0.747.

## Where a lakehouse fits Greenleaf
Greenleaf needs 60 s freshness (measured 3 s with Dataflow into BigQuery), 65% on-time per lane, and $100/month. BigQuery already serves the live and reliability tables for that. A lakehouse would fit for refining the raw archive, keeping table history and training the delay model, which is where it helped today. It would not fit as the live path: Databricks Free Edition is for learning, and a paid workspace would bill compute against the $100 budget. For launch I would keep BigQuery and not add the lakehouse.

