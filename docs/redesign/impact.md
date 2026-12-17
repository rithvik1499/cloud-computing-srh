# Impact of the evolution brief

Launch customer: Greenleaf Foods (SHP04)

## Requirement by requirement

| Requirement | What it touches in today's platform | Keep, change, add or remove | Priority |
|---|---|---|---|
| 1. From one shipper to 25 | Shared BigQuery tables, raw bucket, one topic | Change: shipper_id on all events (bookings has it already); dataset and archive prefix per shipper; Terraform module to onboard | Now |
| 2. Cost per shipper | Billing, the Dataflow worker | Add: shipper label on every resource. Shared parts split 25 ways, target $50 average (half of the $100 budget) | Now |
| 3. Staying up | One Dataflow worker, archive bucket | Change: survive one zone (check Dataflow placement and restart). Keep the managed services | Zone: now. Region loss: later |
| 4. A bigger team | Terraform state in Cloud Shell, CI, one alert | Add: dev project, state in GCS, apply from the pipeline, runbook, alert on Dataflow lag | Now |
| 5. An API for shippers | Nothing today | Add: authenticated API, key per shipper, reads only its own dataset, quota per key | Later |
| 6. A market benchmark | Curated reliability tables | Add: daily job into a separate aggregate dataset; show a lane only with 5+ shippers | Later. Push back: lanes under 5 |
| Greenleaf 1: reefer temperatures every minute | Nothing today | Add: readings through Pub/Sub, Dataflow rule, alert in 60 s, archive kept 1 year | Now |
| Greenleaf 2: warn the right warehouse in 5 min | Delay events, schedules | Add: rule on delay over 12 h, message only to the destination warehouse team | Now |

Priority: **now** (in the redesign), **later** (planned, with a reason it can wait), or **push back** (you'd tell the company no, and why).

## Where the requirements pull against each other

- **Deleting a shipper within 30 days vs the raw archive.** The archive is how I rebuild everything and I never changed it. I decided on one prefix per shipper, so leaving means deleting one prefix, and replays skip deleted shippers.
- **Isolation vs the benchmark.** The benchmark needs everyone's data, but no shipper may learn about another. I decided the benchmark reads a separate aggregate dataset and shows a lane only with 5 or more shippers.
- **Staying up vs cost per shipper.** A second region would roughly double the shared cost, about $133 a month more, which still fits the $50 average (my estimate). I decided to survive one zone now and leave region loss for later.
- **One year of readings vs deletion.** Greenleaf's readings are kept for a year, but if Greenleaf leaves, deletion in 30 days wins.
