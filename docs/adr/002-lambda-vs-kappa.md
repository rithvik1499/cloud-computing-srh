# ADR 002: Kappa (one streaming path) instead of Lambda

Status: accepted

## Context
Reliability per lane can be computed by batch (Spark) or by the streaming job (Dataflow).

## Decision
Use the streaming path as the main one. Keep batch only as a check.
Kafka is the replayable source.

## Why
In session 8 the stream table and the batch result agreed (gold equals stream on 18 rows).
One code path is cheaper to keep correct than two.

## Consequences
A fix to the logic is applied once and replayed from Kafka.
Batch is only run to verify.
