# How long a vacancy wipes out the gain from holding out for higher rent?

Date: 2026-12-25 | Category: **rediscovered** | Confidence: 0.7

## 1. First-principles answer (written before searching)

**Primitives.** A month of empty space cannot be stored or sold later. Its rent is gone. A higher rent is a small monthly gain that lasts only as long as the lease keeps it. So the question compares one lump lost now with a thin stream earned later.

**Symbols.** R = monthly rent on offer now. g = the rise you are holding out for, as a fraction. N = months over which the rise actually lasts. c = monthly costs the owner pays only while empty (taxes, insurance, utilities the tenant would have covered), as a fraction of R. m = extra months empty.

**Break-even.** Compare both choices over the same N months:

    take it now:  R * N
    hold out:     R(1+g) * (N - m) - c * R * m

Setting them equal:

    m* = N * g / (1 + g + c)

Rough version to do in your head: *break-even months are about the lease term times the percentage rise*, then shaded down for empty-space costs.

**Worked example (illustrative numbers).** Days of extra vacancy that erase the gain, no discounting:

| Lease term | Rise sought | Owner has no added costs (c = 0) | Net lease, c = 0.30 |
|---|---|---|---|
| 12 months | 5% | 17 days | 14 days |
| 12 months | 10% | 33 days | 26 days |
| 36 months | 5% | 52 days | 41 days |
| 60 months | 5% | 87 days | 68 days |
| 60 months | 10% | 166 days | 130 days |

On a one-year lease, a 5% rise is worth about two weeks. On a five-year lease it is worth about two to three months.

**Correction 1: time value.** The loss comes first and the gain trickles in. At 8% a year, the five-year, 5%, c = 0.30 case drops from 2.2 months to 1.8. For a one-year lease it hardly matters.

**Correction 2: what N really is.** N is not the printed lease term. It is how long the gap between the two choices survives.

- If the market is at the higher rent, the owner who signed low catches up at renewal, so N is about one term.
- If the owner got lucky above market, the gap also closes at renewal.
- If increases at renewal are capped or customary, the starting rent carries forward, so N is longer than the term.
- If a buyer or lender will value the building on the signed rent, the gap is priced as if permanent. At a 7% cap rate, a 5% rise in yearly rent is worth 0.05 * 12 / 0.07 = 8.6 months of rent. Break-even is then over 6 months, even with c = 0.30.

The last case predicts something odd but sensible: an owner near a sale or refinance would rather give free months than cut the stated rent. On a 60-month lease, 3 free months cost the same cash as a 5% cut, before discounting, but leave the stated rent whole. It works only if the buyer does not see through it.

**Correction 3: the higher rent is a chance, not a promise.** Break-even m* assumes the better tenant arrives. In truth the owner turns down a sure offer for a draw from future ones. Let k = the chance per month of an acceptable offer, and A = the lease term in months after discounting. Waiting one more month is right when

    R + c*R  <  k * (expected improvement over R, counting only better offers) * A

This gives a floor rent: take anything above it, refuse anything below. Three things follow.

1. **Months already lost do not count.** "We waited this long, so hold on" is a sunk-cost error. Only expected future offers matter.
2. **The floor drops when offers are rare.** With offers spread evenly from 90% to 110% of a typical rent, a five-year term, 8% and c = 0.30, the floor is about 100% of typical at one offer a month, 96% at one every two months, and 90% at one every four.
3. **The floor should fall if silence is news.** Few inquiries mean the asking rent is probably above market. Waiting is then evidence, not just cost.

**Weak points.** Tenant quality is left out: a weak tenant at a higher rent can default and start the vacancy again. So are commissions and build-out, which mostly cancel because both choices pay them. A long dark storefront may also put off later prospects.

## 2. Corpus answer

Evidence limit: every page fetch tried failed because the host is outside this session's allowed network. This section rests on search-result summaries. Nothing below was read in the original.

- **Trade rule of thumb.** Each two and a half weeks empty costs about 5% of a year's revenue. ([RISMedia, 2009](https://www.rismedia.com/2009/01/07/when-it-comes-to-rent-sometimes-less-is-more)) This is the 12-month row above: 17 days for 5%.
- **Worked payback.** A Hong Kong landlord's example takes 22 months for a rise of about 12.8% to repay the vacancy and moving costs. ([AsiaXPAT](https://hongkong.asiaxpat.com/news/hong-kong-property-finance/247708/economics-of-a-rent-review)) That is the same equation solved for N instead of m.
- **Free rent versus lower rent.** A higher face rent supports value at sale or refinance, while free rent is a one-time cost. ([Cove glossary](https://cove.is/glossary/concessions)) Residential sources add that renewals are based on the higher number.
- **Holding out as an option.** Moszkowski and Stackman explain New York storefronts empty for more than a year by the value of waiting: retail demand may rise, and a better-matched tenant may appear. Move-in costs, search friction and the cost of ending a lease add to that value. ([Harvard JCHS](https://www.jchs.harvard.edu/research-areas/working-papers/option-value-and-storefront-vacancy-new-york-city))
- **Floor rule.** The searches found reservation-price rules for home *sellers* ([JREFE, 2021](https://link.springer.com/article/10.1007/s11146-020-09778-1)), but no simple landlord version.

## 3. Delta: rediscovered

The break-even, the free-rent logic and the option framing are all known. The floor rent in Correction 3 is the standard job-search stopping rule applied to space.

The corpus exposed two gaps in section 1:

1. **Rising markets.** Section 1 held the spread of offers fixed. If rents are expected to climb, waiting is worth more than it says.
2. **Move-in costs do not simply cancel.** Section 1 said they mostly do. They are sunk once a tenant is in, so a tenant who may leave early makes signing riskier and waiting more valuable.

## 4. Commentary

- **Why owners get this wrong both ways.** The one-year rule (5% is about two weeks) is right for apartments and far too strict for a five-year commercial lease. The commercial habit of waiting is far too loose for a one-year lease. The deciding number is how long the rise lasts.
- **Practical rule.** Months of rise that will last, times the percentage rise, equals about the most extra vacancy you can afford. Take off roughly a quarter if the owner pays taxes and insurance while empty, and more on long leases for time value.
- **Before using the sale-value case,** check that the buyer or lender will really price on the stated rent and ignore the free months.
