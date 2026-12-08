# First-Principles Spike — 2026-12-08

**Question:** What should the price curve of a custom rigid sign (PVC / ACM / coroplast) look like as a function of size, and why?

*Backlog was missing, so this question was generated from current Brand 9 work (sheet ordering from print partners, shop pricing).*

## First-principles answer (written before any retrieval)

**Primitives.** A custom rigid sign (PVC, ACM, coroplast) has four cost layers, each with a different relationship to area A (sq ft):

1. **Per-order fixed cost F** — taking the order, file check / proof, payment handling, customer email, packing, a label. Independent of A. Call it $15–40 of real labor + overhead for a small shop.
2. **Per-piece cost P** — cut path, weed/trim, handling, QC per piece. Grows with piece count, weakly with perimeter (~√A), not with area.
3. **Area cost v·A** — substrate, ink, laminate. Truly linear in A *only if material is bought by the square foot*. It isn't.
4. **Sheet quantization** — substrate comes in 4×8 (32 sq ft) sheets. A supplier who buys whole sheets pays for ceil(yield) sheets, not A. The real material cost is v·32·⌈A_nested / 32⌉ minus whatever the offcut is worth (often ~0 for a small shop with no backlog to nest into).
5. **Shipping S(dimensions)** — not area-driven but *longest-edge*-driven. A piece over the parcel limit (≈ 96 in length+girth thresholds) jumps from parcel to freight: a step function, often +$100–250.

So true unit cost is:

  C(A, n) = F + n·P(√A) + v·32·⌈n·A/(32·η)⌉ + S(max edge)

where η is nesting efficiency (0.75–0.95).

**Consequences derived.**

- Cost per sq ft = F/A + P/A + (sheet term)/A + S/A. Every term except the pure material one falls as 1/A. So $/sq ft must be a *hyperbola*, not a flat rate: tiny signs are expensive per square foot, big ones approach the material+ink floor asymptotically.
- A flat $/sq ft price is therefore wrong at both ends: it loses money on small signs (F dominates) and overcharges, losing deals, on large ones.
- The correct public price shape is **price = base + rate·A**, i.e. a per-order/piece setup plus a linear rate. Equivalently a minimum charge plus a per-sq-ft rate — but a minimum is a crude approximation (a kink) of a smooth base term.
- **Sheet quantization creates a sawtooth.** A 4×8 sign uses 100% of a sheet; a 4×4 uses 50% and the other half is waste unless something nests into it. A 25×37 uses a sheet badly. So the cheapest price per sq ft is at sizes that tile a 48×96 sheet exactly (48×96, 48×48, 24×48, 24×36 ×? — 24×36 tiles 2×2 with a 24in strip left over). Pricing should either (a) charge by sheet-fraction consumed, or (b) average waste into the rate and push customers toward tiling sizes with "standard size" pricing.
- **Freight step** means there is a size cliff at ~8 ft / large-girth: price should show that cliff explicitly or the margin on the just-over-the-line size evaporates.
- **Quantity** discounts derive from the same equation: F is amortized over n, and nesting efficiency η rises with n. So qty discount is real and bounded — it converges to (P + v/η) per piece. Discounts beyond that floor are marketing, not economics.
- **Willingness to pay** is not cost. A buyer of a 12×18 yard sign compares to other yard signs (per-piece reference), a buyer of a 4×8 compares to a 4×8 (per-piece reference), almost no buyer thinks in sq ft. So the customer-facing frame should be per-piece at standard sizes, with $/sq ft being an internal cost model. The sq-ft rate is the seller's frame leaking into the buyer's.

**Prediction for the corpus.** The industry will price "per square foot with a minimum order", show tiered quantity discounts, and talk about standard sizes being cheaper — rediscovering most of this. It will under-discuss the sheet sawtooth and the freight cliff as explicit pricing structure, and will mostly present $/sq ft to buyers.

## Corpus answer (retrieved after the derivation)

Industry guides and Signs101 threads converge on:

- **Area × rate + add-ons.** Price = sq ft × per-substrate rate, plus install, design, illumination as separate lines.
- **Shop minimum.** Minimums of ~$25–85, justified as a fixed amount of "bookwork" per order; one rule: half an hour of shop rate plus retail material.
- **Small signs cost more per sq ft** because of fixed costs — stated, though usually as a rule of thumb rather than a curve.
- **Waste.** Even tight nesting leaves ~10%+ waste; some shops put ~25% waste into their tables. Material markups of ~2× for rigid stock, 3–4× for ACM/aluminum, ~10× for vinyl.
- **Whole-sheet vs prorated.** Shops disagree. Some charge the full sheet once the offcut is under ~24"; one says don't prorate ACM at all, charge sheet × 1.5–2. Several note that sq-ft pricing on ACM breaks because small offcuts are worthless, and lean toward per-sheet pricing.
- **Market anchor.** Don't price far below the local going $/sq ft rate.

Sources: [Sign Warehouse pricing guide](https://signwarehouse.com/blogs/content/a-basic-guide-to-pricing-signs-banners-and-signs), [Signs of the Times sign pricing primer](https://signsofthetimes.com/a-sign-pricing-primer/), [Signs101 shop minimum thread](https://signs101.com/threads/whats-your-shop-minimum.86967/page-2), [Signs101 how to charge for waste](https://www.signs101.com/threads/how-do-you-charge-for-waste.144967/latest), [Signs101 sheet nesting](https://www.signs101.com/threads/sheet-nesting.167423), [RaftLabs sign pricing calculator](https://www.raftlabs.com/tools/sign-pricing-calculator).

## Delta

**Category: rediscovered**, with a novel edge.

- **Rediscovered (most of it):** fixed cost + linear area rate; a minimum is the crude version of the base term; small signs cost more per sq ft; waste and sheet-quantization; the whole-sheet vs prorate argument. The corpus reaches this from shop experience; the derivation reached it from the cost equation. They match.
- **Novel edges the corpus mostly lacks:**
  1. *Write it as one equation* — C = F + n·P + v·32·⌈nA/32η⌉ + S(max edge). The corpus gives the pieces as separate rules of thumb and argues about them (prorate or not?). The equation settles the argument: prorate only when η is high, meaning a nesting backlog exists. With no backlog, charge the whole sheet.
  2. *The freight cliff.* No source treated the parcel-to-freight step as part of the price structure. For an online shop that ships every order, it is a step as big as the minimum.
  3. *The quantity-discount floor.* Discounts converge to P + v/η per piece; anything below that is marketing, not economics.
  4. *Buyer frame vs seller frame.* The corpus shows buyers $/sq ft. Buyers compare a piece to a piece (a 24×36 to a 24×36), so the public price should be per piece at sizes that tile a sheet, with $/sq ft kept as an internal cost model.
- **Corpus-error:** none. The prorate debate is a real disagreement, not an error: both sides are right under different η.

## Commentary

Reasoning got the shape. Retrieval got the numbers: the $25–85 minimums, 10–25% waste, and 2–4× markups could not have been derived. The derivation's value was settling a debate the corpus leaves open (prorating hinges on nesting backlog) and spotting two steps the corpus skips (freight, the discount floor). For Brand 9 this means: sell per piece at sizes that tile a 48×96 sheet, show the freight cliff, and never prorate sheet stock unless a nest backlog exists. That last rule is consistent with the existing fill-sheets / ship-pieces practice.
