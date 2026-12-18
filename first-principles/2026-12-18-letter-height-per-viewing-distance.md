# First-Principles Spike — 2026-12-18

**Question:** Why does the sign industry size letters at "1 inch of letter height per 10 feet of viewing distance"? Is that number derivable, and is it right?

**Delta category:** rediscovered
**Confidence:** 0.75

---

## 1. First-principles answer (written before any search)

**Primitive 1: the eye resolves angles, not inches.** Legibility is set by the angle a letter subtends at the eye, so required height scales *linearly* with distance. That's why every rule is "X feet per inch": the ratio is constant.

**Primitive 2: what 20/20 means.** The Snellen definition says a 20/20 eye can just identify a letter whose full height subtends **5 arcminutes**, with each stroke and gap at 1 arcminute.
5 arcmin = 5/60° ≈ 0.001454 rad.
At 10 ft (120 in): 120 × 0.001454 ≈ **0.175 in**.
So the *threshold* for a perfect eye is about 1 inch per **57 ft**.

**Primitive 3: threshold ≠ readable.** "Just identifiable 50% of the time in a lab" is not "read at a glance". Three multipliers apply:

| Factor | Reasoning | Multiplier |
|---|---|---|
| Real-world vision | Design for 20/40 (the driver-licence floor, and roughly typical for older adults), not 20/20 | ×2 |
| Glance / comfort reserve | Reading speed and accuracy level off at ~2–3× threshold size; signs are read in a glance, often in motion, at off-axis angles | ×2–3 |
| Font / contrast / lighting | Thin strokes, condensed faces, low contrast, glare and night all erode the margin | ×1–1.5 (absorbed into the reserve) |

**Chain:**
- 20/20 threshold: 0.175 in per 10 ft → **57 ft/in**
- 20/40 threshold: 0.35 in per 10 ft → **~29 ft/in** (the *maximum legibility* distance for a realistic viewer)
- 20/40 × 3 comfort reserve: ~1.05 in per 10 ft → **~10 ft/in** (the *comfortable / impact* distance)

So "1 inch per 10 ft" falls out of acuity × vision reserve × comfort reserve. It is a **comfort** number, not a **legibility limit**. A second number should exist about 3× larger (~30 ft/in), and it should be the one regulators use for "can it be read at all", because regulators set minimums.

**Primitive 4: dynamic viewers.** For a moving viewer, the distance needed is not a property of the sign. It is
`d = v × (t_detect + t_read + t_decide/maneuver)`,
with t_read ≈ 0.3–0.5 s per word. That gives **required distance**. Letter height is then `d / LI`, where LI is the legibility index from above. So copy length drives letter size as much as speed does. Every extra word on a roadside sign either costs letter height or costs distance.

**Prediction:** the corpus should hold two families of numbers: ~10 ft/in (industry "best impact") and ~30–40 ft/in (engineering/regulatory "max legibility"). Close-range accessibility code should land near the comfort slope, because it is written for low-vision users.

## 2. Corpus answer (searched afterward)

- **Sign vendors (signs.com, Signazon, etc.):** "every 1 inch of letter height gives 10 feet of readability *with best impact*". Their charts also show the same letters still readable out to roughly 3× that distance (for example, 3 in letters: best impact 30 ft, readable ~100 ft).
- **MUTCD / FHWA:** static highway-sign legibility distance is estimated at **30 ft per inch** of letter height.
- **FHWA CMS research:** for drivers with roughly 20/20 vision, a conservative factor of **40 ft/in** at the 90th–100th percentile. National Academies guidance caps the max LI at 40 ft/in.
- **Signage journal (IJSW):** parallel-mounted signs use LI = 10 ft/in, because the off-axis viewing geometry costs legibility.
- **2010 ADA 703.5.5 (signs 40–70 in high):** 5/8 in minimum under 6 ft, **plus 1/8 in per foot** beyond that. The marginal slope is 1.25 in per 10 ft (~8 ft/in), which is the comfort slope.

## 3. Comparison

| Quantity | First-principles | Corpus |
|---|---|---|
| Comfort / impact | ~10 ft/in | 10 ft/in (industry), ~8 ft/in marginal (ADA) |
| Max legibility, realistic viewer | ~29 ft/in (20/40) | 30 ft/in (MUTCD) |
| Max legibility, 20/20 | 57 ft/in (pure Snellen) | 40 ft/in (FHWA, real fonts) |

**Delta: rediscovered.** Both families of numbers were predicted before the search, and both came out within ~10% of the orthodox values. The one gap: pure Snellen (57) overestimates real 20/20 legibility (40). The ~1.4× penalty is the cost of real fonts, sign materials, glance time and contrast compared with a lab chart. That's a known and expected loss, not a corpus error.

## 4. Commentary

- The useful insight is the **decomposition**: *1 in/10 ft = acuity (5′) × 20/40 viewer (×2) × glance reserve (×3)*. Vendor content states the rule without the derivation, so it can't say when to break it. The decomposition can:
  - Parallel-mounted or off-axis sign: the reserve is already used up, so stay at 10 ft/in or go bigger.
  - Ideal contrast, wide bold sans, head-on view, parked viewer: 15–20 ft/in is defensible.
  - Moving traffic: size from `d = v × t_total` first, then divide by 30 ft/in, not by 10.
- **B9 application:** when a customer asks "how big do the letters need to be?", quote two numbers: *readable to* (≈30 ft/in) and *grabs attention to* (≈10 ft/in). Then say which one the job needs. Builder monument and drive-by signs should be sized from the speed × words formula, not from the 10 ft rule.
- One snag: some vendors publish "10 ft/in" as if it were the legibility *limit*. That oversizes letters by about 3× when the customer only needs the sign to be readable, so it's worth correcting in B9 copy.

## Sources (post-derivation)
- signs.com blog, letter height vs. viewing distance: https://www.signs.com/blog/?p=16381
- Signazon letter-height chart: https://signazon.com/help-center/sign-letter-height-visibility-chart.aspx
- FHWA CMS legibility research: https://www.fhwa.dot.gov/publications/research/safety/15027/004.cfm
- National Academies human-factors guidance: https://nap.nationalacademies.org/read/14396/chapter/38
- IJSW parallel-mount LI: https://journals.shareok.org/ijsw/article/download/48/51
- 2010 ADA Standards ch. 7 (703.5.5): https://www.access-board.gov/ada/chapter/ch07
