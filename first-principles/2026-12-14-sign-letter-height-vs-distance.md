# First-Principles Spike — 2026-12-14

## Question
How tall must sign letters be to be read at distance D? What is the right "feet of distance per inch of letter height" rule, derived from optics and reading time rather than lookup?

(Backlog was missing, so the question was generated from the signage-primitives domain and the backlog was seeded.)

## First-principles answer (written before any retrieval)

**Primitives:** (1) the eye resolves detail by angle, not size; (2) a letter is recognised when its strokes/gaps are resolvable; (3) a moving viewer has finite time inside the readable window; (4) real conditions are worse than an eye chart.

**Step 1 — Angular threshold.** A 20/20 eye resolves ~1 arcminute. A letter has ~5 "elements" top to bottom (stroke, gap, stroke, gap, stroke — e.g. "E"), so the threshold letter subtends ~5 arcmin. 5 arcmin = 5/60 × π/180 ≈ 0.00145 rad. Small-angle: h/d = 0.00145 → d/h ≈ 690. For h = 1 inch, d ≈ 690 in ≈ **57 ft per inch** — the absolute ceiling for a high-contrast, known-character, static, perfect-eye case.

**Step 2 — Derate for reality.** Each factor multiplies, not adds:
- Driving population is not 20/20; licence standard is ~20/40 → ×0.5.
- Words, not single letters, in unfamiliar fonts/spacing, often mixed case → crowding costs maybe ×0.7–0.8.
- Contrast below black-on-white, glare, night, weather → ×0.7–0.9.
- Recognition at a glance (not a squint) is the commercial target, not threshold → another ×0.6–0.8.
Product with the eye derate: ~57 × 0.5 × 0.75 × 0.8 ≈ 17 ft/inch; without the "older-eye" haircut ≈ 30–35 ft/inch. So the defensible band is **~20–35 ft of distance per inch of letter height for "readable"**, and closer to **~10 ft/inch for "impact"/instant recognition** (another ×0.3–0.5 for a glance with competing visual noise).

**Step 3 — Distance is not given; time is.** For a moving viewer, the required readable distance is not the setback — it's d_req = v × (t_react + t_read + t_maneuver) + lateral offset correction. At 45 mph (66 ft/s), with ~1 s to notice, ~0.4 s per word for a 4-word message (~1.6 s), and ~2 s to decide/act, d_req ≈ 66 × 4.6 ≈ 300 ft. At 25 ft/in → **~12 in letters**. Also the sign leaves the readable cone when the off-axis angle grows (~>10–15° from line of travel for a side sign), so the usable window ends *before* you pass it; the read must finish in the window [d_max, d_cone].

**Step 4 — Consequences.**
- Height scales linearly with speed and with word count → copy length is the cheapest lever (cut 8 words to 4 ≈ halve letter height or double readable speed).
- Letter height is an x-height/cap-height question; "1 inch" means cap height of a medium-weight, well-spaced sans. Condensed, script, thin or all-caps-dense type cuts the index.
- Contrast and lighting multiply the index; they are not decoration.

**Rule I'd give a customer:** "~1 inch of letter for every 25–30 ft you need it read; 1 inch per 10 ft if you want it to *grab* people. Then compute the distance from speed × reading time, not from the setback."

## Corpus answer (retrieved after the derivation)
- **Legibility index (LI):** USSC ("Sign Legibility: Rules of Thumb", Bertucci 2006) and MUTCD use **~30 ft per inch** of cap height. Research cited by U. Kentucky gives a max of **40 ft/in** for ~20/20 drivers and **33 ft/in** for older drivers. USSC tables vary LI by font/colour/lighting (e.g. 31 for black Clarendon on white), with multipliers **×0.83** for moderate visual complexity and **×0.67** for high complexity.
- **Required distance:** USSC computes **Viewer Reaction Distance = speed × Viewer Reaction Time**, where VRT = detection + message scan + re-orientation scan + maneuver. Worked example: 40 mph ≈ 59 ft/s × 9 s ≈ 531 ft ÷ LI 31 ≈ **17 in letters**.
- **Popular vendor rule:** "1 inch per 10 ft of viewing distance" (also cited for parallel-mounted on-premise signs).

Sources: [USSC Guideline Standards for On-Premise Signs 2018](https://usscfoundation.org/wp-content/uploads/2018/03/USSC-Guideline-Standards-for-On-Premise-Signs-2018.pdf), [UKY Safe Design — sign legibility](https://safedesign.uky.edu/13-10-sign-legibility), [FHWA 15-027](https://www.fhwa.dot.gov/publications/research/safety/15027/004.cfm), [Signs of the Times — USSC best practices](https://signsofthetimes.com/the-usscs-best-practices-standards/).

## Delta: **rediscovered**
The derivation landed on the same structure and the same numbers: an optics ceiling of ~57 ft/in derated into a 20–35 ft/in working band (corpus: 30, range 30–40), and distance computed as speed × reaction time rather than setback (USSC VRT/VRD method, almost word for word).

## Commentary
- **Where reasoning matched:** the multiplicative derating, the 20/40 driver haircut (corpus: 33 vs 40), and the complexity penalty (corpus ×0.67–0.83, mine ×0.6–0.8) all match.
- **Where reasoning was weaker:** I budgeted ~4.6 s of reaction time; USSC uses ~8–11 s because it adds a **re-orientation scan** (eyes back to the road between glances). Underestimating time is the bigger error: it gave a ~12 in letter at 45 mph where USSC would give ~17–20 in. Time drives the answer more than the legibility index does.
- **Corpus wrinkle (minor, not a corpus-error):** some summaries call "1 in per 10 ft" "roughly the 30 ft/in figure". It isn't; it's 10 ft/in, about 3× more conservative. It works as an "impact / instant read" rule (as derived above), not as the legibility rule. Brand 9 quotes should state which one they mean.
- **Brand 9 use:** quote height = speed (ft/s) × ~9 s ÷ 30, then multiply by 1/0.83 or 1/0.67 for busy roadsides. Shortening the copy is the cheapest lever.
