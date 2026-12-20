# Cloud Computing and Data Architectures — SRH Hamburg, Winter 2026

Over five weeks you build a freight-analytics data platform on Google Cloud, layer by layer, then redesign it and defend it at an architecture board.

Sessions run 16:30–19:00 in seminar room 1.4.

## Start here
1. Read the [course overview](COURSE_OVERVIEW.md)
2. [Set up Google Cloud](setup/gcp.md)
3. [Set up Databricks Free Edition](setup/databricks.md)
4. Fork this repo in session 3: your fork holds your own project, and it's what you hand in.

## Schedule
| # | Date | Session |
|---|---|---|
| 01 | 2026-11-16 | [Cloud architecture and GCP fundamentals](sessions/01-cloud-architecture-and-gcp-fundamentals) |
| 02 | 2026-11-18 | [Storing data in the cloud](sessions/02-storing-data-in-the-cloud) |
| 03 | 2026-11-20 | [Batch, streams and architecture patterns](sessions/03-batch-streams-and-architecture-patterns) |
| 04 | 2026-11-23 | [Docker and Kubernetes on GKE](sessions/04-docker-and-kubernetes-on-gke) |
| 05 | 2026-11-25 | [Kafka on GKE](sessions/05-kafka-on-gke) |
| 06 | 2026-11-30 | [Pub/Sub and App Engine](sessions/06-pub-sub-and-app-engine) |
| 07 | 2026-12-02 | [Dataflow](sessions/07-dataflow) |
| 08 | 2026-12-03 | [Spark on Dataproc](sessions/08-spark-on-dataproc) |
| 09 | 2026-12-04 | [Databricks](sessions/09-databricks) |
| 10 | 2026-12-09 | [Production readiness and project lab](sessions/10-production-readiness-and-project-lab) |
| 11 | 2026-12-10 | [Evolution brief](sessions/11-evolution-brief) |
| 12 | 2026-12-11 | [Redesign lab](sessions/12-redesign-lab) |
| 13 | 2026-12-14 | [AI foundations and project lab](sessions/13-ai-foundations-and-project-lab) |
| 14 | 2026-12-16 | [Architecture board: shippers 1-3](sessions/14-architecture-board-shippers-1-3) |
| 15 | 2026-12-18 | [Architecture board: shippers 4-7](sessions/15-architecture-board-shippers-4-7) |

## Repo layout
- `setup/` — account setup guides
- `sessions/` — one folder per session: slides, workshop, starter code, notes
- `project/` — brief, report template, marking criteria
- `architecture/` — reference architecture
- `event-generator/` — the shipment event generator used from session 2

## How I hear that the platform is no longer fresh

A Cloud Monitoring alert watches the age of the oldest unread message in the `air-events-dataflow` Pub/Sub subscription. If it passes 1 minute (Greenleaf freshness target: 60 s), an email goes to the owner. First check: is the Dataflow job running (`gcloud dataflow jobs list --region europe-west3 --status=active`), then its logs and system lag. Cost is watched by a budget of $100/month with emails at 50% and 90%.

## What the platform does for Greenleaf Foods (SHP04)

It turns shipment events on four ocean lanes (GBFXT→CNSHA, CNSHA→NLRTM, NLRTM→USHOU, CNYTN→USLAX) into numbers Greenleaf can act on: how fresh the data is (target 60 s) and the share of shipments on time per lane (target 65%). Budget: $100 per month.

## Architecture (as built)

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

Always on, this costs about $226 a month. More in [docs/architecture/v1.md](docs/architecture/v1.md).

## Redesign for 25 shippers

Pub/Sub replaces Kafka, one shared Dataflow job routes events by shipper_id, and Greenleaf's two rules run in Dataflow. It costs about $133 a month for 25 shippers, which is $5.32 each against the $50 target.

- [Architecture v1 (as built)](docs/architecture/v1.md) and [v2 (redesign)](docs/architecture/v2.md)
- [Impact of the brief](docs/redesign/impact.md)
- [Migration plan](docs/redesign/migration-plan.md)
- [Cost estimate](docs/cost-estimate.md)
- Decisions: [ADR 001](docs/adr/001-processing-pattern.md), [002](docs/adr/002-kafka-vs-pubsub.md) (replaced by 005), [003](docs/adr/003-bigquery-vs-databricks.md), [004](docs/adr/004-one-dataset-per-shipper.md), [005](docs/adr/005-pubsub-replaces-kafka.md), [006](docs/adr/006-greenleaf-rules-in-dataflow.md), [007](docs/adr/007-now-later-push-back.md)

## Deploy from scratch

Run `terraform init && terraform apply` in each starter folder, in this order:

1. `sessions/01-cloud-architecture-and-gcp-fundamentals/starter` (project basics)
2. `sessions/02-storing-data-in-the-cloud/starter` (buckets, BigQuery)
3. `sessions/04-docker-and-kubernetes-on-gke/starter` (GKE cluster `freight`)
4. Kafka: the scripts in `sessions/05-kafka-on-gke/starter` (3 brokers, topics)
5. `sessions/06-pub-sub-and-app-engine/starter` (Pub/Sub)
6. `sessions/07-dataflow/starter` (streaming job)
7. `sessions/08-spark-on-dataproc/starter` (Dataproc, batch and replay)
8. `sessions/10-production-readiness-and-project-lab/starter` (alert, dashboard, budget)

Databricks (session 9) is set up by hand in the workspace: import `docs/freight-lakehouse.ipynb`.

## How to switch it off

```bash
gcloud dataflow jobs list --region europe-west3 --status=active   # then: gcloud dataflow jobs drain JOB_ID --region europe-west3
gcloud dataproc clusters list --region europe-west3               # then delete any cluster listed
cd sessions/04-docker-and-kubernetes-on-gke/starter && terraform apply -var node_count=0
```

Kafka disks, BigQuery tables and the archive stay. The alert, dashboard and budget cost nothing, so they stay on.
