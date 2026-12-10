# First-Principles Spike — 2026-12-10

**Question:** Is price-per-square-foot the right pricing primitive for a sign shop?

**Delta category:** novel (core answer rediscovered; the geometric-driver framing is not in the corpus)
**Confidence:** 0.6

---

## 1. First-principles answer (derived before any retrieval)

Start from what a sign *is* to the shop: a bundle of physical operations performed on stock material, plus a decision the customer made. Price has to cover the cost of the operations and should capture some of the value of the decision. So ask two separate questions: what does the cost scale with, and what does the value scale with?

**What drives cost.** Take a sign apart into the operations it needs and ask what physical quantity each one scales with:

| Operation | Scales with | Shape of the curve |
|---|---|---|
| Quote, proof, file prep, customer contact | number of *jobs* and *designs* | fixed per job / per design |
| Machine setup (load media, calibrate, zero the CNC) | number of *runs* | fixed per run |
| Substrate | number of *sheets consumed*, not area | step function: stock is sold in sheets (4×8 for PVC/ACM/coroplast) |
| Printing / laminating | area | roughly linear |
| Routing / cutting / weeding | *cut length* (perimeter + internal contours) | linear in perimeter, not area |
| Handling, packing, shipping | number of *pieces* and the largest dimension | per piece, with jumps at freight thresholds |
| Install | number of *pieces*, mounting height, wall type, travel | per site + per piece |

Only one line in that table (print) is actually linear in square feet. Substrate looks linear in area but is really quantized: a 4×4.1 ft panel uses almost the same stock as two 4×4 panels, because the extra 0.1 ft forces a second sheet or an offcut that may never be used. Cutting scales with perimeter, so a 2×2 ft sign with 40 small letters can take longer on the router than a plain 4×8 rectangle. And the fixed costs per job and per run are the biggest share of a small sign's cost.

Some consequences:
1. **Square-foot pricing overcharges large simple signs and undercharges small complex ones.** The fixed costs get spread over the area, so the true cost per sq ft falls steeply as size goes up. A flat $/sq ft therefore needs a *minimum charge* (or a rate that drops in tiers) just to stay solvent on small jobs.
2. **The real cost function is**
   `cost ≈ F_job + F_design·designs + F_run·runs + sheets·c_sheet + area·c_print + cutlength·c_cut + pieces·c_handle + install(site, pieces, height)`.
3. **Nesting yield is a pricing lever, not just a production detail.** Two orders with the same square footage can need different sheet counts. A shop that quotes in sq ft but buys in sheets is betting on the yield. Quoting sizes that nest cleanly (fractions of a 4×8) creates margin.
4. **Per-letter / per-inch pricing for channel letters** follows from the same logic: there, cost is driven by letter count and letter height (return length ≈ perimeter × depth), not face area. So the industry should already price those per letter, and I predict it does.

**What drives value.** For the customer, a sign is worth what it does: it gets seen from a certain distance (which fixes letter height and so area), it signals legitimacy, and it meets a requirement (permit, builder spec, a deadline). Value goes up with *visibility* and *consequence*, not with area. A $40 coroplast "Model Open" sign on a builder's lot can be worth thousands in walk-ins. So area isn't a value primitive either; it is only loosely tied to visibility.

**Why sq ft survives anyway.** It is *legible*: a customer can check it, it can be compared across shops, and it is quick to quote. It is a communication primitive, not a cost or value primitive. The stable setup is: quote in sq ft (or per piece) on the outside, cost from the driver equation on the inside, and keep a minimum charge to bridge the gap.

**Answer:** No. Square footage is a good *quoting* unit and a poor *costing* unit. The right primitive is a driver-based cost: job + run + sheets + perimeter + pieces + site. Wrap it in a legible sq-ft or per-piece price with a minimum charge, and add a value premium when the consequence is high (deadline, builder spec).

## 2. Corpus answer (retrieved after)

- Trade press and shop-management software describe pricing as **cost-plus by cost category**: Materials + Labor (+ burden) + Overhead, times a profit margin (Signs of the Times "A Sign Pricing Primer"; shopVOX's formula). Overhead is converted into a burdened hourly shop rate.
- **Square-foot and "per inch / per letter" methods are called shortcuts** for quick budget numbers. Signs of the Times warns estimators to work out actual costs instead, and consultants say they are fine for simple signs "as long as you've accurately calculated the cost of the formula unit".
- **Channel letters are priced per letter**, and the mounting method sets the floor (raceway vs. wireway minimums).
- Markups differ by material (vinyl ≈ 10× vs. ACM ≈ 3–4×). Advice includes setting minimum order quantities so processing costs don't eat the profit, and "incorporate leftovers" into material calculations.
- Calculators treat install, design and illumination as separate lines on top of a $/sq ft face price.

## 3. Comparison

**Agreements (rediscovered):** sq ft is a shortcut and not a cost basis; minimum charges exist because of fixed costs; channel letters are priced per letter; design and install are separate lines. These follow directly from the cost table, and the corpus confirms them.

**Where the derivation goes further (novel):** the corpus splits cost by *accounting category* (materials / labor / overhead). The derivation splits it by *physical driver* (jobs, runs, sheets, perimeter, pieces, site). That difference matters:
- "Incorporate leftovers" is the corpus's weak version of **sheet quantization**. The corpus never says outright that material cost is a step function of sheets, or that quoting sizes which nest cleanly is a margin lever.
- **Cut length as the CNC/vinyl driver** is missing from the corpus entirely. It is folded into "labor hours", which hides why small, detailed signs lose money.
- The corpus treats sq ft only as an approximation of cost. The framing of sq ft as a **communication primitive** (legibility for the buyer), kept apart from the cost primitive, is not there.

**No corpus error found.** The corpus is right, but its unit of analysis is coarse.

## 4. Commentary

Reasoning first produced a sharper model than what came back from search. That isn't because the corpus is wrong; it's because the corpus is written for bookkeeping (cost categories) and not for operations (physical drivers). Brand 9 already uses part of this (whole-sheet economics with Signs365). The next step is to add the perimeter/cut-length and per-run lines to the quoting tool, so small detailed jobs stop being quietly subsidised by large simple ones.

Sources (retrieved after derivation):
- [Signs of the Times — A Sign Pricing Primer](https://signsofthetimes.com/a-sign-pricing-primer/)
- [Signs of the Times — Crunch Numb3rs](https://signsofthetimes.com/crunch-numb3rs/)
- [Sign Shop — Understanding Sign Pricing](https://signshop.com/?p=33738)
- [shopVOX pricing formula](https://shopvox.com/?p=378)
- [RaftLabs sign pricing calculator](https://www.raftlabs.com/tools/sign-pricing-calculator)
- [Blink Signs — channel letter sign cost](https://blinksigns.com/channel-letter-sign-cost/)
