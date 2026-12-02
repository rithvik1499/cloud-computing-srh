# Session 5: Kafka on GKE
# Session 5: Kafka on GKE

## kafka-topics.sh --describe while broker freight-dual-1 was down

~~~
Topic: ocean-events     TopicId: wYFJRJvOT0a616kRYNyt4g PartitionCount: 3       ReplicationFactor: 3    Configs: min.insync.replicas=2,retention.ms=2592000000
        Topic: ocean-events     Partition: 0    Leader: 2       Replicas: 2,0,1 Isr: 2,0
        Topic: ocean-events     Partition: 1    Leader: 0       Replicas: 0,1,2 Isr: 0,2
        Topic: ocean-events     Partition: 2    Leader: 2       Replicas: 1,2,0 Isr: 2,0
~~~

## kafka-consumer-groups.sh --describe --group ops-dashboard, before the reset

~~~
GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
ops-dashboard   ocean-events    0          50              502             452
ops-dashboard   ocean-events    1          0               499             499
ops-dashboard   ocean-events    2          0               576             576
~~~

## Same group, after the reset (--reset-offsets --to-earliest)

~~~
GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
ops-dashboard   ocean-events    0          0               510             510
ops-dashboard   ocean-events    1          0               505             505
ops-dashboard   ocean-events    2          0               580             580
~~~

## Which partition did my shipment's events land on, and why?

Shipment LIVE-SHP04-00299b-000014 landed on partition 1, at offsets 4, 19 and 72 (BOOKED, GATE_IN, LOADED, in time order). Partitions 0 and 2 had no events for it in the first 80 offsets of each. The producer uses the shipment ID as the message key, and Kafka sends the same key to the same partition, so one shipment's events are stored in order on one partition. Across partitions there is no ordering guarantee.

## What happened when the broker died, and why didn't the producer fail?

When I deleted broker freight-dual-1, it dropped out of the Isr on all three partitions. Partition 2, which broker 1 led, got a new leader (broker 2). Each partition still had two in-sync copies, which meets min.insync.replicas=2, so writes kept being accepted. The producer kept running (its count kept going up, 0 restarts), and the broker came back by itself within about a minute. Nothing was restarted by hand.