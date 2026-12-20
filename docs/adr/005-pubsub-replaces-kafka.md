# ADR 005: Pub/Sub for the ocean events, not Kafka

## Status
Proposed. Replaces ADR 002.

Date: 2026-12-20

## Context
My shipper is Greenleaf Foods (SHP04), ocean only. Its targets are freshness of 60 seconds, 65% on time on every lane, and a budget of $100 a month.

ADR 002 chose Kafka on GKE for the ocean events, because a consumer can be replayed from any offset. In my tests a replay gave matching counts, with offsets 4449 + 4639 + 4401 = 13,489 events, and deleting one broker did not stop the producer.

The evolution brief changes what the budget means. With 25 shippers the platform may cost $50 a shipper on average, which is half of $100. As built and always on, the platform costs about $226 a month: the Kafka node $98, the Dataflow worker $122 and about $6 for the rest. See docs/cost-estimate.md.

## Options considered
1. **Keep Kafka on GKE:** it works and keeps the log, but its node costs about $98 a month.
2. **Pub/Sub:** managed by Google, so there is nothing to run. It has no replay from an offset, so the raw archive in Cloud Storage is the copy I rebuild from.

## Decision
I chose **Pub/Sub**, because the Kafka node is $98 of the $226 and I can rebuild from the raw archive instead. Without Kafka the platform costs about $133 a month for 25 shippers, which is $5.32 each against $50 allowed.

## Consequences
- **Cost:** about $98 a month saved. The platform costs about $133 a month for 25 shippers, $5.32 each against $50.
- **Freshness:** I load tested the job as built, with Kafka, on 18 December. At 17 events a second the newest event was usually about 8 s old, and the worst of 10 checks was 29 s. At 34 a second the worst was 22 s. The target is 60 s. I have not load tested the Pub/Sub path, so a lag alert fires at 45 s. In my session 6 Pub/Sub test, events took 44 to 109 ms from event time to publish time.
- **Complexity:** nothing to run for the queue. Pub/Sub delivers at least once, and in the session 6 test 16 of 348 messages were duplicates, so Dataflow deduplicates on event_id. To move over, the producer sends each event to both Kafka and Pub/Sub for a month, and a second Dataflow job reads the Pub/Sub copy. See docs/redesign/migration-plan.md.
- **What gets harder:** there is no replay from a Kafka offset. To rebuild a table I replay the raw archive, which I copy and never move. Order within a shipment is not guaranteed, so I group by event time.