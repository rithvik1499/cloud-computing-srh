# ADR 006: Greenleaf's two rules run in Dataflow, not in the daily batch

## Status
Proposed

Date: 2026-12-20

## Context
My shipper is Greenleaf Foods (SHP04). The evolution brief gives it two new requirements. It is fitting its refrigerated containers with sensors. Each container sends a temperature reading every minute while it is at sea, and a reading outside the safe range must reach the warehouse team within 60 seconds. I keep the readings for a year, for claims. The second requirement is that when a vessel carrying Greenleaf's containers is expected more than 12 hours late, a message goes to the team at the destination warehouse within 5 minutes, and only to that team.

Three of Greenleaf's four lanes are under 65% on time (76.9, 57.1, 52.0 and 42.3, see docs/metrics.md), so a late vessel is normal for it. A platform cannot make ships on time, it can only warn early.

The sensors are new, so no readings exist yet. For sizing I take the worst case: all 995 containers in the October bookings at sea at once, one reading a minute each. That is 16.6 readings a second, and about 105 GB a year at 200 bytes a reading. The bookings only list dry containers, so the real number is lower.

## Options considered
1. **Check in the daily batch:** the data would be hours old, which is far too slow for 60 seconds and for 5 minutes.
2. **Rules in the streaming job:** readings come in through a Pub/Sub topic and a Dataflow rule checks each one. A second rule checks delays on the shipment events. Alerts go out through Pub/Sub, one topic per warehouse.

## Decision
I chose **option 2**. Only the streaming path can meet 60 seconds and 5 minutes. Each warehouse has its own topic, so a message only reaches its team, and the destination of the shipment decides which topic it goes to.

## Consequences
- **Cost:** the readings take about 105 GB a year, which is about $2 a month in storage, and this is in the $133. The rules run on the shared Dataflow worker, so no new worker is counted. Pub/Sub for the readings is not a line in the $133. My estimate is that at the worst case it is at most about $3 a month, at Google's price of $40 per TiB.
- **Freshness:** I cannot measure it with real sensors. On 18 December I load tested the job as built, with Kafka, at 17 events a second, which is Greenleaf's worst case for readings, using test events. The worst of 10 checks was 29 s behind, against 60 s. I have not tested the rules or the Pub/Sub path, so a lag alert fires at 45 s.
- **Complexity:** two rules, a readings topic and one topic per warehouse to build and monitor. To test them, a reading outside the safe range must reach the warehouse in 60 s, and a delayed test vessel must reach only its destination team in 5 minutes.
- **What gets harder:** the rules share the worker with every shipper's events, so if the worker falls behind, the alerts are late too. Whether the rules stay in the shared job or get their own job is not decided. A second worker or job costs $122 more, so $255 a month and $10.20 a shipper. Also, readings are kept for a year, but if Greenleaf leaves, deleting its data within 30 days comes first.