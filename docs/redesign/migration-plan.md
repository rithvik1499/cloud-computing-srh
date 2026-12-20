# Migration plan

From today's platform to the redesign, without losing data.

## Phases

| Phase | What changes | What keeps running meanwhile | How you know it worked | How you'd undo it |
|---|---|---|---|---|
| 1. Foundations | A dev project, Terraform state moved to a GCS bucket, CI applies changes. No data moves. | Everything in production, untouched. | CI is green and `terraform plan` on prod shows no changes. | Revert the pull request. The old state file is kept. |
| 2. Per-shipper dataset, run both | The producer sends each event to both Kafka and Pub/Sub. A second Dataflow job reads the Pub/Sub copy through its own new subscription and writes to Greenleaf's new dataset and archive prefix. History is rebuilt from the raw archive. | The old job (reads Kafka), the old shared table and the ops view keep working. Nothing is taken away from them. | Daily row counts and carrier totals match between old and new for 1 month. | Stop the new job and delete the new dataset and prefix. The old path never stopped. |
| 3. Cut over readers | The ops view reads Greenleaf's new dataset. | The old table stays, read-only, for 2 more weeks. | The ops view shows the same numbers as before. | Point the view back at the old table. |
| 4. Greenleaf's new requirements | The readings topic, the out-of-range rule, the vessel-late rule and the per-warehouse topics. | Everything above. | A test reading outside the safe range reaches the warehouse in 60 s, and a delayed test vessel reaches only its destination team in 5 min. | Turn off the rule and delete the new topics. Nothing else depends on them. |
| 5. Later: API and benchmark | An authenticated API, and the daily benchmark job on an aggregate dataset. | Everything above. | A test shipper sees only its own data. A lane with fewer than 5 shippers shows nothing. | Remove the API and the job. Shippers keep their datasets. |

## The data

- **What moves, and how:** events are not moved. During the month of running both, the producer sends
  every event to Kafka and to Pub/Sub, and the new job reads the Pub/Sub copy, so it sees new events as
  they arrive. Old events are rebuilt from the raw archive, which I copy into a prefix per shipper and
  never move or delete. `bookings` is split by `shipper_id`. `schedules` and `rates` have no shipper column,
  so I keep them as shared reference data (my assumption: they are carrier data, not any one shipper's).
- **How you check nothing was lost:** compare old and new each day: row counts, and totals per carrier
  and per day (as I did in session 8, where 18 of 19 rows matched). For the archive, compare the number
  of files and bytes before and after the copy, and spot-check a sample of event_ids in both places.
- **What you delete, and when:** the old shared table and the old archive path go only after the counts
  have matched for a month and the old table has been read-only for 2 more weeks. A departing shipper's
  dataset and archive prefix are deleted within 30 days of the request. Copies kept by BigQuery time
  travel and bucket soft delete expire within that window.

## Cost while you migrate

Running old and new side by side costs both at once. The second Dataflow job runs for a month: 730 hours,
the same as one month of the Dataflow worker in docs/cost-estimate.md, so about **$122 once**. The copied
data is about 14 MB (the platform holds 13.8 MB today), which costs almost nothing. After the cutover the
old job and the Kafka node are switched off, and the monthly cost is the figure in docs/cost-estimate.md.

## Riskiest step

Phase 2, because it touches the live path. I do not edit the running job. I start a second job beside it,
so the old one keeps serving shippers, and I can stop the new one at any time.