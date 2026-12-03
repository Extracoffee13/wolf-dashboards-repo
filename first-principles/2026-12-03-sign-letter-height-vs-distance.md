# First-Principles Spike — 2026-12-03

## Question
What letter height does a sign need so it can be read at a given distance, and by a viewer moving past at a given speed?

(Picked from a fresh backlog; the file did not exist, so this run created it. The question is a core signage primitive behind every Brand 9 size quote.)

## First-principles answer (no retrieval)

**1. What does an eye resolve?** Normal (20/20) vision resolves detail of about 1 arcminute. The standard eye chart is built on that: a letter is 5 detail units tall, so a just-readable letter fills 5 arcminutes.

**2. Turn the angle into a size.** 5 arcmin = 5/60 degree = 0.001454 rad. For small angles, height = distance × angle. So a just-readable letter is 0.001454 × distance. At 100 ft that is 0.145 ft = 1.75 in. Turned around: a 20/20 eye can just read about **57 ft per inch** of letter height (1 / 0.001454 = 688 ft per ft ÷ 12).

**3. "Just readable" is not "readable".** That 57 ft/in is a threshold: a lab chart, perfect contrast, a viewer who is looking straight at it and can take as long as needed. Real conditions cut it down:
- *Viewer acuity.* The group a sign has to serve includes older drivers and people with uncorrected eyes. If the design viewer is 20/40, the readable distance halves: about 29 ft/in.
- *Contrast and light.* Low contrast, glare, night and weathered faces all make the letter look smaller than it is.
- *Font.* Stroke width, letter spacing and the x-height of lowercase letters change what is resolved. Thin scripts and condensed fonts read worse than plain sans or slab fonts.
- *Glance vs study.* A driver reads in glances and cannot squint for long.

Putting a factor of about 2 on the threshold for real-world viewers and design margin gives **roughly 25–35 ft of reading distance per inch of capital letter height**, with ~30 ft/in as a sensible middle. A comfortable "easy" read (read without effort, not just made out) needs more margin still, which is why sign makers talk about 1 inch per 10 ft for "best impact."

**4. Moving viewers: distance comes from time, not geometry.** A driver doesn't need to read the sign at the moment of passing (the sign is off to the side and leaving the view). They need to finish reading, and decide, before they reach the last point where they can still act (slow down, signal, turn in). So:

  required distance = speed × (time to notice + time to read + time to decide and act)

- Reading time grows with the number of words: about a quarter to a third of a second per word for a glance, plus a fixed notice time of about a second.
- Acting time is the hard part. Turning into a lot needs a lane change and braking; that is several seconds at road speed.

Rough example: 45 mph = 66 ft/s. Notice 1 s + read 6 words at 0.33 s = 2 s + decide/act 4 s ≈ 7 s. Distance ≈ 460 ft. At 30 ft/in that is ~15 in capital letters.

**5. Consequences that fall out of the math.**
- Letter height scales with speed × message length. Halving the words cuts the needed letter size a lot; this is the cheapest lever.
- Bigger panel area should go into fewer, bigger words, not more lines.
- Contrast and font are multipliers on the same index, so a poor font at 20 in can read worse than a good font at 15 in.
- For pedestrians (3–4 ft/s) the time term vanishes and the static index rules: a 1 in letter for every 10–30 ft.

**Answer:** letter height (in) ≈ viewing distance (ft) / L, with L ≈ 30 ft/in for good contrast and a plain font (lower for poor conditions), and for moving traffic the viewing distance = speed × (notice + reading + action time).

## Corpus answer (after search)

The orthodox method matches step for step:
- **Formula:** letter height = legibility distance ÷ legibility index (LI, ft per inch). MUTCD's long-used default is **30 ft per inch** of letter height.
- **USSC (United States Sign Council) Best Practices:** compute Viewer Reaction Time (VRT) → Viewer Reaction Distance = VRT × speed → divide by LI from a table of fonts, colors and lighting. Worked example: 9 s at 59 ft/s ≈ 531 ft; black Clarendon on white LI 31 → ~17 in letters. USSC also reduces LI for visually complex surroundings.
- **Other values:** one study recommends 35 ft/in; FHWA work on changeable message signs uses 40 ft/in for ~20/20 drivers.
- The height applies to the capital (all caps: every letter; mixed case: the initial capital).

Sources: [Signs of the Times — USSC best practices](https://signsofthetimes.com/the-usscs-best-practices-standards/), [FHWA research 15-027](https://www.fhwa.dot.gov/publications/research/safety/15027/004.cfm), [US Access Board — VMS legibility](https://www.access-board.gov/research/communication/variable-message-signing/vms-legibility/), [National Academies — human factors guidance](https://www.nationalacademies.org/read/29158/chapter/27).

## Delta category: **rediscovered**

Starting only from 1-arcminute acuity, the reasoning reached the same structure (distance ÷ index), the same middle value (~30 ft/in), and the same time-based method for moving traffic (the USSC VRT model). The derivation also shows *why* the number is 30: it is roughly the 20/20 threshold (57 ft/in) with a factor of 2 for real viewers. The corpus gives that number as an empirical table value, with no reason attached.

## Commentary
- **What the reasoning added:** the ~2× margin from 57 → 30 ft/in explains why FHWA's 40 ft/in for 20/20 drivers is "less conservative" and why USSC lowers LI for clutter. It also shows message length as a lever on the same footing as letter size, which a lookup table hides.
- **What the corpus added:** calibrated LI values per font, color and lighting, and the specific VRT tables. Reasoning can't produce those; they have to be measured.
- **Use for Brand 9:** when a customer asks "how big should the letters be," quote from speed × reading time ÷ 30, and push fewer words before bigger panels.
