# First-Principles Spike — 2026-12-01

**Question:** How tall must sign letters be to be read at a given distance, by a moving viewer?

Self-generated (backlog was missing). Chosen because it is a core signage-industry primitive behind every B9 quote: letter height drives sign area, and sign area drives price.

---

## 1. First-principles answer (written before any search)

### Primitive 1 — what the eye can resolve
- 20/20 acuity means resolving detail of **1 arcminute** (2.909 × 10⁻⁴ rad).
- A Snellen-style letter is 5 stroke-widths tall, so a letter you can *barely* identify subtends **5 arcminutes** = 1.454 × 10⁻³ rad.
- Small-angle: `h = D × 0.001454`. With D in feet and h in inches: `h(in) = D(ft) × 12 × 0.001454 = D / 57.3`.
- **Threshold: 1 inch of letter height per ~57 ft**, for a perfect eye, perfect contrast, static viewer, 50% recognition. This is a physical ceiling, not a design target.

### Primitive 2 — real eyes, real conditions
- Design for the worst eye you must serve. US driver licensing tolerates about 20/40, which halves the distance: **~1 in per 29 ft** at threshold.
- Threshold means 50% recognition. Reliable reading at a glance needs roughly 1.5–2× the threshold size. Fonts, contrast, glare and night lighting add more.
- So a realistic **design ratio ("legibility index") is about 25–35 ft per inch** for a good sign font with high contrast. It is worse for condensed, script or low-contrast type.

### Primitive 3 — the viewer is moving
A driver cannot use the full legible distance. They need time to:
1. notice the sign and aim their eyes (~1–2.5 s),
2. read it (glance reading runs about 3 words/s; every fixation costs ~0.3 s),
3. act on it, if action is needed (slow down, change lanes: ~3–5 s).

The required distance is `v × t`. At 45 mph (66 ft/s), with a 6-word message, 1.5 s to notice and 2 s to read: 3.5 s × 66 = **~231 ft**.

### Primitive 4 — the sign leaves your view before you reach it
A sign set back from the road drops out of a comfortable reading angle before the car passes it. With lateral offset `L` and a maximum comfortable off-axis angle `θ`, reading has to end at a distance of `L / tan θ`. With a 50 ft setback and θ ≈ 20°, that is ~137 ft. Reading has to finish **before** that point, so this distance **adds** to the requirement.

### Result
```
LH (in) = [ v·t_read  +  L / tan θ ] / LI        LI ≈ 25–35 ft/in
```
Worked example (45 mph, 6 words, 50 ft setback): (231 + 137) / 30 ≈ **12 in letters**.

### Corollaries (business primitives)
- Sign area grows with LH², and LH grows with v × word count. **Cost therefore grows with the square of (speed × words).** Cutting words is the cheapest legibility upgrade: 6 words → 3 words saves ~1 s of reading time, ~66 ft of required distance and ~2 in of letter height at 45 mph.
- Setback is a hidden cost driver. Moving a sign closer to the road shrinks the `L/tan θ` term.
- Any rule tighter than ~1 in per 25 ft is buying margin (impact, older eyes), not basic legibility.

**Pre-search confidence:** high on the physics; medium on the specific timing and angle constants.

---

## 2. Corpus answer (after search)

- **USSC (United States Sign Council):** `Letter height = Viewer Reaction Distance / Legibility Index`. VRD = speed (ft/s) × viewer reaction time (s). The LI comes from a table that depends on font, colors and lighting; for example, black Clarendon on white has LI ≈ 31. The cited worked example: 59 ft/s × 9 s = 531 ft → ~17 in letters.
- **MUTCD / FHWA highway practice:** LI = **30 ft/in** for static signs, with a maximum of 40 ft/in in some guidance.
- **Sign-industry rule of thumb (Signs.com, Signazon):** "1 inch per 10 ft for best impact", with a separate and much longer "maximum readable" distance (for example, 3 in letters are best within 30 ft but readable at up to 100 ft, which is ≈33 ft/in).
- **Metric wayfinding variant:** 25 mm per 10 m (≈1 in per 33 ft).
- Caveat in the corpus: legibility (making out letters) is different from readability (taking in a message). The USSC LI tables are empirical.

Sources: [Signs of the Times — USSC Best Practices](https://signsofthetimes.com/the-usscs-best-practices-standards/), [FHWA 15-027](https://www.fhwa.dot.gov/publications/research/safety/15027/004.cfm), [NAP Human Factors Guidelines](https://www.nationalacademies.org/read/29158/chapter/27), [Signazon chart](https://signazon.com/help-center/sign-letter-height-visibility-chart.aspx), [Signs.com](https://www.signs.com/blog/?p=16381), [TRID — letter size vs acuity](https://trid.trb.org/View/213138).

---

## 3. Delta

**Category: rediscovered**

| Element | First principles | Corpus | Match |
|---|---|---|---|
| Design ratio | 25–35 ft/in | MUTCD 30, USSC ~31, max 40 | ✅ |
| Physical ceiling | ~57 ft/in (20/20, threshold) | not stated as a ceiling; the "max readable" figures stay under it | ✅ consistent |
| Moving-viewer form | `v × t / LI` | USSC `VRD / LI`, VRD = v × t | ✅ same structure |
| Setback / off-axis term | additive `L/tan θ` | not in the secondary sources found; the USSC full standard may cover it (not verified) | ⚠ possibly novel, unconfirmed |
| "1 in per 10 ft" rule | ~3× more conservative than the physiology needs | labeled "best impact", not legibility | ✅ not an error, just a different target |

## 4. Commentary

- From four primitives (acuity, letter geometry, the population's eyes, and viewer motion), the reasoning landed on the USSC/MUTCD answer within its own range. **The physics carries the answer. The standard mostly supplies calibrated constants** (LI per font and color, reaction times).
- The "1 inch per 10 ft" shop rule is not wrong, but a shop that quotes from it without saying so is selling ~3× the letter height legibility requires. That is fine as an upsell ("best impact"); it is wrong as a stated minimum.
- Usable B9 rules: (1) Quote from `LH = (v·t + setback/tanθ) / 30`. (2) Treat word count as the main cost lever and tell the customer that fewer words means smaller, cheaper signs that read better. (3) Open follow-up: check whether the USSC full standard includes an off-axis/setback correction. If it doesn't, the setback term is a genuine gap.
