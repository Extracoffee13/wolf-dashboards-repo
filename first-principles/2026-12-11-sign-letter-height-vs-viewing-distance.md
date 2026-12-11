# First-Principles Spike — 2026-12-11

## Question
How tall must the letters on a sign be for it to be read at a given distance? Where does the "1 inch per N feet" rule come from, and what should N be?

(Backlog was missing; question generated from the signage-industry primitives list. It's a number Brand 9 quotes on almost every job.)

## First-principles answer (derived before any lookup)

**Primitive 1: what the eye resolves.** Standard 20/20 acuity means resolving detail of about 1 arcminute. Snellen optotypes are built on that: a letter is 5 detail-units tall, so a capital letter that a 20/20 eye can *just* identify subtends about 5 arcminutes.

5 arcmin = 5/60 degree = 0.001454 rad.

**Primitive 2: geometry.** A letter of height h at distance d subtends about h/d radians. Setting h/d = 0.001454 gives d/h ≈ 688. With h = 1 inch, d ≈ 688 in ≈ **57 ft per inch** of cap height. That is the *threshold* distance for a perfect eye, perfect contrast, a stationary reader, and a Snellen-shaped letter.

**Primitive 3: the reader is not a perfect eye.** The legal minimum for a driver's license in most US states is 20/40. Halving acuity doubles the needed angle, so the threshold becomes about **29 ft per inch**. Designing for the weakest licensed driver, not the median one, gives roughly 30 ft/in.

**Primitive 4: real letters aren't Snellen letters.** Sign fonts have narrower stroke widths in some faces, tighter spacing (crowding hurts recognition), mixed case (x-height about 0.7 of cap height), and finite contrast (weathered vinyl, glare, night). Each costs some legibility. So the real-world index for 20/20 eyes should come in well under 57, perhaps 40 to 45. For 20/40 eyes it should be well under 29, perhaps 20 to 25 when conditions are poor.

**Primitive 5: threshold isn't reading.** "Just identifiable" means a reader staring at the sign can get the letters right. A passer-by glances for under a second, often in motion. To read at a glance rather than decipher, you want a margin over threshold. A 2–3x margin is common in any perception task. Divide 30 by 3 and you get **about 10 ft per inch** as a "reads effortlessly / has impact" target.

**Primitive 6: distance isn't a given; it's derived from time.** The customer doesn't really care about distance. They care that a driver *finishes reading before passing the sign or the turn*. So:

required distance = speed × (reading time + decision/maneuver time) + lateral-offset loss

Reading time is about 0.5 s base + about 0.3 s per word (typical glance-reading rates). At 45 mph (66 ft/s), a 4-word sign with a 2.5 s turn decision needs about 66 × (1.7 + 2.5) ≈ 280 ft. 280 / 30 ≈ **9.3 in letters**. At 25 mph it needs about 155 ft, so about 5 in. The letter height follows from speed and word count, not from a distance someone picks.

**Primitive 7: angle.** A sign viewed at an angle θ off its face shows a horizontally compressed letter (width × cos θ). Signs mounted flat on a building facade (parallel to the road) are read at steep angles until the reader is nearly past them, so they need much larger letters for the same useful reading window. They need maybe 2–3x the letter height of a perpendicular (blade/monument) sign.

**Derived rule:**
- Letter height (in) = required distance (ft) / LI
- LI ≈ 30 for the general public (20/40 floor), up to 40 for good conditions and high contrast
- LI ≈ 10 when you want impact at a glance, or for parallel-mounted signs
- Required distance comes from speed × word count, not from a guess.

## Corpus answer (retrieved after the derivation)

- **MUTCD:** legibility index **30 ft per inch** of letter height for static signs, assuming **20/40** visual acuity. Letter height = required legibility distance / 30. ([FHWA](https://www.fhwa.dot.gov/publications/research/safety/15027/004.cfm), [NAP](https://www.nap.edu/read/14396/chapter/16))
- **FHWA:** an older rule of thumb of **40 ft/in** for non-Interstate signs. 40 ft/in is also a conservative figure for about 20/20 viewers; one CMS study suggests **20 ft/in** for 20/40 on changeable message signs. ([FHWA design guidance](https://mutcd-dr.fhwa.dot.gov/SHSe/Design.pdf), [FHWA 03082](https://www.fhwa.dot.gov/publications/research/safety/03082/03.cfm))
- **Wayfinding research:** perpendicular signs use about 30 ft/in; **parallel-mounted signs use about 10 ft/in**, three times smaller. ([IJSW](https://journals.shareok.org/ijsw/article/download/48/51))
- **ANSI Z535:** about **25 ft/in** under favorable conditions. ([safetysign.com](https://www.safetysign.com/determine-correct-viewing-distances))
- **Sign-industry charts:** "1 inch per 10 ft for maximum impact," and around 30–40 ft/in as the outer readable limit. ([signs.com](https://www.signs.com/blog/?p=16381), [Signazon](https://signazon.com/help-center/sign-letter-height-visibility-chart.aspx))
- **USSC / traffic engineering:** derive the reading distance from speed × reaction time. This is the "viewer reaction distance" method.

## Delta category: **rediscovered**

All the key numbers came out the same as the corpus:
| Quantity | Derived | Corpus |
|---|---|---|
| 20/40 index | ~29 ft/in | 30 ft/in (MUTCD) |
| 20/20 real-world | 40–45 ft/in | 40 ft/in (FHWA) |
| Poor conditions / CMS, 20/40 | 20–25 ft/in | 20 ft/in (CMS), 25 (ANSI) |
| Impact / glance | ~10 ft/in | 10 ft/in (industry) |
| Parallel-mounted | 2–3x larger | 3x (10 vs 30, IJSW) |
| Distance from speed × time | yes | yes (USSC reaction distance) |

## Commentary

- One small reframe the corpus usually doesn't state outright: the **10 ft/in** and **30 ft/in** rules are not competing standards. They are the **same acuity limit with and without a ~3x glance margin**. Sign-shop charts present them side by side as "best" vs "max" without saying why. Read that way, the 10:1 rule is threshold/3, which is easier to defend to a customer.
- **Practical use for Brand 9:** quoting letter height from a distance chart alone skips the speed term. For road-facing jobs (monuments, community entries, builder A-frames on arterials), ask for the **posted speed and the word count** first. Then height = speed(ft/s) × (0.5 + 0.3·words + decision time) / 30. Use LI = 10 when the sign is mounted parallel to the road.
- **Why the derivation worked:** each step reduced to a physical constant (1 arcmin acuity), a legal constant (20/40 license floor), or plain geometry. Retrieval added the exact figure and its citations; it didn't change the structure of the answer.
