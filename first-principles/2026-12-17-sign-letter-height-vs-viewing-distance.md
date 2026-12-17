# First-Principles Spike: Sign letter height vs viewing distance

**Date:** 2026-12-17
**Question:** How tall must a sign's letters be for a given viewing distance, and where does the rule of thumb come from? (Self-generated: backlog was missing. Signage-industry primitive that Brand 9 quotes daily.)
**Delta category:** rediscovered (with one blind spot the corpus filled)

---

## 1. First-principles answer (written before any search)

**Primitive 1: the eye resolves angles, not inches.** Normal (20/20) acuity resolves detail of about 1 arcminute. A Snellen letter is built on a 5×5 grid, so the whole letter subtends 5 arcmin at threshold. 1 arcmin = π/(180·60) ≈ 2.91×10⁻⁴ rad, so 5 arcmin ≈ 1.45×10⁻³ rad.

**Primitive 2: small-angle geometry.** Letter height h at distance D subtends h/D radians. Threshold height:

h = D × 1.45×10⁻³

At 100 ft (1,200 in): h ≈ 1.75 in. Inverted: **about 57 ft of distance per inch of letter height** is the absolute ceiling for a 20/20 viewer, perfect contrast, unlimited time, a plain font.

**Primitive 3: the real viewer is not the test-chart viewer.** Each real-world condition shrinks that ceiling by a multiplier:

- *Acuity of the population.* Signs must work for the bottom of the audience, not the median. Many US driver licence standards accept 20/40, which halves acuity: 57 → ~29 ft/in.
- *Threshold vs fluent reading.* Threshold means "50% chance of identifying a letter." Reading words at a glance needs maybe 1.5–2× threshold size. At 20/20 that takes 57 → ~30–40 ft/in; at 20/40 → ~15–20 ft/in.
- *Contrast and lighting.* Low-contrast colour pairs, glare, dusk and dirty faces all raise the size needed. Contrast is a multiplier, not an additive.
- *Font.* Thin strokes, scripts and condensed faces lose detail at the same angular size. Specify by stroke width and x-height, not cap height alone.

So the defensible band is roughly **30–40 ft/in for good conditions and a 20/20 reader, and ~15–20 ft/in for an older or less attentive audience.**

**Primitive 4: moving viewers need distance budgeted as time.** A driver at speed v must finish reading before the sign leaves the usable cone (or before they must act). Required legibility distance:

D_req = v × (t_orient + t_read + t_act)

with roughly 1 s to find the sign, ~0.3–0.5 s per word to read, and 2–4 s to act (brake, turn). At 45 mph (66 ft/s), a 6-word sign: 66 × (1 + 2.5 + 3) ≈ 430 ft. At 30 ft/in that needs ~14 in letters. At 15 ft/in it needs ~29 in. **Speed and word count matter more than any ratio.** Cutting words is cheaper than enlarging letters.

**Primitive 5: the ratio is a design tool, not a law.** The output should be: pick the audience (sets ft/in), pick the required distance (sets D from speed and word count), divide. The common sales rule of "1 inch per 10 feet" (10 ft/in) sits ~3× more conservative than the 20/20 fluent-reading band. My best explanation from first principles: it bakes in comfort, poor fonts and contrast, and sells bigger signs. I expect the engineering corpus to land near 30–40 ft/in.

**Prediction before searching:** highway standards ≈ 30–40 ft/in; vendor rule 10 ft/in; difference explained by safety factors.

---

## 2. Corpus answer (after search)

- **MUTCD (US highway):** the legibility index is **30 ft per inch** of letter height. FHWA research says drivers with ~20/20 vision fit **~40 ft/in**, and the 30 ft/in criterion is set conservatively for the wider driver population.
- **Signage-industry (USSC-style) method:** the legibility index (LI) is combined with viewer reaction time and speed to get required distance, then letter height. This is the same structure as Primitive 4.
- **Vendor rule of thumb:** "1 inch per 10 feet" for *best impact*, with legibility running further. Other sources quote 1 in per 40 ft. Wide variation.
- **The piece I missed:** the *Interdisciplinary Journal of Signage and Wayfinding* uses **LI 10 ft/in for signs mounted parallel to the road** and **30 ft/in for perpendicular signs**. A parallel (flat-to-building) sign is read off-axis. Its apparent width foreshortens and it leaves the reading cone early, so it needs about 3× the letter height for the same maximum distance.

Sources: [FHWA 15-027](https://www.fhwa.dot.gov/publications/research/safety/15027/004.cfm), [NCHRP via NAP](https://nap.nationalacademies.org/read/14396/chapter/38), [IJSW article](https://journals.shareok.org/ijsw/article/download/48/51), [Signs.com rule of thumb](https://www.signs.com/blog/?p=16381), [Signazon chart](https://signazon.com/help-center/sign-letter-height-visibility-chart.aspx)

---

## 3. Delta

**Category: rediscovered.**

- Acuity × a 20/40 or comfort factor gives ~29–40 ft/in. That matches MUTCD's 30 and FHWA's 40 for 20/20 almost exactly. The time-budget structure (speed × reaction and read time) is also the orthodox method.
- **Blind spot:** I explained the 10 ft/in rule as a safety and sales margin. The corpus has a better, *geometric* reason: mounting orientation. Off-axis viewing is a first-class primitive I left out. The foreshortening factor is about 1/cos θ for letter width, and the usable reading window is shorter. I should have derived it, because it falls out of the same small-angle geometry once the viewer is not straight in front of the sign.
- **Partial novel framing worth keeping:** "the 10 ft/in rule is ~3× conservative" is only true for perpendicular or face-on signs. For parallel wall signs it is about right. B9 quotes that quote one ratio for every mount type are wrong in one direction or the other.

## 4. Commentary / operational takeaway for Brand 9

Size letters with three inputs: audience acuity (LI 30 for general public, 40 only for a known young audience), required distance from speed × (1 s + 0.4 s/word + 3 s), and **mount orientation** (divide LI by ~3 for flat wall or parallel signs). Pushing word count down is usually the cheapest legibility upgrade.

Confidence: 0.7. The core numbers match two independent standards. The parallel/perpendicular factor comes from one source and needs a second.
