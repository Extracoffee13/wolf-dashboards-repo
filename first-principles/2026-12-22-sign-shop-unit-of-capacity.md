# What is the true unit of capacity in a small sign shop: machine hours, owner hours, or approved-proof turns?

- **Date:** 2026-12-22
- **Source of question:** open item in the backlog of an earlier spike (stranded on its own session branch, never merged)
- **Method:** the first section was written to disk before any search. All shop numbers are illustrative assumptions, not Brand 9 data.

## First-principles answer (no retrieval)

**Primitives.** A job is a sequence of steps. Each step takes some minutes from some resource. A resource has a fixed number of minutes per day. Jobs arrive unevenly. A customer pays only for a finished job.

**1. Capacity is a rate set by one resource.** If job *j* needs `t(j,r)` minutes from resource *r*, and *r* has `M(r)` minutes a day, the shop's daily ceiling is the smallest `M(r) / t(j,r)` across resources. The unit of capacity is therefore *minutes of whichever resource gives that minimum*. It is not a property of the trade; it depends on the job mix. The question becomes: which resource is it in a small shop?

**2. Compare machine and owner minutes.** Assume a typical small custom job:

| Step | Owner min | Machine min |
|---|---|---|
| Understand and quote | 8 | 0 |
| First proof | 12 | 0 |
| Revisions (1.5 rounds x 8) | 12 | 0 |
| Release, check, close | 5 | 0 |
| Print / cut | 0 | 20 |
| **Total** | **37** | **20** |

With 300 usable owner minutes and 360 machine minutes a day, the owner allows 300/37 = 8.1 jobs; the machine allows 360/20 = 18. The owner binds, with the machine only 45% used. The machine becomes the limit only above 360/8.1 = 44 machine minutes per job.

The asymmetry has a cause. Owner minutes are roughly fixed *per job*; machine minutes grow with *area and quantity*. Custom means many small jobs, so per-job cost dominates. Outsourcing print pushes machine minutes towards zero and makes this stronger.

**3. Are approved-proof turns a rival unit?** Two things hide in "proof turn":

- *Touch time*: the 8 minutes to revise. This consumes the owner.
- *Wait time*: the day the customer takes to reply. This consumes nothing. It lengthens lead time and raises jobs in progress (jobs in progress = daily rate x lead time) but does not lower the ceiling.

So a proof turn is not a capacity unit. It is a *multiplier on owner minutes*, and a delay. The exception: if each open job costs attention (status questions, remembering context), waiting jobs do consume owner minutes, indirectly.

**4. Consequences.**

- *Where to invest.* Cutting revisions from 1.5 to 0.5 rounds takes a job from 37 to 29 minutes: 8.1 to 10.3 jobs a day, +28%. A router twice as fast adds zero.
- *How to rank jobs.* Use contribution per owner minute, not margin percent or job size:

| Job | Contribution | Owner min | $ per owner min |
|---|---|---|---|
| Reorder, no proof | $90 | 6 | $15.00 |
| Typical custom | $150 | 37 | $4.05 |
| Big, fussy custom | $600 | 240 | $2.50 |

  The $600 job looks best and is worst, *provided* there is enough demand to fill the freed minutes. Without a queue, every job with positive contribution is worth taking.
- *How full to run.* With random arrivals, time in system grows like 1/(1 - utilisation): 2.5x the work time at 60%, 10x at 90%. An owner booked solid gives slow quotes. Idle machines are cheap; an owner with no slack is not.
- *What agents do.* They relieve the constraint only if they remove owner minutes. A draft needing eight minutes of review replaces eight minutes of work with nothing.

**Answer:** owner decision-minutes per job. Proof turns are the biggest lever on them; machine hours are the unit only for large or repeat runs.

**Prediction before searching:** the corpus will have the general theory (bottleneck, profit per bottleneck unit), but sign and print trade advice will mostly cost by machine and labour hour, and will treat proofs as a delay problem rather than a use of capacity.

## Corpus answer

**Evidence quality:** read from web search summaries only. Opening the pages was blocked by this environment's network settings, so nothing below was checked against the full text. Several sources are software vendors.

- **General theory matches exactly.** Throughput accounting ranks products by return per unit of the bottleneck resource, and warns that the product with the best total margin can rank worse once bottleneck time is counted ([ACCA](https://www.accaglobal.com/uk/en/student/exam-support-resources/fundamentals-exams-study-resources/f5/technical-articles/throughput-constraints2.html), [Wikipedia](https://www.wikipedia.org/wiki/Throughput_accounting)).
- **Sign trade: the limit sits before production.** A Signs101 post says the biggest bottleneck for many shops is everything before the production floor, not fabrication or installation. Vendor guides name proofing and revisions, and suggest tracking revision rounds and time per round ([Signs101](https://www.signs101.com/threads/overflow-with-sign-design-estimating-material-takeoffs-or-project-management.183833/), [shopVOX](https://shopvox.com/how-to-speed-up-sign-business-workflow-with-shopvoxs-online-design-proofing)).
- **Print trade: prepress time scales with jobs, not units** ([GelatoConnect](https://www.gelato.com/connect/article/prepress)). This is the fixed-per-job asymmetry in step 2. The same publisher says the constraint moves between press, finishing and shipping from day to day ([GelatoConnect](https://www.gelato.com/connect/article/print-production-scheduling-capacity-planning-mid-sized-psp)).
- **Solo professional firms: revenue per hour of the owner's time** is used as the client profitability measure ([Kitces](https://www.kitces.com/blog/managing-your-advisory-practice-by-how-much-youre-paid-for-your-time/)).

## Delta category: **rediscovered**

Each piece already exists: the ranking rule in management accounting, the pre-production bottleneck in the sign trade, owner-hour ranking in advisory firms.

## Commentary

- **My prediction was half wrong.** I expected the trade to focus on machine hours. The sources found point to pre-production work.
- **What I missed.** I treated the constraint as fixed for a given job mix. The print source says it moves day to day, so the owner should be *measured* as the limit, not assumed to be.
- **What reasoning added.** Separating proof *touch time* (uses capacity) from proof *wait time* (only delays) was not in the summaries I read, which tend to merge the two. It matters: automatic approval reminders shorten lead time but add capacity only if they also save owner minutes. I am not calling this novel on such thin evidence.
- **What would change the answer.** The 37 and 20 minute figures are assumed. If real jobs average over about 44 machine minutes, the machine is the limit.
- **Cheap test.** For one week, log owner minutes, machine minutes and revision rounds for every job. Whichever resource is closest to full is the unit; then sort jobs by contribution per minute of it.
