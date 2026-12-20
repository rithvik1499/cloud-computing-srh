# Impact of the evolution brief

Launch customer: Greenleaf Foods (SHP04)

## Requirement by requirement

| Requirement | What it touches in today's platform | Keep, change, add or remove | Priority |
|---|---|---|---|
| From one shipper to 25 | Shared BigQuery tables, raw bucket, one topic | Change: events already carry shipper_id (so does bookings), so the job routes by it. One dataset and one archive prefix per shipper. An event with a missing or unknown shipper_id goes to dead letters. One Terraform module per shipper (ADR 004) | Now |
| Cost per shipper | Billing, Kafka, the Dataflow worker | Change: Pub/Sub replaces Kafka, which saves about $98 (ADR 005). One shared Dataflow job. Add: shipper label on every resource. $133 a month for 25 shippers is $5.32 each, against a target of $50 (half of the $100 budget) | Now |
| A bigger team | Terraform state in Cloud Shell, CI, one alert | Add: dev project and Terraform state in GCS. Alert when Dataflow is over 45 s behind, with the runbook: restart the job, or add a worker | Now |
| An API for shippers | Nothing today | Add: an API where each shipper reads only its own dataset. About $5 a month, my estimate | Later |
| A market benchmark | Curated reliability tables | Add: a benchmark across shippers | Later. Push back: lanes under 5 shippers |
| Greenleaf: temperature alert in 60 s | Nothing today | Add: a temperature reading per container each minute, through Pub/Sub to a Dataflow rule, alert in 60 s, readings kept 1 year (ADR 006) | Now |
| Greenleaf: warn the right warehouse in 5 min | Delay events, schedules | Add: Dataflow rule for a vessel over 12 h late, message only to the destination warehouse team, one Pub/Sub topic per warehouse (ADR 006) | Now |

Priority: **now** (in the redesign), **later** (planned, with a reason it can wait), or **push back** (you'd tell the company no, and why).

Also later: a paid Databricks. It is not costed, so the $133 uses the free edition. See ADR 007.

## Where the requirements pull against each other

- **Deleting a shipper within 30 days vs the raw archive.** The archive is how I rebuild everything and I never changed it. I decided on one prefix per shipper, so leaving means deleting one prefix, and replays skip deleted shippers.
- **Isolation vs the benchmark.** The benchmark needs everyone's data, but no shipper may learn about another. I would say no to a benchmark on lanes with fewer than 5 shippers, because on a lane with 2 shippers the average lets each one work out the other's number.
- **Cost per shipper vs the 60 s alert.** One job per shipper would be 25 × $122 = $3,050, against $1,250 allowed, so all shippers share one job. The price is that Greenleaf's alert depends on a worker I have not load-tested on Pub/Sub. I alert when the job is over 45 s behind, so I can act before 60 s is broken.
- **One year of readings vs deletion.** Greenleaf's readings are kept for a year, but if Greenleaf leaves, deletion in 30 days wins.