# When does a rush fee cover its true cost, given the jobs it displaces?

Date: 2026-12-28
Delta category: rediscovered
Confidence: 0.65

## Question

A customer wants a sign ahead of the queue. What does that really cost the shop, and when does the fee cover it?

## First-principles answer

Written before any search. All dollar figures are made-up illustrations, not Brand 9 data.

**Start with what changes.** Compare the same job taken two ways: at the back of the line, or at the front. The material, labor and bottleneck hours are the same. The job's normal price already pays for those. So the rush fee has to cover only the difference between the two sequences.

**"Displaced" usually means delayed, not lost.** Moving one job forward does not destroy capacity. Every job ahead of it finishes later by the rush job's bottleneck time, T. Every job behind it finishes when it would have anyway. So charging the full margin of the bumped job counts the same hours twice, unless that customer actually cancels.

**What the difference contains.**

1. Cash extras: overtime, faster freight, material bought off-cycle or part-used. Call this C.
2. Broken setups: stopping one job and resuming it later adds S hours. In a full shop each hour is worth λ, the margin earned per bottleneck hour. In a shop with idle time it is worth about zero.
3. Delay to others: N jobs are waiting, each slips by T, and each hour of slip costs d. This is N × T × d. It averages over jobs with room in their due date (cost zero) and jobs that go late (cost high).
4. Extra mistakes: rushing skips checks. The added remake chance r times the remake cost K.

So the lowest fee that breaks even is:

    F = C + S×λ + N×T×d + r×K

**The queue term is the one that moves.** With random arrivals and a shop busy a fraction ρ of the time, the simplest queue model gives about ρ/(1−ρ) jobs in the shop. That is 4 jobs at 80% busy, 9 at 90%, and 19 at 95%. Cost rises steeply just before the shop is full.

**Worked example.** A $900 job with T = 4 hours, C = $60, S = 1 hour, λ = $120, d = $3 per job-hour, r = 5 points and K = $500 (so r×K = $25).

| Shop busy | Jobs waiting | Break-even fee | Share of price |
|---|---|---|---|
| 30%, idle time available | 0.4 | $90 | 10% |
| 80% | 4 | $253 | 28% |
| 90% | 9 | $313 | 35% |
| 95% | 19 | $433 | 48% |

Turned around: a flat 25% fee ($225) covers its cost only while fewer than about 2 jobs are waiting, or about 63% busy. A 50% fee ($450) holds until about 20 jobs, or 95% busy.

**Consequences.**

- *A percentage is the wrong shape.* C, S and r×K barely depend on price, and the queue term depends on hours. On a $150 job, 25% is $37, which does not even cover the $60 of cash extras. A rush fee needs a dollar floor plus a part that rises with hours and queue length.
- *A lost customer changes the answer.* If a bumped customer leaves, add that job's margin, less whatever refills the slot, plus their future orders. Even a 10% chance on a $400-margin job adds $40.
- *Due dates matter more than position.* If every waiting job still ships on time, term 3 is close to zero. Check for that before quoting.
- *Rush cannot be sold to everyone.* For jobs of similar length, reordering only moves waiting from one customer to another. As the rush share grows, rush jobs start delaying each other and the promise stops being true. The number of rush slots needs a cap as well as a price.
- *Outsourced work is different.* When a trade partner makes the sign, the shop's own T is near zero. The fee is then the partner's surcharge, plus freight, plus staff handling, plus the risk that the partner is late.
- *This is a floor.* The ceiling is what being on time is worth to the buyer, and for a store opening that can be far higher.

**Answer.** The fee covers its cost when it exceeds cash extras, broken setups, added remake risk, and the lateness pushed onto the jobs it jumps. With idle time or loose due dates, almost any fee does. Near full load, a flat percentage often does not.

**Weakest assumption.** d is treated as constant per hour. Real lateness is a cliff at the due date, so averages will understate the cost of bumping one job that is due tomorrow.

## Corpus answer

Searched after the section above was written. The cloud session's network settings blocked opening the pages, so this rests on search summaries, not full texts.

- **Trade practice is a flat percentage or a flat dollar add-on.** Sign shops posting on [Signs101](https://www.signs101.com/threads/rush-fees.177869/) and [its other rush threads](https://www.signs101.com/threads/how-do-you-handle-rush-orders.182658/) mention 15–25%, 50%, 1.5 times shop rate, or $50 and $100 steps by urgency. Print shops run from about 25% to 100% or more for same-day work. Nothing found ties the fee to how full the shop is.
- **Shop-management writing frames it as opportunity cost.** [Paperless Parts](https://paperlessparts.com/can-we-get-the-parts-sooner-sure/) describes a shop that got fewer expedite requests once it charged for them. A [scheduling vendor](https://www.fabrico.io/blog/rush-order-changes-cost/) defines the cost as making it now versus making it at the normal lead time, and lists changeovers, start-up scrap and overtime.
- **Queueing economics has the general result.** In the literature following [Mendelson and Whang (1990)](https://ideas.repec.org/a/inm/oropre/v38y1990i5p870-883.html), the best priority price equals the delay cost a customer imposes on everyone else. [Later work](https://www0.gsb.columbia.edu/faculty/cmaglaras/papers/RMQueueingYaoetal.pdf) uses the same rule. One [follow-up paper](https://koreascience.kr/article/CFKO200819463956062.pdf) adds that this price alone may not get customers to report their urgency honestly.

## Comparison

**Rediscovered.** The core rule, that the fee should equal the lateness imposed on others plus the direct extras, is the known queueing result. Comparing "now" with "normal lead time" is also standard.

- **What the derivation adds for a sign shop:** the point where a flat percentage stops covering its cost, and why small jobs need a dollar floor. Trade advice often says "opportunity cost" without separating a delayed job from a lost one. That is an application of the known result, not a new idea.
- **What the derivation missed:** customer behavior. A fee also reduces how many people ask, and it sorts real emergencies from habitual ones. The derivation took rush requests as given. This may matter more day to day than the exact fee.
- **Not a corpus error.** A flat percentage is simple to quote and can be right on average for a shop with a steady load.

## Possible use

A rule to test against real job records, not a recommended price:

1. Check whether any waiting job would miss its due date. If one would, price that job's lateness or decline.
2. Charge a dollar floor that covers cash extras, one broken setup and remake risk.
3. Add an amount per bottleneck hour that steps up when the queue is long.
4. Cap rush jobs per week.
5. For partner-made signs, pass through the partner's surcharge and freight, plus handling.

The numbers to pull first are bottleneck hours per job, jobs waiting when each rush was accepted, and how many other jobs then shipped late.
