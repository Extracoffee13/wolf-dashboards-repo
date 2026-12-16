# First-Principles Spike — 2026-12-16

**Question:** Is price-per-square-foot the right pricing unit for a sign shop like Brand 9 Signs?

**Delta category:** `rediscovered` (with one partly novel lever: sheet quantization)
**Confidence:** 0.75

## First-principles answer (written before any retrieval)

**Primitives.** A sign shop sells a physical object plus the labor to design, make and install it. Every dollar of cost comes from one of these drivers:

1. **Job-fixed costs** — quoting, customer back-and-forth, proofing, file prep, order entry, invoicing. Paid once per job whether the sign is 1 sq ft or 100.
2. **Design-fixed costs** — paid once per unique design, not per copy.
3. **Piece-fixed costs** — loading a sheet, weeding, masking, packing, one install trip / hole set per piece. Paid per physical unit.
4. **Area-variable costs** — substrate, ink, laminate, print-head time. These genuinely scale with area.
5. **Perimeter / path-variable costs** — CNC router or plotter time, edge finishing, returns on channel letters. These scale with *edge length*, not area. A 24" letter "M" has far more path than a 24" rectangle.
6. **Quantization waste** — substrate comes in 4x8 / 4x10 sheets or fixed-width rolls. A 49"-wide sign burns a second sheet width. Cost is a step function of dimensions, not a smooth function of area.
7. **Risk / difficulty** — install height, permits, structural, electrical.

So the true cost function is approximately:

`C = F_job + F_design·d + n·(F_piece + a·A + p·P) + waste(dims, sheet) + risk`

**What does $/sq ft do?** It collapses every term onto `A`. That is accurate only when the area term dominates — large, simple, flat, printed rectangles (banners, ACM panels, coroplast, wall graphics) where F_job is amortized over a lot of area and perimeter grows only as √A.

**Predicted failure modes of pure $/sq ft:**
- **Small jobs are underpriced.** A 1 sq ft sign at $12/sq ft = $12 but F_job alone may be $25–$60. → Shops *must* add a minimum order / setup fee. Prediction: nearly every shop has one.
- **Large plain jobs are overpriced relative to cost** (F_job amortized to ~0) → shops will offer volume tiers / sliding $/sq ft that falls with size. Prediction: tiered pricing exists.
- **Shaped/dimensional work is mispriced** because cost tracks perimeter and letter count. Prediction: channel letters and dimensional letters are priced per letter or per inch of letter height, not per sq ft.
- **Sheet breakpoints** create cliffs; a smart shop prices to nest (sizes that fill sheets) — a margin lever customers can't see.

**Why $/sq ft survives anyway.** Two reasons from primitives:
- *Value tracks area too.* A sign's job is to be read from distance; legible distance scales roughly linearly with letter height, so visible "reach" scales with height and the face area the customer buys scales with height². Customers intuitively accept "bigger costs more."
- *Legibility of the quote.* A single scalar the customer can multiply in their head lowers quoting friction (which is itself F_job). The unit is a coordination device, not a cost model.

**Conclusion.** $/sq ft is the right *communication* unit for flat print and the wrong *cost* unit for everything else. The correct internal model is the multi-term one above; the external price should be: `max(minimum, setup + tiered $/sq ft)` for flat print, and per-letter/per-inch for dimensional work. The hidden lever is quantization — design to the sheet.

## Corpus answer (retrieved after the derivation)

What the trade press and shop forums say (Signs of the Times, Signs101, SignShop, shopVOX, SignWarehouse, pricing calculators):

- **Price each sign type in its own unit.** Cabinet / flat signs: $/sq ft of face. Channel letters: per vertical inch of letter height (forum example: ~$19/in remote, $21 raceway, $22 reverse), or per letter scaled by height. Vinyl: per sq ft or per letter **plus an install minimum**.
- **Minimums and fixed fees sit on top.** Raceway channel sets with a $400 minimum; calculators add install fees and design fees to the area-based face price; per-letter pricing adds a base fee.
- **Tiers by size.** Shops set a $/sq ft rate and adjust it for small sizes and quantities; larger jobs get lower $/sq ft.
- **Sq ft is the ballpark, cost-plus is the truth.** Estimators are told to use sq ft / per-inch for quick budgets but to work out real costs; time-and-materials is used as a cross-check. Cost-based pricing dominates electric signs. Lifts, cranes and bucket trucks are direct costs that sq ft rates miss.
- **Hybrid:** "price by category, then break it down into a unit the customer understands" (per sq ft, per letter, per sign).

## Comparison

| Prediction from primitives | Corpus | Match |
|---|---|---|
| Small jobs need a minimum / setup fee | Install minimums, $400 channel minimum, design/setup fees | ✅ |
| Volume / size tiers with falling $/sq ft | Size ranges, larger = lower rate | ✅ |
| Dimensional work priced per letter / inch, not area | Channel letters per vertical inch / per letter | ✅ |
| $/sq ft is a communication unit, not a cost model | "Convert to a unit the customer understands"; sq ft for ballpark, cost-plus for truth | ✅ |
| Install/risk is a separate term | Lifts, cranes, permits called out as missed by sq ft | ✅ |
| Perimeter (router path) is a cost driver distinct from area | Implicit in "complexity", not stated as a driver | partial |
| Sheet/roll quantization creates price cliffs; design-to-sheet is a margin lever | Not found in the pricing literature retrieved | ➕ novel-ish |

## Commentary

The derivation reproduced the orthodox answer almost term-for-term: minimums, tiers, per-inch letters, and the "sq ft for the customer, costs for the estimator" split. That is a clean `rediscovered` — the cost function `C = F_job + F_design·d + n·(F_piece + a·A + p·P) + waste + risk` is effectively what the trade press means by "price by category, then convert."

Two things the primitives surfaced more sharply than the corpus:
1. **Perimeter as an explicit cost axis** for CNC/routed work (HDU, acrylic letters, dimensional art). For Brand 9's ShopBot work this argues for quoting routed pieces on path length / letter count, not face area.
2. **Quantization** — a 49" sign costs a second sheet width. This is already how Brand 9 orders from partners ("fill sheets, ship pieces"), but it doesn't appear in the pricing literature as a *pricing* lever. Offering "sheet-friendly" sizes at a visible discount is a defensible margin play.

Action for Brand 9: externally keep `max(minimum, setup + tiered $/sq ft)` for flat print; internally check every quote against the multi-term cost; quote routed work on path/letters.

## Sources
- [Signs of the Times — A Sign Pricing Primer](https://signsofthetimes.com/a-sign-pricing-primer/)
- [Signs of the Times — Crunch Numb3rs](https://signsofthetimes.com/crunch-numb3rs/)
- [Signs101 — vertical inch channel letter pricing](https://www.signs101.com/threads/vertical-inch-channel-letter-pricing.180201/)
- [Signs101 — sign pricing methods](https://www.signs101.com/threads/sign-pricing-methods.35598/)
- [SignWarehouse — basic guide to pricing signs](https://signwarehouse.com/blogs/content/a-basic-guide-to-pricing-signs-banners-and-signs)
- [RaftLabs — sign pricing calculator](https://www.raftlabs.com/tools/sign-pricing-calculator)
- [Blink Signs — channel letter sign cost](https://blinksigns.com/channel-letter-sign-cost/)
