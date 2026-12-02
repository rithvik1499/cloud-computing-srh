# Session 6: air events through Pub/Sub

## Webhook

URL: https://cc-rithvik.ey.r.appspot.com

Response to the bad (OCEAN) request:

~~~
HTTP/2 400
content-type: application/json

{"error":"only AIR events are accepted here; ocean events go through Kafka"}
~~~

## Duplicates query (step 6)

~~~
messages  pubsub_message_ids  distinct_events
348       348                 332
~~~

348 messages but 332 distinct event_ids: 16 duplicates. Every duplicate has its own Pub/Sub message ID, so only event_id identifies a duplicate, and whatever reads this stream must deduplicate on it.

## Pub/Sub or Kafka for air events?

Greenleaf Foods is ocean only, so it has no air events and its platform does not need this path. For an air-event stream in general I would keep Pub/Sub. It is managed (no brokers or disks to run), the ordering key kept each shipment's events in order, and events took 44 to 109 ms from event time to publish time, far inside a 60-second freshness target. Kafka keeps its log by default and Pub/Sub only keeps acknowledged messages if retention is set up beforehand (7 days here, versus 30 days on the Kafka topic), but replay was not needed for air events in this workshop. Both need deduplication on event_id.
