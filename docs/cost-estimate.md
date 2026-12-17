# Cost estimate

Launch customer: SHP04 Greenleaf Foods (budget $30 per month)

## What you've spent so far

From **Billing → Reports**: your project, 16 November to 13 December 2026, grouped by **Service**, with **Credits** unticked so you see the real cost and not what your free trial covered.

| Service | Spent so far | What it was |
|---|---|---|
| Compute Engine | €1.90 | VM time: the GKE node (e2-standard-4) and the Dataproc cluster, only while they ran |
| Kubernetes Engine | €43.38 | Cluster management fee ($0.10/h) for `freight`, billed while the cluster exists even at zero nodes; offset by the GKE free tier |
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

Running every hour of a 730-hour month, at list prices in USD. The node price is the page's default for this machine type (e2-standard-4 at $0.134 per hour); the region isn't confirmed, so Frankfurt may be somewhat higher.

| Part of your platform | What runs | Per month |
|---|---|---|
| GKE node | One e2-standard-4 for the 3 Kafka brokers, producers and generator, 730 h | about $98 |
| GKE cluster fee | $0.10/h = $73, covered by the free tier for one zonal cluster | $0 |
| Dataflow worker | One streaming worker (2 vCPU, 8 GiB) for `freight-live`, 730 h, at $0.056 per vCPU-hour and $0.003557 per GiB-hour | about $122 or more (streaming rates are higher than these list rates) |
| Everything else | BigQuery, Cloud Storage, Pub/Sub, Monitoring, networking at workshop volumes | about $6 |
| **Total** | | **about $207** |

## Against the budget

- **Over by about $177**: roughly 7 times Greenleaf's $30 per month.
- **Most expensive parts:** the Dataflow worker (about $122) and the Kafka node (about $98) are about half each of the total. Dataflow gives the 60 s freshness (measured 3 s), and Kafka holds the replayable log.
- **First change:** send the ocean events through Pub/Sub into BigQuery, as in session 6, and scale GKE to zero. That removes both big items. Greenleaf would lose the replayable Kafka log and the Dataflow departures-per-port table. Freshness would still need to be measured again.


## Cost at 25 shippers (redesign)

List prices in USD for a 730-hour month, with about 4 times today's events. Figures marked (a)
are my assumptions, and the rest I measured or calculated.

| Part | Shared or per shipper | Per month, all 25 | Per shipper |
|---|---|---|---|
| Dataflow streaming worker, one, always on | Shared | $122 | $4.88 |
| Dev project: worker on about 20 hours (a) | Shared | $3 | $0.12 |
| API, scales to zero (a) | Shared | $5 | $0.20 |
| Alerts, dashboard, budget | Shared | $0 | $0 |
| BigQuery, Pub/Sub, archive storage | Per shipper | $1 | $0.04 |
| Reefer readings kept 1 year, Greenleaf only (a) | Per shipper | $2 | $0.08 |
| **Total** | | **$133** | **$5.32** |

How I got the numbers:
- - **Dataflow:** 730 hours for one worker (e2-standard-2: 2 vCPU, 8 GiB) at Google's streaming rates, $0.069 per vCPU hour and $0.003557 per GiB hour, which is about $122 a month. The price page lists one rate for all regions, including Frankfurt. The worker's disk is not included.
- **Storage:** my BigQuery tables hold about 7.1 MB and the raw bucket 6.7 MB, about 13.8 MB in
  all. If each of 25 shippers were as big as the whole platform today, times 4, that is about
  1.4 GB, which is about $0.03 a month. I rounded it up to $1.
- **Reefer readings (a):** I assumed 1,000 containers, one reading a minute, about 200 bytes
  each, kept a year: about 104 GB, which is about $2 a month.
- **API and dev (a):** estimates. I have not priced them.

## Against the budget
- **Per shipper:** $5.32 on average, against half of Greenleaf's $30, which is $15.
  The whole platform costs about $133 a month, against $375 for 25 shippers at $15.
- **If one worker is not enough:** a second worker adds about $122, so the total is $255
  and $10.20 a shipper, still under $15.
- **The 26th shipper:** adds only its own storage, about $0.04 a month, plus about $0.08 if it
  also sends sensor readings like Greenleaf's. The worker stays the same while it keeps up.