# First-Principles Spike: 2026-12-07

## Question
How tall must sign letters be for a given viewing distance (and viewer speed)? What is the right sizing primitive for Brand 9 signs (4x8 coroplast, builder A-frames, monument faces)?

*Source: the backlog file was missing, so this question was generated for its relevance to signage industry primitives.*

## First-principles answer (written before any search)

**Primitives.** A sign works only if a specific viewer, at a specific distance, moving at a specific speed, can resolve and read the copy inside the time they have. So letter height is a function of three things: (1) the eye's resolving power, (2) the reading time available, and (3) how many things on the face compete for that time.

**1. Resolution floor (static viewer, perfect conditions).** Normal 20/20 acuity resolves about 1 arcminute. A letter is legible when its stroke width is roughly that size, and a typical sans-serif stroke is about 1/5 of cap height (the Snellen construction: a 5x5 grid letter subtends 5 arcmin). So the minimum letter height is:

  h = d * tan(5') ≈ d * 0.00145

At d = 100 ft (1200 in), h ≈ 1.75 in. Inverted: **1 inch of letter is barely resolvable at about 57 ft.** That is a threshold, not a design target. At threshold, a person with 20/20 vision squints and gets maybe 50% of the letters right.

**2. Real-world derating.** Several things push the needed size well above the threshold:
- Population acuity: plenty of drivers are 20/40 (the license minimum in most states), which doubles the size. Older drivers lose contrast sensitivity too.
- Contrast and lighting: dusk, glare, weathered coroplast, low-contrast brand colors (gray on white, red on black) cost another 1.3–2x.
- Comfort versus threshold: reading words at a glance, as opposed to identifying letters one at a time, needs roughly 2–3x the threshold.
- Typeface: condensed, script, thin or all-caps decorative fonts lose another 1.2–1.5x.

Stack a 2x acuity factor with a ~1.5x comfort/contrast factor and the 57 ft-per-inch threshold collapses to about **15–25 ft per inch** for good fonts and good contrast. Under bad conditions it drops toward 10 ft per inch.

**3. Time budget (moving viewer).** This is where the real constraint lives for roadside and builder signage. A driver at speed v passes the sign; the copy is readable from distance D_max (set by letter height) down to D_min (where the angle off the line of sight gets too steep, roughly when the sign is 10–15° off axis, which depends on setback). The time available is:

  t = (D_max − D_min) / v

Reading takes time: about 0.5–1 s to detect and orient, then roughly 0.3–0.5 s per word for familiar words (≈ 2–3 words/s at a glance), plus a margin because the driver is also driving and will only give the sign intermittent glances (each glance ≤ ~2 s by safety norms).

Example: a 45 mph road (66 ft/s), a 6-word message plus a phone number counted as ~3 word-equivalents, so 9 units at 0.4 s ≈ 3.6 s, plus 1 s to orient ≈ 4.6 s. Distance traveled ≈ 300 ft. With the sign setback 30 ft and the off-axis cutoff at ~12°, D_min ≈ 30/tan(12°) ≈ 140 ft. So D_max ≈ 440 ft. At 20 ft/inch, that needs **~22 in letters**. That is far bigger than most people would guess, and it is why a 4x8 at 45 mph cannot carry more than a few words.

**Key structural insight:** letter height scales linearly with **speed × word count**, not just distance. Doubling the message length doubles the needed letter height, which (for a fixed panel width) halves the number of characters that fit per line. So this is a quadratic squeeze. Message length is the dominant variable a sign buyer actually controls, and it is the one they usually ignore.

**4. Hierarchy.** Not every element must be read at D_max. The primary hook (community name, "NEW HOMES", "FOR SALE") must hit at D_max. Secondary info (price, phone) only has to be read once the viewer has decided to care, often at a closer distance or on a later pass. So a sign has a ladder: the primary at the full time-budget size, the secondary at ~50–60%, and the tertiary (URL, legal) at whatever's left, and that tertiary copy is accepted as unreadable from a moving car.

**5. Spacing and the panel.** Legibility also needs the letters surrounded by space. Copy that fills more than ~40–60% of the face makes the whole thing slower to parse. So the panel area needed ≈ (letter height² × character count × ~0.6 aspect) / fill fraction. For a fixed panel, there's a hard ceiling on characters at a given letter height.

**First-principles rule for B9:**
1. Static or pedestrian sign: ~1 in per 15–25 ft of intended read distance (and never use the 57 ft threshold).
2. Moving viewer: size from the *time* budget: D_max = D_min + v × (1 s + 0.4 s × words), then h = D_max / 20 ft-per-inch.
3. Cap words on the face: the primary message gets ≤ ~5–7 words for 35–45 mph roads.
4. Derate further for low contrast, script fonts, or older audiences (builders selling to 55+ communities: add 25–50%).

## Corpus answer (searched after the derivation)
- **Sign-industry shorthand (Signazon, signs.com):** 1 in of letter height per **10 ft** gives "best impact", and a separate "max readable" distance runs about 30+ ft/in (for example, 3 in is best at 30 ft and readable to 100 ft).
- **MUTCD / FHWA (highway):** legibility index **30 ft/in** for static signs, which implies 20/40 acuity. FHWA cites ~**40 ft/in** for 20/20 drivers. Research ranges run 24–34 ft/in. All-caps copy needs ~15% more height than mixed case. Gains taper off above ~8 in letters.
- **USSC on-premise guideline (2018):** letter height = Viewer Reaction Distance ÷ Legibility Index (LI from a table by font, color and illumination, for example Clarendon black ≈ 31). VRD = speed (mph × 1.47 ft/s) × reaction time. Reading time ≈ **0.1 s per letter (~0.5 s per 5-letter word)**. Copy area is then sized with negative space around it.
- **UK guide:** ~25 mm per 10 m (≈ 1 in per 33 ft) for comfortable reading.

## Delta: **rediscovered**
The derivation independently rebuilt the USSC structure: an acuity-based legibility index, then a time budget (speed × reading time per word), then hierarchy and negative space. My reading-rate estimate (0.4 s/word ≈ 0.08 s/letter) sits next to USSC's 0.1 s/letter. My "derated for 20/40 acuity" step lands on the same logic MUTCD uses for its 30 ft/in.

**Where the derivation was off:**
- **Too conservative in the derating.** I chose 15–25 ft/in, but the standards use 30 ft/in at 20/40 with good fonts and contrast. I stacked a "comfort" factor on top of the acuity factor, and the field data shows that factor is mostly already inside the acuity derating. The empirical 20/20 index (~40 ft/in) is also below my Snellen threshold (57 ft/in), so the threshold-to-real gap is ~1.4x, not the ~2–3x I assumed.
- **Missed** the diminishing returns above ~8 in letters, and the specific +15% penalty for all caps.

**What the derivation added that the commercial corpus lacks** (partially novel framing): the **speed × word-count → letter height → characters-per-line quadratic squeeze**. USSC has the pieces, but the retail sign shops' 1-in-per-10-ft rule ignores speed and message length entirely. For B9 builder signs on 45 mph frontage, that rule gives an answer that is off by 2x or more in either direction, depending on word count.

## Commentary / B9 rule
- Size letters with the USSC method: h(in) = VRD(ft) ÷ LI, with LI ≈ 30 for good sans serif and high contrast, and ≈ 20–25 for script, low contrast or older audiences.
- VRD = mph × 1.47 × (1 s + 0.1 s × letters in the primary message) + off-axis D_min.
- Treat 1 in/10 ft as the "impact" size for pedestrians, never as a legibility limit.
- Lever to sell: **cutting words beats buying a bigger panel.** Every word removed from a 45 mph sign saves ~30–40 ft of required read distance (~1–1.5 in of letter height).

Sources: [USSC Guideline Standards 2018](https://usscfoundation.org/wp-content/uploads/2018/03/USSC-Guideline-Standards-for-On-Premise-Signs-2018.pdf), [Signs of the Times: USSC best practices](https://signsofthetimes.com/the-usscs-best-practices-standards/), [FHWA 15-027](https://www.fhwa.dot.gov/publications/research/safety/15027/004.cfm), [Signazon chart](https://signazon.com/help-center/sign-letter-height-visibility-chart.aspx), [NAP Human Factors Guidelines](https://nap.nationalacademies.org/read/14396/chapter/38)
