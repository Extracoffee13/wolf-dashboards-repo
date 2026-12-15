# First-Principles Spike — 2026-12-15

## Question
**Is price-per-square-foot the right pricing primitive for signs?**

Picked from: self-generated (backlog file did not exist; created with this question plus five follow-ups). Relevance: Brand 9 Signs quoting, shop pricing, Signs365 sheet ordering.

---

## 1. First-principles answer (written before any retrieval)

**Start from what a price must do.** A price must (a) cover the cost of producing *this* order, (b) capture a share of the value the customer gets, and (c) be legible enough that a customer can compare and say yes quickly. A "primitive" is good if it tracks the thing that actually drives (a) while staying simple enough for (c).

**Decompose the cost of one sign order into its drivers.**

1. **Fixed per order (F):** quoting, file prep/proofing, design touch, machine setup, order entry, payment handling, packing. Roughly constant whether the sign is 1 sq ft or 40 sq ft.
2. **Per piece (P·n):** handling, trimming, grommets/stakes/hardware, inspection, bagging. Scales with count, not area.
3. **Area-driven (A):** ink, vinyl, laminate, banner material, print time on a wide-format printer. This *is* proportional to square feet.
4. **Path-driven (L):** CNC routing, contour cutting, weeding, edge finishing, frames, channel-letter returns, LED strings. Scales with perimeter / cut length / letter count — which grows like √area for a rectangle, and with *complexity* (letter count, font detail) for cut work.
5. **Quantized material (S):** rigid substrates (PVC, ACM, coroplast, acrylic) are bought by the sheet. Real material cost = sheets consumed, which is a step function of how pieces nest. A 25"×49" piece on a 48"×96" sheet burns most of a sheet; a 24"×48" piece nests 4-up. Same area ±5%, very different cost.
6. **Logistics (T):** shipping is dimensional-weight and has step functions at oversize/freight thresholds; installation is a trip charge + per-piece + access (height, lift, permits).

So true cost ≈ **F + P·n + a·Area + l·Path + S(nest) + T(dims, site)**.

**When does $/sq ft approximate that?** Only when the `a·Area` term dominates — large-format prints and banners above some size, where F and P are amortized and path cost is just a rectangle trim. Then $/sq ft is nearly right.

**Predicted failure modes:**
- **Small signs are underpriced** by flat $/sq ft because F dominates. Prediction: shops will impose minimums or rising $/sq ft as size shrinks (effective price curve is concave — $/sq ft falls with size).
- **Large signs are overpriced** by flat $/sq ft (F amortizes away) — expect volume/size tier discounts.
- **Cut/letter products don't scale with area at all.** Channel letters, dimensional letters, routed HDU: cost tracks letter count × height (returns, LEDs, cut path). Expect these to be priced per letter or per inch of letter height, not per sq ft.
- **Rigid sheet goods hide a step function.** Two quotes at the same area can differ by a full sheet. A $/sq ft price that ignores nest yield leaks margin on awkward sizes and leaves money on the table for customers who could choose a sheet-friendly size.
- **Value is orthogonal to area.** A 24"×18" real-estate yard sign's value is tied to a six-figure transaction; a 3'×8' banner for a yard sale is worth little. Area is a cost proxy, not a value proxy.

**Conclusion (first-principles):** $/sq ft is a good **interface** (customer-legible, comparable across vendors) but a poor **cost primitive**. The right model is a **two-part tariff — fixed setup/minimum + a variable rate keyed to each product family's real cost driver**: area for prints/banners, letter count × height for letters, sheets consumed (nest yield) for rigid goods, plus logistics step functions. Then *publish* it as $/sq ft (or a size grid) where area dominates, and as a size/qty matrix elsewhere. Layer value pricing on top for high-value-context buyers (builders, real estate, government) where the cost-based price is a floor, not the price.

Confidence before retrieval: ~0.75.

---

## 2. Corpus answer (retrieved after)

Industry orthodoxy (Signs of the Times "A Sign Pricing Primer" and "Pricing Principles"; signs101 forum threads on minimums/setup fees; Sign Warehouse pricing guide; sign-business training material "The problem with sq ft pricing"):

- Two dominant conventions: **area (square-foot) pricing** and **cost-based pricing** (time + materials). Square-foot and "per inch" methods are acknowledged as quick budget tools; the "scrupulous estimator" should still compute actual cost and make sure the formula unit's cost is accurately known.
- **Small signs are the main pain point**: hardware and fixed costs don't scale with area. Shops respond with **shop minimums** (e.g., ½ hour of shop rate + materials), small **setup fees**, or math that **raises $/sq ft as size shrinks** / higher per-square-inch tiers for tiny pieces.
- Large signs: shops ask whether to lower $/sq ft past a size; anecdotal, unsettled.
- Channel letters / dimensional letters are conventionally priced per letter / per inch of height; illumination is an adder on top of face area.
- Trainers recommend **time-based / cost-based** pricing over pure sq ft; printing-industry sources note automated job-costing software (matrix pricing) pushing shops toward cost-based.
- Competitive anchor: don't undercut the local $/sq ft just to win work.

Not prominent in what I found: explicit treatment of **sheet nest yield as a pricing primitive**, or framing $/sq ft as an *interface layer* distinct from the cost model.

---

## 3. Delta

**Category: rediscovered**

Every core prediction (small-sign underpricing → minimums/rising $/sq ft, size tiers, per-inch letters, cost-based as the "real" method, sq ft as a quick budget tool) matches the corpus. The reasoning was validated, not overturned.

## 4. Commentary

- The corpus treats pricing as *pick a method* (sq ft vs. cost-based). The first-principles framing splits it into **cost model** (multi-driver) vs. **published interface** (sq ft / size grid). That's a small framing gain — not strong enough to call "novel," but useful for Brand 9: keep the online store's size grid simple, keep the cost model honest underneath.
- The **sheet-yield step function** is the most actionable sliver for Brand 9 specifically (rigid PVC/ACM/coroplast through Signs365). The forum corpus barely touches it; it's already encoded in the `b9-partner-sheet-economics` skill, which this spike independently re-derives. Action idea: nudge customers toward sheet-friendly sizes in the store (e.g., 24×48, 24×36, 18×24) and price awkward sizes at the next sheet-fraction.
- The corpus is mostly forums and vendor blogs; dollar figures are anecdotal. The qualitative structure is consistent enough to trust.

Sources:
- [Signs of the Times — A Sign Pricing Primer](https://signsofthetimes.com/a-sign-pricing-primer/)
- [Signs of the Times — Pricing Principles](https://signsofthetimes.com/pricing-principles/)
- [Sign Warehouse — A basic guide to pricing signs](https://signwarehouse.com/blogs/content/a-basic-guide-to-pricing-signs-banners-and-signs)
- [signs101 — price minimum](https://www.signs101.com/threads/price-minimum.15309/)
- [signs101 — set up fee](https://www.signs101.com/threads/set-up-fee.29410/)
- [signs101 — sign pricing methods](https://www.signs101.com/threads/sign-pricing-methods.35598/)
- [The problem with sq ft pricing](https://bss-v2.pages.dev/courses/profitable-sign-pricing/problem-sq-ft-pricing)
- [PRINTING United — Aligning Cost Based Pricing to your Business Strategy](https://printing.org/detail/resource/Aligning-Cost-Based-Pricing-to-your-Business-Strategy)
