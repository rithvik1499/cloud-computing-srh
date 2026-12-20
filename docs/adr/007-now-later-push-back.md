# ADR 007: What comes now, what comes later, and what I push back on

## Status
Proposed

Date: 2026-12-20

## Context
My shipper is Greenleaf Foods (SHP04), with a budget of $100 a month. The evolution brief gives six changes for everyone and two for Greenleaf, and says I cannot do all of it equally well within budget. With 25 shippers the platform may cost $50 a shipper on average. My plan costs about $133 a month, which is $5.32 a shipper.

## Options considered
1. **Build everything now:** every item in the brief, including the API and the benchmark. Each one adds a job or a service to run, and the cost is not known.
2. **Build what protects the shippers and Greenleaf's targets now:** and leave the API and the benchmark for later, with one limit on the benchmark.

## Decision
I chose **option 2**.

**Now:**
- One dataset and one archive prefix per shipper, with dead letters for events that have no shipper id or an unknown one (ADR 004).
- Pub/Sub instead of Kafka, one shared Dataflow job, and a lag alert at 45 s with a runbook to restart the job (ADR 005).
- Greenleaf's two rules: the temperature alert in 60 s and the late vessel warning in 5 minutes (ADR 006).
- A dev project and Terraform state in a GCS bucket, as phase 1 of the migration (docs/redesign/migration-plan.md).

**Later:**
- An API for shippers: authenticated, one key per shipper, only its own dataset, and a quota per key. I put $5 a month in the cost for it, which is an estimate.
- The market benchmark: a daily job into a separate aggregate dataset.
- A paid Databricks workspace. I use the free edition today, so it is not in the cost.

Both the API and the benchmark read from the per-shipper datasets, so they can only start once those exist.

**Push back:** I would say no to the benchmark on lanes with fewer than 5 shippers. With two shippers on a lane, the average lets each one work out the other's number, so one shipper would learn about another.

## Consequences
- **Cost:** the $133 a month includes the API as an estimate. The benchmark job and a paid Databricks workspace are not costed.
- **Freshness:** no change. The 60 s target applies to the live path, and none of the later items touch it.
- **Complexity:** the API and the benchmark add a service and a job to build, run and monitor when they come.
- **What gets harder:** the brief says the benchmark is what the investors are paying for, so leaving it for later is a risk. Lanes with fewer than 5 shippers will show nothing at first.