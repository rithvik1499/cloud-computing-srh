# ADR 002: Kafka for ocean events, Pub/Sub for air events

Status: Replaced by ADR 005

## Context
Greenleaf needs fresh data (60 s), a replayable history, and a budget of $30 per month.

## Decision
Ocean events go through Kafka (3 brokers on GKE). Air events go through Pub/Sub.

## Why
- Kafka keeps the log, so a consumer can be replayed from any offset.
- In session 8 a replay gave matching counts (offsets 4449 + 4639 + 4401).
- Pub/Sub is managed and costs close to nothing at this volume.

## Cost
The Kafka node is about $98 per month at list price.
That is more than the whole budget (see docs/cost-estimate.md).

## Consequences
We get replay and lag monitoring, at a price Greenleaf cannot afford.
For Greenleaf alone, Pub/Sub would meet the freshness target at near-zero cost.
