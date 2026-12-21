# First-Principles Spike — 2026-12-21

**Question:** Is price-per-square-foot the right primitive for pricing rigid signs, or does it systematically misprice small and large jobs?

*Source of question:* `first-principles-backlog.md` did not exist; created it and generated this question (signage-industry primitives / Brand 9 operations).

## First-principles answer (written before any retrieval)

**Primitives.** A sign shop sells a physical object, but what it actually spends is four separate things, each with its own driver:

1. **Per-job fixed cost (F).** Quote, file intake, art prep / vector rebuild, proof cycle(s), job setup on the printer or router, order admin, invoicing, a packing event, a shipment. These happen once per job whether the job is one 12×18 yard sign or forty 4×8 panels. For a shop like Brand 9, where the scarce resource is owner/agent attention, F is mostly *time*, and proof turns are the most variable piece of it.
2. **Per-piece cost (p).** Handling each piece off the machine: weeding, edge finishing, drilling grommets, inspection, bagging, labeling. Scales with piece count, roughly independent of size.
3. **Per-area cost (a·A).** Substrate, ink, laminate, print-head time. This is the only term that is truly linear in square feet.
4. **Per-edge cost (e·P).** Router/knife time scales with cut *perimeter* and complexity (contours, interior holes, radii), not with area. A 2×2 star costs more cut time than a 2×2 square.

So true cost is roughly **C = F + n·p + a·A + e·P**, plus a nonlinear correction:

5. **Sheet-yield step function.** Rigid substrate is bought in fixed sheets (4×8, 4×10). Cost per piece is a staircase: a 25×37 piece wastes most of a quarter sheet; a 24×36 doesn't. Material cost is really `ceil(pieces / pieces_per_sheet) × sheet_cost`, not `area × $/sqft`. Waste can be 0% or 40% for nearly identical sizes.

**What $/sqft does.** Pricing at a single rate R per square foot asserts C ≈ R·A. That only holds where F, n·p and e·P are small relative to a·A — i.e., mid-to-large, simple-shape, nesting-friendly jobs. Consequences follow mechanically:

- **Small jobs are underpriced.** One 18×24 = 3 sqft. At $10/sqft that is $30, but F alone (a proof turn, setup, a shipment) can exceed $30. Every small job loses money unless something else patches it.
- **Large jobs are overpriced relative to cost**, because F is amortized and a·A is cheap. That invites competitors who price closer to marginal cost — large jobs are where you lose bids.
- **Complex shapes are underpriced** (perimeter isn't in the formula), **simple rectangles overpriced**.
- **Awkward sizes are underpriced** (waste isn't in the formula).

**Why the industry would still use it.** $/sqft is legible to customers, fast to quote, and comparable across vendors. Its errors are predictable, so the expectation is that the market bolts on patches rather than replacing it: (a) a **minimum order / minimum charge** to cover F on small jobs; (b) **setup or art fees** as explicit F; (c) **quantity tiers** that discount the rate as n grows (amortizing F and p); (d) **add-on charges** for contour cut, holes, grommets (crude e·P and p terms); (e) **fixed per-size price grids** for standard sizes (which silently bake in sheet yield).

**Prediction about the corpus.** I expect the orthodox answer to be: "price by square foot, with a minimum, setup fees, quantity breaks and finishing add-ons," and possibly "cost-plus / time-and-materials for custom work." I expect it *not* to state the perimeter term or the sheet-yield staircase explicitly as pricing primitives, and to treat the minimum charge as a rule of thumb rather than as an estimate of F.

**The reframe.** $/sqft isn't wrong; it is the linear term of a four-term cost function wearing the costume of the whole thing. The right move is to price from the decomposition and *present* as $/sqft (or per-size grid) when that is what customers compare. For an agent-run shop the decomposition matters more, because F is measurable per job (proof turns, minutes of agent/owner time, ship events) and can be priced directly. The diagnostic: for any job, compute F / total price. If it is over ~50%, the $/sqft quote is a fiction and the minimum is doing all the work.

**Confidence in derivation:** high on the structure; medium on the claim that the corpus omits perimeter and sheet-yield.

## Corpus answer (retrieved after the derivation)

- Standard practice: multiply area by a per-type $/sqft rate, then add separate lines for design, install, illumination, permits ([RaftLabs calculator](https://www.raftlabs.com/tools/sign-pricing-calculator), [SignWarehouse guide](https://signwarehouse.com/blogs/content/a-basic-guide-to-pricing-signs-banners-and-signs), [Signs of the Times](https://signsofthetimes.com/a-sign-pricing-primer/)).
- **Shop minimums** of roughly $25–$85, or a ~$15 setup fee on small jobs in place of a higher minimum; some shops always add setup to print-ready art ([Signs101: shop minimum](https://signs101.com/threads/whats-your-shop-minimum.86967/page-2), [Signs101: price minimum](https://www.signs101.com/threads/price-minimum.15309/)).
- Non-standard work is priced as time-and-materials or with a custom price list.
- CNC work: practitioners price by **machine time** (CAM-estimated run time × shop rate + substrate), by **linear inch/foot of cut**, or by **flat per-sheet table fee** (~$100/sheet). One user explicitly asks about perimeter × copies at feed rate + travel overhead ([Signs101: quoting on router](https://www.signs101.com/threads/quoting-on-router.180449), [Signs101: CNC pricing](https://signs101.com/threads/cnc-pricing-for-other-sign-shops.177575), [Signs101: flatbed time](https://www.signs101.com/threads/flatbed-cutter-users-how-do-you-estimate-time.166855)).
- Yield/waste: ~10%+ waste even with tight nesting; a 4×8 sheet yielding 144 pieces by shear vs ~110–120 by CNC after tool width and margins ([Sign Media](https://www.signmedia.ca/?p=51422)).
- Job-costing guidance warns that setup, changeover and design time go untracked, so price ends up material + gut-feel markup ([Beancount job-costing guide](https://beancount.io/blog/2026/07/17/custom-sign-shop-bookkeeping-job-costing-guide.md)).

Caveat: the corpus is mostly forum threads and vendor blogs, not price surveys.

## Delta category: **rediscovered**

The derivation predicted the orthodox structure almost exactly: $/sqft base + minimum + setup fee + add-ons + time-and-materials for custom. My prediction that the corpus would *omit* the perimeter term and sheet yield was **wrong**. CNC practitioners already price by linear cut length, machine time, and flat per-sheet fees. Those are the e·P and sheet-staircase terms, arrived at from the shop floor.

## Commentary

- **Where the derivation added something:** the corpus has the patches but not the unifying cost function. It treats minimums, setup fees, linear-foot cut pricing and per-sheet fees as separate rules of thumb. The four-term decomposition `C = F + n·p + a·A + e·P` (plus a sheet staircase) shows they are all one fix: they put back the terms that $/sqft leaves out. The **F / price diagnostic** (if fixed cost is over ~50% of the quote, the $/sqft number is fiction and the minimum is doing the work) did not appear in what I retrieved. It is a framing, not a new fact, so it doesn't lift the category to *novel*.
- **Calibration lesson:** I was overconfident that practitioners lacked the perimeter/yield terms. People who run the machine learn the machine's cost drivers. Reasoning recovered the structure; retrieval corrected an overconfident claim about what others don't know.
- **Brand 9 application:** for agent-run quoting, measure F per job directly (proof turns, owner/agent minutes, ship events) and check every small-job quote against it before it goes out. Keep $/sqft or a per-size grid as the way the price is *shown* to customers, not the way it is *calculated*.

**Confidence:** 0.75
