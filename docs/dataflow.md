# Session 7: Speed layer on Dataflow

## What the pipeline does
One Beam streaming job (`freight-live`) handles both transport modes:
- **Read:** ocean events from Kafka, air events from Pub/Sub. The Kafka reader starts from the oldest offset, so a new job first replays the backlog.
- **Parse and validate:** `parse_event` decodes the JSON and drops messages with missing fields or an unknown event type.
- **Event time:** each event gets its own `event_time` as its timestamp, so windows are based on when the event happened, not when it arrived.
- **Deduplicate:** `event_id` is the key, so repeated deliveries (Pub/Sub duplicates, replays) are kept once.
- **Three outputs:**
  1. Archive: raw events as JSON lines in `gs://cc-rithvik-raw/events/`, one file set per 5-minute window, 3 shards each.
  2. `freight.live_events`: the deduplicated live table.
  3. `freight.departures_by_port`: departures per port in 5-minute windows. A window is written only after the watermark passes it, so the first rows appear about 15 minutes after launch.

## Greenleaf freshness
- Target: **60 s** (SHP04 Greenleaf Foods).
- Measured: `seconds_behind` = **3 s** (stable over repeated runs while ocean and air events were flowing). This meets the target with a large margin.
- Job metrics: System latency was 1 s per stage at steady state (peak about 24 s during catch-up), consistent with the 3 s. Data freshness showed about 1.013 days on the Kafka stages because the job replayed yesterday's events at start-up; that reflects old event timestamps, not live lag.

## One change for Greenleaf
Remove the Pub/Sub air branch and filter the ocean events to `shipper_id = SHP04` (lanes GBFXT-CNSHA, CNSHA-NLRTM, NLRTM-USHOU, CNYTN-USLAX). Greenleaf ships by ocean only, so the air events add processing cost and no value, and the worker's hourly cost has to fit the $100/month budget.

## Load test, 18 Dec 2026
I wanted to know if one worker keeps Greenleaf's 60 s freshness at the rate its containers would send. Greenleaf's 995 containers, one reading a minute each, make 16.6 readings a second.
- **Setup:** the job as built (Kafka, one worker). I sent test events at 17 a second. They stand in for readings, because there are no real sensors yet.
- **At 17 a second:** usually about 8 s behind. The worst of 10 checks was 29 s.
- **At 34 a second (double):** the worst check was 22 s.
- **What it shows:** at Greenleaf's rate the job stayed under 60 s. I did not find the limit.
- **What it does not show:** I did not test the Pub/Sub path that replaces Kafka, so the lag alert at 45 s stays in the plan.

## In the redesign
The SHP04 filter above is only a suggestion and is not in `pipeline.py`. Events already carry `shipper_id`, so one shared job routes them to one dataset per shipper (ADR 004). Pub/Sub replaces Kafka (ADR 005).
