# ADR 003: BigQuery serves results, Databricks for analysis and ML

Status: accepted

## Context
Greenleaf needs per-lane reliability numbers.
Analysts also need history and models.

## Decision
BigQuery serves the results.
Databricks holds bronze, silver and gold tables and the model experiments.

## Why
- BigQuery needs no cluster and is queried with SQL.
- Databricks gave time travel (version 1 restored to version 0, 12,413 rows).
- MLflow tracked the models: the carrier feature lifted accuracy from 0.532 to 0.747.
- The always-on-time baseline is 0.55.

## Consequences
Two stores to keep in sync.
Schema-2 events (occurred_at, carrier_code) were dropped in silver: 1,676 rows.
191 arrived shipments are missing from all three tables (11.6% of 1,651).
Fix: map the new field names in parse_event and silver.
