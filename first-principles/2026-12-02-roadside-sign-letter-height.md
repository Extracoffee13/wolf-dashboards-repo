# First-Principles Spike — 2026-12-02

## Question
How tall must the letters on a roadside sign be for a driver moving at speed to read it in time to act on it?

## First-principles answer (written before any retrieval)

**Primitive 1 — the eye resolves angles, not inches.** Normal (20/20) acuity resolves about 1 arcminute of detail. A letter is recognisable when its critical detail (roughly the stroke width) subtends ~1′, and a block letter is about 5 stroke widths tall, so a threshold letter subtends ~5′. Height at threshold: h = D·tan(5′) ≈ D × 0.00145, i.e. **1 inch of letter per ~57 ft** of distance.

**Primitive 2 — threshold is not design.** Threshold means 50% recognition by a perfect eye in ideal light. Design must cover: drivers at the legal minimum (~20/40 in many states, which halves the distance), lower contrast, night, glare, and a decorative or condensed font. Halving 57 for 20/40 gives ~29 ft/inch; any further losses push it to ~20–25. So a defensible design figure is **~25–30 ft of reading distance per inch of capital-letter height** for a clean sans-serif with good contrast, and much less for script or poor contrast.

**Primitive 3 — the driver needs time, not just distance.** Distance only matters as time at speed: D_required = v × t. The time budget has parts:
- detect the sign and move the eyes to it: ~1 s
- read the message: a glance takes about a quarter second per short word, but drivers split glances with the road, so budget ~0.5 s per word (or per unit of information)
- decide and maneuver (slow down, change lanes, turn): 3–6 s on an arterial road, more on a highway.

For a 6-word sign at 45 mph (66 ft/s): t ≈ 1 + 3 + 4 = 8 s, so D ≈ 530 ft, and h ≈ 530/30 ≈ **18 in**. At 30 mph with a 3-word message and a simple turn: t ≈ 1 + 1.5 + 3 = 5.5 s, so D ≈ 240 ft and h ≈ 8 in.

**Primitive 4 — geometry steals distance.** A sign set back from the road leaves the driver's comfortable reading cone (roughly ±10–15° off the line of travel) before the car reaches it. Reading must be done by that loss point, not at the sign. Loss point ≈ setback / tan(cone). For a 60 ft setback and a 10° cone, reading ends ~340 ft before the sign. The usable window is the stretch from where letters first resolve to where the sign leaves the cone. If that window is shorter than v × t, bigger letters help, and so does fewer words, but a perpendicular (double-faced) sign helps most.

**Synthesis.**
`letter height (in) = speed (ft/s) × time budget (s) / legibility index (ft per in)`, where the legibility index is ~30 for good conditions, and the time budget grows with the number of words and how hard the maneuver is. Then adjust upward for setback. The real lever is **message length**: each extra word adds ~0.5 s, which at 45 mph is ~33 ft of distance, or ~1.1 in of height on every letter. Cutting words is the cheapest way to make a sign bigger.

Implications for Brand 9: builder monument and frontage signs at 45 mph arterials with a community name plus 3–4 words of info need ~12–18 in caps; the common error is to pack in phone numbers and URLs that no driver can read at speed. Those belong on pedestrian-scale signs (A-frames, model-park signs) where speed is ~3 ft/s.

## Corpus answer
The industry standard is the **United States Sign Council (USSC)** legibility method, with the same structure:
`LH = (VRT × MPH × 1.47) / LI`, where VRT is viewer reaction time, 1.47 converts mph to ft/s, and LI is the legibility index (ft per inch of letter height). USSC research puts LI at about **30 for a well-designed sans-serif in upper/lower case with good contrast**, ranging from ~15 to 40+ by font, case, contrast and lighting. VRT is built from the number of words/symbols (roughly 4 s base plus ~1 s per 3 words in some versions, or a table of reaction times) and the maneuver needed (more time for multi-lane or high-speed roads). USSC also gives a lateral-offset / setback correction, since off-axis viewing shortens the usable distance. The MUTCD uses 30 ft/in for highway signs. A USSC worked example (Clarendon, black on white, LI 31) turns a 531 ft viewer reaction distance into a 17 in letter, almost exactly the derived 45 mph / 6-word case (530 ft, 18 in). The USSCF also notes that parallel (wall) signs are read in a fraction of a second, so perpendicular-sign heights may not be enough for them. The familiar trade rule of thumb is "1 inch of letter per 10 ft for best impact, maximum readable distance ~30–40 ft per inch."

## Delta category
**rediscovered.** The derivation landed on the same formula (speed × reaction time ÷ legibility index), the same LI (~30 ft/in), the same word-count-driven time budget, and the same setback correction.

## Commentary
- Getting LI ≈ 30 straight from acuity (57 ft/in at threshold, halved for 20/40 drivers) is a good check: the empirical USSC figure is about "half the threshold for a perfect eye." This means LI is not an arbitrary constant. It comes from human vision with a ~2× safety factor.
- The framing the corpus states less sharply: **every word costs ~1 inch of letter height at arterial speeds.** USSC has this inside VRT, but sales conversations rarely put it that way. That makes it a useful line for client copy reviews ("this phone number costs you 3 inches on every letter").
- The 1-in-per-10-ft rule of thumb is ~3× more conservative than USSC LI 30. It is a "comfortable impact" figure, not a legibility limit. That is not a corpus error, but quoting it as a readability limit would be one.

Sources: USSC Guideline Standards for On-Premise Signs 2018 (usscfoundation.org); Signs of the Times, "The USSC's Best Practices Standards"; FHWA/MUTCD legibility references.

Confidence: 0.8 (USSC reaction-time table values were not re-verified line by line).
