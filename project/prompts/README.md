# Prompts

These are the key prompts I gave Claude while taking my platform from one shipper to 25. They are word for word, with my spelling. Under each one I wrote what I changed in the output.

## The design for 25 shippers

### 1. The benchmark and the push back

> The push back can you be more accurate? I didn't understand it / Or maybe add it properly on the slide

The first wording was unclear. It is now two lines on slide 4, "Push back" and "Why". I would say no to a market benchmark on lanes with fewer than 5 shippers, because on a lane with 2 shippers the average lets each one work out the other's number.

### 2. One Dataflow job for everyone

> Wait dude we used in green leaf two dataflows do you think a single one can handle it here ???

I did not change the design. One shared job routes events by shipper_id. I parked the question of one job or two for the board. It stays in the risks on slide 8 as "one worker is not load-tested".

### 3. Pub/Sub cost

> how much does pub sub cost

Claude checked Google's price page: $40 per TiB, and the first 10 GiB a month are free. For Greenleaf's readings that is at worst about $3 a month. I kept the $133 for 25 shippers as it was and wrote down that Pub/Sub for the readings is not in it.

### 4. Run both for a month

> and prof also said to make the migration of kafka and pub/sub for a month not just two weeks

Phase 2 of the migration plan changed from 2 weeks to 1 month, in migration-plan.md and on slides 8 and 9. The one off cost changed from $56 to $122.

### 5. The lag alert is a proposal

> dont want honest part let's just say that the lag has not been implemented for the 45s one, it was a proposal right

My docs say the 45 s lag alert is a proposal and is not built.

## Keeping the repo in line with the design

### 6. What is still missing

> okay now we have start with our project thoroughly check whatever is pending and what are the things we missed, what has to be changed updated. lets do that

I got a list: an empty prompts folder, and docs that did not match my slides. I worked through it one file at a time.

### 7. Fix the ADRs and md files first

> dude didnt we decide that we fix the adrs and other md files before we move forward, can you back to our old convo and start fixing that. Our ppt is the latest proper updated data, I told you that we will focus on ppt and fix other things related to the chnages we made in our ppt later

I fixed the repo first. ADR 002 was restored as the Kafka decision. ADRs 005, 006 and 007 were added for Pub/Sub, Greenleaf's two rules and now, later and push back. v1.md, v2.md, impact.md, migration-plan.md, dataflow.md and the README now match my deck for 25 shippers. This is commit 06a5951.

### 8. Remove what is not in the slides

> and no leave it out and remove whatever we had propeosed other than whats present in the ppt

I removed region loss and surviving a zone from ADR 007, impact.md and v2.md, because they are not in my slides.

### 9. The $30 budget

> 30$ you assumed I found in the docs which is there in the git. what is this extra mention

Claude had called the $30 my mistake. The course sheet said $30 until 11 December (commit e0a82c5) and then $100. My docs from 13 December still said $30, so I corrected the numbers in 8 files.Put the key prompts you used here, with what you changed in the output.
