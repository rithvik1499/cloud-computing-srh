# ADR 002: Pub/Sub for Greenleaf's ocean events, not Kafka

## Status
Accepted

Date: 2026-12-17

## Context
My shipper is Greenleaf Foods (SHP04), ocean only. Its targets are freshness of 60
seconds, 65% on time on every lane, and a budget of $100 a month. Events need to reach
BigQuery within 60 seconds, and I want to be able to rebuild tables if my logic was wrong.
I built Kafka on GKE in sessions 5 and 8 to learn it, so I could measure what it
costs and what it gives me.

## Options considered
1. **Kafka on GKE:** three brokers on a node. It keeps the log, so a consumer can be
   replayed from any offset.
2. **Pub/Sub:** managed by Google, nothing to run. Replay is not built in, so the raw
   archive in Cloud Storage is the copy I rebuild from.

## Decision
I chose **Pub/Sub**. Greenleaf's budget is $100 a month. One Kafka node is about $98 a month at list price, which is almost all of it, and Dataflow (about $122 a month) is still needed on top. Pub/Sub costs almost nothing at this volume.
Kafka did what I needed in the tests: a replay gave matching counts (offsets
4449 + 4639 + 4401 = 13,489) and killing one broker did not stop the producer. But it
would nearly double the bill, so I leave it out.

## Consequences
- **Cost:** about $98 a month saved against Kafka. Pub/Sub is close to nothing here.
- **Freshness:** the Dataflow job measured about 3 seconds behind, against 60. Pub/Sub took
  44 to 109 ms from event time to publish time in my test.
- **Complexity:** nothing to run for the queue. But Pub/Sub delivers at least once, and in my
  test 16 of 348 messages were duplicates, so Dataflow has to deduplicate on event_id.
- **What gets harder:** no replay from a Kafka offset. To rebuild a table I replay the
  raw archive instead. Per-shipment order is not guaranteed, so I group by event time.