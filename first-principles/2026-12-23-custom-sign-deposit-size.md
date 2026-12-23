# What deposit should a custom sign shop collect, and why?

Date: 2026-12-23 | Category: **rediscovered** | Confidence: 0.65

## 1. First-principles answer (derived before searching)

**Primitives.** A custom sign has one buyer. The moment material is cut to a name, its resale value falls to roughly zero. So production turns shop cash into something only one person wants. Three facts follow:

- The shop spends in stages: design, material, fabrication, install.
- Until handover, the shop holds something the buyer wants. After install, it holds nothing it can practically take back.
- Whoever is ahead on cash can hurt the other by walking away.

A deposit is therefore not mainly "good faith" or a loan. It sets who is ahead at each stage.

**Symbols.** P = price. C = total direct cost. m = P - C, gross margin. s = cost already sunk when a stage starts. k = cost of that stage. d = total cash collected before the stage starts. Salvage is taken as zero.

**Condition 1: the shop survives a vanishing buyer.** Cash in hand covers everything sunk by the end of the stage:

    d >= s + k

**Condition 2: the shop still wants to finish.** The unpaid balance covers the cost still to be spent:

    P - d >= C - s,  so  d <= m + s

**Condition 3: the buyer walks only when stopping is right.** Finishing makes sense when the sign's value to the buyer exceeds the remaining cost, C - s. The buyer decides by comparing that value with the remaining bill, P - d. The two decisions match when P - d = C - s, so d = m + s. That is the same line as Condition 2: one number is both the most the shop can hold without losing its reason to finish and the amount that makes the buyer's decision correct.

**Result.** At each stage:

    s + k  <=  deposit  <=  s + m

The band is open only if **k <= m**: the cost of a stage must not exceed the job's gross margin. This gives a rule for how many payments a job needs, not just how big the first one is. Split the job until no stage between payments costs more than the margin.

**Worked example (illustrative numbers, not Brand 9 data).** Price 100: design 5, material 20, fabrication 20, install 10. C = 55, m = 45.

| Payment point | Sunk (s) | Next stage cost (k) | Band for total collected |
|---|---|---|---|
| Before design, material and fabrication | 0 | 45 | 45 to 45 |
| Before install | 45 | 10 | 55 to 90 |

One deposit of about 45% covers everything up to install, and the shop should hold at least 55% before the crew goes out. Leaving 10% to the end is enough to keep the shop motivated.

**What this says about particular jobs:**

1. **50% down** meets both conditions only if gross margin is at least 50% *and* cost before the next payment is at most 50% of price. It is a margin statement in disguise.
2. **Thin-margin jobs need more payments, not a bigger deposit.** At 25% margin with 65% of price spent before install, no single deposit satisfies both sides.
3. **Trade-printed orders** commit nearly all cost in one step, so k is about C. The shop needs d >= C, and payment in full does that. But full payment removes the buyer's leverage (Condition 2 fails), so something else has to protect the buyer: card dispute rights, reviews, a reprint promise.
4. **Small orders** should be paid in full anyway. A second collection has a fixed cost that outweighs the balance it protects.
5. **Collect the balance before install, not after.** Install is when the shop's leverage disappears.

**Correction made while writing.** My first pass used one sunk-cost term for both conditions and gave a band always exactly one margin wide. That was wrong: Condition 1 uses cost at the *end* of the stage, Condition 2 at the *start*. Separating them produced the k <= m rule. This was fixed after the search below, by checking the example, not by anything the search returned.

**Weak points.** Zero salvage is too harsh for blanks and stock hardware. The model ignores buyers lost to a high deposit, the shop's reputation, and renegotiation. Margin here is price less direct cost, not net profit.

## 2. Corpus answer

Evidence limit: full pages were unreachable from this environment, so this rests on search-result summaries. Nothing below was read in the original.

- **Trade practice.** 50% at approval and 50% at delivery or install is the common pattern. Some shops take 100% below a threshold (one example: $2,500), some use 50/25/25, and some give established accounts terms. Reasons given: custom work can't be resold, materials are bought up front, and an installed sign is hard to take back. ([Signs101 on 50% down](https://www.signs101.com/threads/50-downpayment.138320), [Signs101 on electrical signs](https://www.signs101.com/threads/how-much-deposit-for-electrical-signs.25990/), [business.com](https://www.business.com/articles/requiring-deposits-construction))
- **Contract law.** UCC 2-708(2) lets a seller recover lost profit including overhead where the ordinary measure falls short; 2-704 covers finishing or salvaging unfinished goods. ([2-708](https://www.nysenate.gov/legislation/laws/UCC/2-708), [2-704](https://www.nysenate.gov/legislation/laws/UCC/2-704))
- **Economics.** Hold-up literature supports staged delivery and payment when one side makes a buyer-specific investment. ([CESifo WP 3533](https://www.cesifo.org/DocDL/cesifo1_wp3533.pdf) and [Schmitz, CEPR DP17109](https://repec.cepr.org/repec/cpr/ceprdp/DP17109.pdf) are related, not exact matches.)
- **Florida.** Section 489.126 attaches permit and start deadlines when a contractor takes more than 10% up front on *residential* work. Summaries describe it as a trigger, not a cap. Whether it reaches any given sign job was not checked. ([2025 text](https://flsenate.gov/Laws/Statutes/2025/0489.126))

## 3. Delta: rediscovered

The derivation lands on known answers: roughly half down, balance before install, full payment on small jobs. The upper limit, margin plus sunk cost, appears to be the law's lost-profit measure reached from incentives.

The one piece the search did not show is the condition underneath: 50% is right only at about 50% margin, and the number of payments follows from stage cost versus margin. Four searches is too thin to call that novel.

## 4. Commentary

- **Testable on real jobs.** For any recent job, compare direct cost before the balance was due with gross margin. Where cost was larger, one deposit was not enough and a middle payment was warranted.
- **Paid in full before ordering** from a trade printer is consistent with this result. The matching duty is a clear reprint or refund promise, since the buyer gives up their leverage.
- **Not legal advice.** Check the Florida statute's current text before using it to set a policy.
