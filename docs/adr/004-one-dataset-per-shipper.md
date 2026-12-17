# ADR 004: One BigQuery dataset per shipper

## Status
Proposed

Date: 2026-12-17

## Context
My shipper is Greenleaf Foods (SHP04). Its budget is $100 a month, and with 25
shippers the platform may cost $15 a shipper on average.
The brief says every shipper must only see its own data, even in a shared table or
dashboard. It also says that when a shipper leaves, all its data is deleted within
30 days, including the raw archive. And adding the 25th shipper should be easy.
Right now everyone's events sit in the same table and the same archive. The bookings
table already has a shipper_id column, but schedules has none.

## Options considered
1. **One dataset per shipper:** every shipper gets its own BigQuery dataset and its
   own folder (prefix) in the archive bucket. Access is set on the dataset.
2. **One shared table with a shipper_id filter:** everyone is in one table, and every
   query and dashboard has to filter on shipper_id.
3. **One shared table with row-level security:** BigQuery hides the other shippers'
   rows with a policy, one policy per shipper.

## Decision
I chose **option 1, one dataset per shipper**. The permissions keep shippers apart, so
nobody has to remember a filter. With option 2, one forgotten filter would show a
shipper another shipper's shipments, and the brief says that must never happen.
With option 1, deleting a shipper means dropping one dataset and one archive folder.
Option 3 still has one big table to clean when someone leaves, and 25 policies that
all have to be right.

## Consequences
- **Cost:** datasets don't cost extra, because BigQuery bills for the bytes stored
  and scanned either way. The shared Dataflow worker is about $122 a month at list
  price, so split 25 ways it is about $5 a shipper, well under $15.
- **Freshness:** the design doesn't change it. Dataflow writes each event into its
  shipper's dataset, so the 60 s target should still hold. I haven't measured this again.
- **Complexity:** I need a Terraform module per shipper (dataset, access, archive
  folder) and a step in Dataflow that sends each event to the right dataset using shipper_id.
- **What gets harder:** the benchmark needs data from all shippers, so it needs its own
  aggregate dataset that only shows a lane with 5 or more shippers. Also, if a table
  changes, I have to change it in every shipper's dataset.