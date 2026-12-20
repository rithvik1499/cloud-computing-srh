# Report: a freight analytics platform for Greenleaf Foods

Rithvik, launch customer SHP04 Greenleaf Foods, GCP project cc-rithvik, repo rithvik1499/cloud-computing-srh

## 1. Architecture and why

I built the platform for Greenleaf Foods, shipper SHP04. It ships by ocean only, on four lanes. Its targets are data that is at most 60 seconds old, at least 65% of shipments on time on every lane, and a budget of \$100 a month.

The platform has two paths. Shipment events take the live path. The event generator sends every ocean event to Kafka on GKE. A Dataflow job reads them, parses them, drops duplicates on the event id and writes them to the BigQuery table live_events. The job also saves a raw copy in a Cloud Storage archive, so I can rebuild tables later. Greenleaf sees the result in the ops view, a BigQuery view called live_status with the latest event for every shipment. The stream carries ocean events for five shippers, not only Greenleaf, because my job has no filter for SHP04.

Rates, schedules and bookings arrive as one file per day, so they take the batch path: the raw bucket, bq load, and curated BigQuery tables. The on time percentage per lane is worked out from these tables, and that is the reliability report. I also copy the archive into Databricks by hand. There I keep bronze, silver and gold tables and my model experiments ([ADR 003](../docs/adr/003-bigquery-vs-databricks.md)). I deploy everything with Terraform, one starter folder per session, in the order the README lists. On every push, GitHub Actions checks terraform fmt, validates every Terraform folder and runs the generator and pipeline tests.

I chose this shape because only the events have a freshness target. Three of the four datasets are daily files, so streaming them would cost more and make nothing fresher. Batch only could not reach 60 seconds. This is the Lambda pattern, and [ADR 001](../docs/adr/001-processing-pattern.md) lists the options I rejected. I built Kafka to learn it and measure it. It worked, but one node costs about \$98 a month, which is almost the whole budget, so the cost of Kafka comes back in sections 2 and 3.

```mermaid
flowchart LR
  subgraph BATCH["BATCH: daily files"]
    F["Daily files<br/>rates, schedules, bookings"] --> RAW[("Cloud Storage<br/>raw bucket")]
    RAW --> LOAD["bq load"]
    LOAD --> CUR[("BigQuery<br/>curated tables")]
    CUR --> REL["Reliability report<br/>on-time % per lane vs 65%"]
  end

  subgraph LIVE["LIVE: within 60 s"]
    G["Ocean events<br/>event generator"] --> K["Kafka on GKE<br/>node about $98"]
    K --> DF["Dataflow<br/>worker about $122"]
    DF --> EV[("BigQuery<br/>live_events")]
    EV --> OPS["Ops view<br/>live_status"]
    DF --> ARC[("Cloud Storage<br/>raw archive")]
  end

  ARC -. "by hand" .-> DB["Databricks, free edition<br/>bronze, silver, gold"]

  style LIVE fill:#fde2e2,stroke:#c0392b
  style BATCH fill:#e2eefd,stroke:#2e6fbf
```

*Figure 1. The platform as built. The same diagram is in [docs/architecture/v1.md](../docs/architecture/v1.md).*

## 2. Service choices and trade-offs

**Lambda, not Kappa or batch only ([ADR 001](../docs/adr/001-processing-pattern.md)).** I picked Lambda: a batch path for the daily files and a streaming path only for shipment events. I rejected batch only because it cannot get under 60 seconds. I rejected Kappa, one streaming pipeline for everything, for three reasons. Three of my four datasets are daily files, so running them through an always on pipeline costs money without making them any fresher. Kappa also needs a log I can replay, and the only one I have is Kafka, whose node costs about \$98 a month. And the redesign replaces Kafka with Pub/Sub, which is not a log I can replay. The price of Lambda is two paths to build and monitor. In session 8 I rebuilt one table two ways, with a Spark batch job in about 10 minutes and with a Kafka replay in about 17. The replay reuses the Dataflow code, so I would keep that way of rebuilding, and Spark is not part of the final design.

**Kafka, not Pub/Sub, for the ocean events ([ADR 002](../docs/adr/002-kafka-vs-pubsub.md), now replaced by [ADR 005](../docs/adr/005-pubsub-replaces-kafka.md)).** I built the ocean path on Kafka, with three brokers on GKE. The reason was the replay. A replay from the start gave matching counts. The offsets 4449 + 4639 + 4401 added up to 13,489. When I deleted one broker, the producer kept going. I rejected Pub/Sub because it has no replay from an offset, and it delivers at least once: in my session 6 Pub/Sub test, 16 of 348 messages were duplicates, so Dataflow has to drop them on the event id. The problem with Kafka is the bill. One node is about \$98 a month at list price, almost all of the \$100 budget. Pub/Sub costs a few dollars a month at most at Greenleaf's volume, and publishing took 44 to 109 ms in that test, but I have not load-tested Pub/Sub with Dataflow. Pub/Sub is not a log like Kafka. Once an event has been read I cannot count on getting it back, so the raw archive in Cloud Storage becomes the only copy I rebuild from. So I would change this choice, and section 5 explains how.

**BigQuery for results, Databricks for history and models ([ADR 003](../docs/adr/003-bigquery-vs-databricks.md)).** BigQuery serves the results, because it needs no cluster and I query it with SQL. Databricks holds the bronze, silver and gold tables and my model experiments. It gave me time travel, where I restored a table from 2,446 rows back to 12,413 after a deliberate overwrite. It also gave me MLflow, where adding the carrier lifted a model from 0.532 accuracy to 0.747, against 0.55 for always guessing on time. Databricks is the free edition and I load it by hand, so it could not serve a 60 second ops view anyway. The trade-off is two stores to keep in sync.

## 3. What I tried, what failed, what I changed

**The bill hid what Kafka costs.** My bill from 16 November to 13 December looked fine: €2.26 net. But the gross was €50.02, and €43.38 of that was the GKE cluster fee alone. Credits of €47.76 covered it. I only saw the real size when I priced everything as always on, which is about \$226 a month, with \$98 for the Kafka node. Kafka also cost me time. With the node pool at zero nodes the Strimzi pods stayed Pending for 13 days, and when I brought the node back on 18 December the brokers took 4 to 6 minutes to be ready. I now scale the node pool to zero between tests, as the README describes, and the redesign drops Kafka ([ADR 005](../docs/adr/005-pubsub-replaces-kafka.md)).

**My cost estimate was wrong twice.** On 17 December I rechecked my estimate and found two mistakes. First, I had priced the Dataflow worker at the batch rate of \$0.056 per vCPU hour, but my job is streaming, which is \$0.069. That moved the worker from \$103 to \$122 a month, the total as built from \$207 to \$226, and the 25 shipper total from \$114 to \$133. Second, my ADRs and cost estimate from 13 December still said Greenleaf's budget was \$30. The course sheet had been changed to \$100 on 11 December and my files had not caught up. I corrected the numbers in 8 files and committed them.

**Reading freshness correctly.** My first freshness numbers disagreed. The Dataflow page showed data freshness of about 1.013 days, because the job starts from the oldest Kafka offset and replays yesterday's events when it starts. That is the age of old events, not live lag. So I measured freshness with a BigQuery query on freight.live_events instead. My first event rate also looked like 12 a second from a per minute count, but whole minute counts gave 16.8 a second, so I did not trust the first count.

**Bad data I have not fixed.** A second carrier feed sends events with the fields occurred_at and carrier_code, and my code expects other names. Spark read them as NULL and my parse_event drops them. In Databricks silver, 1,587 valid events of 14,089 rows were dropped for this reason, and 191 of 1,651 arrived shipments, which is 11.6%, are missing from the carrier tables. These counts cover all ocean events, not only Greenleaf's lanes. I know the cause, but transforms.py has no mapping yet. The on time numbers in section 4 are not affected, because they come from freight.schedules.

## 4. Meeting the targets: freshness, reliability, budget

| **Target** | **What I measured, and how** | **Where** | **Result** |
|---|---|---|---|
| **Freshness 60 s** | At 17 events a second, which is Greenleaf's worst case, the newest row in live_events was usually about 8 s old, and the worst of 10 checks was 29 s. At double the load, 34 a second, the worst check was 22 s. Method: a BigQuery query on freight.live_events, 18 December. Test events stand in for the readings. | Job as built, Kafka for ocean events | Met |
| **65% on time, every lane** | GBFXT→CNSHA 76.9%, CNSHA→NLRTM 57.1%, NLRTM→USHOU 52.0%, CNYTN→USLAX 42.3%, from 26, 28, 25 and 26 shipments in freight.schedules, checked 13 December. On time means arriving at most 24 h late. | Curated tables | 1 of 4 lanes. Worst is 22.7 points short |
| **Budget \$100 a month** | As built, always on, at list prices: about \$226 a month: Kafka node \$98, Dataflow worker \$122, the rest \$6. The real bill from 16 November to 13 December was €2.26 net, from €50.02 gross less €47.76 credits, because compute and Dataflow only ran a few hours. | Cost estimate and billing | Over, if always on |

I met freshness with a large margin. I do not know where the limit is, because I stopped at double Greenleaf's rate, and I have not tested the Pub/Sub path. I missed reliability on three lanes, by 7.9, 13.0 and 22.7 points. The platform cannot make ships arrive on time, so what I changed is a warning: a vessel more than 12 h late reaches the destination warehouse within 5 minutes ([ADR 006](../docs/adr/006-greenleaf-rules-in-dataflow.md)). I missed the budget by about \$126 a month if it runs all month. Without Kafka one shipper alone would still be about \$28 over, so the fix is sharing the platform, as section 5 shows.

## 5. The redesign

The brief asked for 25 shippers, a cost per shipper, a bigger team, an API, a market benchmark and two rules for Greenleaf. I made four changes, and Figure 2 shows them. Each shipper gets its own dataset and archive prefix, and an event with a missing or unknown shipper_id goes to dead letters ([ADR 004](../docs/adr/004-one-dataset-per-shipper.md)). Pub/Sub replaces Kafka, and because it is not a replayable log, the raw archive becomes the only copy I rebuild from. One shared Dataflow job routes events by shipper_id, with a lag alert at 45 s ([ADR 005](../docs/adr/005-pubsub-replaces-kafka.md)). Greenleaf's two rules run in Dataflow: a temperature reading each minute alerts the warehouse in 60 s, and a vessel more than 12 h late warns only its destination warehouse within 5 minutes ([ADR 006](../docs/adr/006-greenleaf-rules-in-dataflow.md)). The API, the benchmark and a paid Databricks come later. I would say no to a benchmark on lanes with fewer than 5 shippers, because on a lane with 2 shippers the average lets each one work out the other's number ([ADR 007](../docs/adr/007-now-later-push-back.md)). The lag alert is a proposal. I have not built it.

```mermaid
flowchart LR
  subgraph BATCH["BATCH: daily files"]
    F["Daily files"] --> RAW[("Raw bucket")]
    RAW --> LOAD["bq load"]
    LOAD --> CUR[("BigQuery curated<br/>bookings per shipper")]
    CUR --> REL["Reliability report"]
  end

  subgraph LIVE["LIVE: within 60 s"]
    G["Ocean events<br/>already carry shipper_id"] --> PS["Pub/Sub<br/>replaces Kafka"]
    PS --> DF["Dataflow<br/>one job, routes by shipper_id"]
    DF --> EV[("BigQuery events<br/>one dataset per shipper")]
    EV --> OPS["Ops view<br/>reads its own dataset"]
    DF --> ARC[("Raw archive<br/>one prefix per shipper")]
    DF --> DL["Dead letters<br/>missing or unknown shipper_id"]
    DF -.-> LAG["Lag alert<br/>over 45 s, runbook: restart the job"]
  end

  ARC -. "by hand" .-> DB["Databricks, free edition<br/>bronze, silver, gold"]

  subgraph RULES["GREENLEAF'S RULES"]
    SEN["Container sensors<br/>temperature a minute"] --> PS2["Pub/Sub<br/>readings topic"]
    PS2 --> RU["Dataflow rules<br/>out of range, vessel late"]
    RU --> WH["Pub/Sub<br/>one topic per warehouse"]
    WH --> TEAM["Warehouse team<br/>destination only"]
  end

  DF -. "delay events" .-> RU
  EV -.-> API["API and benchmark<br/>later"]
  CUR -.-> API

  classDef new fill:#d4edda,stroke:#2e8b57
  classDef changed fill:#fff3cd,stroke:#c9a227
  classDef later fill:#ffffff,stroke:#999999,stroke-dasharray: 5 5
  class DL,LAG,SEN,PS2,RU,WH,TEAM new
  class PS,DF,EV,ARC,CUR,OPS changed
  class API later
```

*Figure 2. The redesign. Green is new, yellow is changed. The same diagram is in [docs/architecture/v2.md](../docs/architecture/v2.md).*

**What I rejected.** For one dataset per shipper I rejected a shared table with a shipper_id filter, because one forgotten filter shows one shipper another's shipments, and row level security, which is 25 policies that all have to be right. I rejected one Dataflow job per shipper, which would cost 25 × \$122 = \$3,050 against \$1,250 allowed. I rejected keeping Kafka, because it works but its node costs \$98 a month. I rejected checking temperatures and delays in the daily batch, because it is far too slow.

**Cost against the budget.** Greenleaf's 995 containers sending one reading a minute make 16.6 readings a second, about 523 million a year. At about 200 bytes each, which is my estimate, that is around 105 GB. The redesign costs about \$133 a month for 25 shippers, which is \$5.32 each against the \$50 average I am allowed, which is \$1,250 in total. The Dataflow worker is \$122 of it. The rest is storage \$1, the temperature readings \$2, the API \$5 and a dev project \$3, and the last two are my estimates. A 26th shipper adds about \$0.04. A second worker would make it \$255, or \$10.20 each. Pub/Sub for the readings is not in the \$133, and at worst it adds about \$3. One shipper alone would still cost about \$128 without Kafka, so the design only fits the budget because 25 shippers share one worker.

**Migration plan.** There are five phases, written up in [docs/redesign/migration-plan.md](../docs/redesign/migration-plan.md). 1: a dev project and Terraform state in GCS. 2: run both for a month. The producer sends each event to Kafka and to Pub/Sub, a second Dataflow job writes Greenleaf's own dataset, and every day I compare row counts and carrier totals with the old table. 3: cut over, so the ops view reads the new dataset and the old table stays read only for 2 more weeks. 4: add the two alerts. 5: the API and benchmark, later. No data is lost, because I copy the raw archive and never move it.

**Riskiest step and rollback.** Phase 2 is the riskiest, because it touches the live path. I do not edit the running job. I start a second one beside it. If the counts differ, I stop the new job and delete the new dataset and prefix. The old path never stopped. Running both costs about \$122 once, the same as one month of the Dataflow worker.

**Risks I watch.** Besides the migration, I watch two more. One is that a shipper's data lands in another's dataset. Before that, a missing or unknown shipper_id goes to dead letters, a test shipper must see only its own data, and one Terraform module sets up every shipper the same way. If it happens, I cut access, find the rows whose shipper_id does not match the dataset, and tell the shipper. The other is a temperature alert that arrives later than 60 s. One worker is not load-tested, so I alert on Dataflow lag and test a reading outside the safe range. If it happens, I restart the job or add a worker, and Pub/Sub keeps the unread events.

**What I changed after the board.** The professor said to run old and new side by side for a month, not two weeks, so I changed the plan, and the one off cost went from \$56 to \$122. I told him I use one Terraform module per shipper. He said it is a good approach but very hard to manage. I keep it, because it is the price of isolation ([ADR 004](../docs/adr/004-one-dataset-per-shipper.md)): a shipper cannot see another's data because the permissions are separate, not because a filter is remembered. The cost stays: a change to a table has to reach all 25 datasets. After the board I also put my repo in line with my slides. [ADR 002](../docs/adr/002-kafka-vs-pubsub.md) had been overwritten with the Pub/Sub decision, so I restored it as the Kafka decision, marked it replaced, and wrote [ADR 005](../docs/adr/005-pubsub-replaces-kafka.md) for the change. I also fixed slide 5, which showed shipper_id as new, when the events already carry it.