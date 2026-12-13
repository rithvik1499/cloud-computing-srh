# Cost estimate

Launch customer: SHP04 Greenleaf Foods (budget $30 per month)

## What you've spent so far

From **Billing → Reports**: your project, 16 November to 13 December 2026, grouped by **Service**, with **Credits** unticked so you see the real cost and not what your free trial covered.

| Service | Spent so far | What it was |
|---|---|---|
| Compute Engine | €1.90 | VMs and disks outside GKE, such as the Dataproc cluster |
| Kubernetes Engine | €43.38 | The `freight` cluster and its node for Kafka, the producers and the generator |
| Dataflow | €0.29 | The streaming jobs `freight-live` and `freight-replay` |
| Dataproc | €0.00 | Not listed in the report; the cluster ran about 15 minutes |
| BigQuery | €0.00 | Tables and queries |
| Cloud Storage | €0.02 | The raw archive and staging buckets |
| Pub/Sub | €0.00 | The air events topic and subscriptions |
| App Engine | €0.00 | Not listed in the report |
| Networking | €4.38 | Network traffic of the platform |
| Cloud Monitoring | €0.05 | The alert and the dashboard |
| **Total** | **€50.02** | Credits covered €47.76 of it, so the net bill is €2.26 |

## What it would cost for a month in production

The workshops switch things off at the end of each session. Your launch customer's platform doesn't stop: estimate it running every hour of a 30-day month (730 hours). Use the spend above, or the [pricing calculator](https://cloud.google.com/products/calculator).

| Part of your platform | What runs | Per month |
|---|---|---|
| | | |
| | | |
| | | |
| **Total** | | |

## Against the budget

- Total per month against the budget: under or over, by how much.
- The most expensive part, and why you need it.
- If you're over: what you'd change first, and what your launch customer would lose.

