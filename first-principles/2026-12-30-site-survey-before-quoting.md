# When is a site survey worth its cost before quoting?

Date: 2026-12-30
Delta category: rediscovered
Confidence: 0.6

## Question

A customer asks a sign shop for a price. Someone could visit the site first to measure and look at the wall, power and access. When does that visit pay for itself before the quote, rather than after the order, or not at all?

## First-principles answer

Written before any search. All figures are made-up illustrations, not Brand 9 data.

**A survey buys information, and information is worth paying for only if it could change what you do.** Two decisions can change: what price to offer, and what to build. They happen at different times, so "survey or not" is really three options:

1. Never survey.
2. Survey after the order, before fabrication.
3. Survey before the quote.

**Terms**

- S: full cost of the visit, including travel and lost shop time
- w: chance of winning the job
- G: contribution from a won job, before survey cost
- q: chance that building from unverified information goes wrong
- L: cost when it does (remake, second trip, delay)

**Step 1: should anyone survey at all?** Building the wrong thing costs q×L on average. A survey any time before fabrication prevents it. So a survey is worth it when:

    q × L > S

With S = $150 and L = $1,200, the break-even is q = 12.5%. The right q is the risk left over after free checks. If customer photos with a tape measure in frame cut q from 15% to 5%, the visit now saves only $60 and stops being worth $150. Cheap checks compete with the survey.

**Step 2: before the quote or after the order?** A survey after the order is paid for only on jobs that are won, so it costs w×S per quote. One before the quote costs S every time. The premium for going early is:

    S × (1 − w)

At w = 35% that is $97.50 per quote. Put another way, each won job carries $429 of survey cost instead of $150. Preventing fabrication errors cannot justify that premium, because the later survey prevents them just as well. Only two things can:

- **V:** the value of setting a better price, or of declining a bad job.
- **Δw × G:** extra wins because someone showed up.

So survey before quoting when:

    V + Δw × G > S × (1 − w)

With G = $1,000 and V = 0, the visit must raise the win rate by about 10 points. The premium shrinks as w rises, so a likely customer deserves an early visit and a price shopper does not.

**Step 3: V depends on whether the price can move.** If the quote says "subject to survey" and the customer accepts that, a later survey can still correct the price and V is close to zero. If the price is firm, V can be large.

**Step 4: a firm blind price attracts the bad sites.** Suppose 20% of sites hide $1,500 of extra cost. Adding the average, $300, to every quote looks fair. But rivals who did survey will undercut that price on easy sites and exceed it on hard ones. If the shop wins 30% of easy sites and 60% of hard ones, then a third of its won jobs are hard, and the hidden cost averages $500 per win. The padding is $200 short on every job. A bigger pad drives off more easy sites and worsens the mix. Averages over all sites are the wrong average; what counts is the average over the jobs won.

**Step 5: a paid survey changes the sums.** If the customer pays, S falls to about zero for the shop. The fee also filters out people who were never going to buy, which raises w. Crediting it back on orders keeps the filter, but returns the shop to paying for surveys on won jobs.

**Answer.** The default is to quote conditionally from photos and drawings, then survey after the order and before cutting anything, if q×L still exceeds S. Survey before the quote when the price must be firm and the site could hide a large cost, or when the visit itself will win the work. Otherwise charge for it.

**Weakest assumptions.** The survey is treated as perfect and lasting. On new construction the wall may not exist at quote time, and an early visit may need repeating. It also assumes customers tolerate a price that moves. If a revised price makes them walk away or feel tricked, V is larger than Step 3 says.

## Corpus answer

Searched after the section above was written. The cloud session's network settings blocked opening the pages, so this rests on search summaries, not full texts.

- **Sign shops have no single rule.** In Signs101 threads ([quoting procedure](https://signs101.com/threads/what-is-your-quoting-procedure.168128), [charging for site visits](https://www.signs101.com/threads/does-anyone-charge-for-site-visits.133202), [free estimates](https://www.signs101.com/threads/free-estimates.12904/)), a common pattern is to quote free from photos or specs and charge when a trip is needed. One member gives a rough price from photos or Google Earth, warns that it may change after a survey, and credits the survey fee to the job. Several use a fee to filter out price shoppers. Others survey for free. These are individual owners' accounts.
- **Construction contracting has the same trade-off.** A [National Academies report](https://nap.nationalacademies.org/read/919/chapter/4) says that without reliable ground information, bidders either make their own borings or, more likely, add a contingency, and both raise the owner's cost. A differing site conditions clause lets the price adjust instead.
- **The winner's curse is well documented in construction.** The winner tends to be the bidder who [underestimated cost the most](https://scholarsmine.mst.edu/civarc_enveng_facwork/825). A [Management Science study](https://pubsonline.informs.org/doi/10.1287/mnsc.42.10.1463) found that experienced contractors avoid it through industry-specific practices.
- **Decision theory has the general rule.** [Value of information](https://en.wikipedia.org/wiki/Expected_value_of_perfect_information), from Howard (1966), caps what information is worth paying for by how much it improves the decision.

No source turned up that works out survey timing by win rate for sign shops. That was a brief search, not proof that none exists.

## Comparison

**Rediscovered.** Step 1 is value of information, Step 3 is the differing site conditions clause, and Step 4 is the winner's curse. The answer matches the photo-quote, caveat and credited-fee practice described on Signs101.

- **What the derivation adds:** the S × (1 − w) premium, which gives a reason to vary the policy by customer. It is simple arithmetic on known ideas, so it does not count as novel.
- **What the derivation missed:** the contract wording. "Subject to survey" protects the shop only if the quote says what counts as a change and how it is priced. The construction sources also say such clauses may not cover conditions that should have been easy to spot, so a free photo check still matters.
- **Not a corpus error.** Free surveys can be right for a shop with short drives and a high win rate, because S × (1 − w) is then small.

## Possible use

A check to run on real quotes, not a finding about Brand 9:

1. Estimate S, w, q and L from past jobs. Record w separately for repeat customers and cold inquiries.
2. Ask every customer for photos with a tape measure in frame, plus the wall material, power location and access.
3. Quote with the assumptions listed and a stated way to reprice if the survey disagrees.
4. Survey after the order and before fabrication when q × L is more than S.
5. Survey before quoting when the price must be firm and the site could hide a large cost, or when the visit is likely to win the job. Otherwise charge, and consider crediting the fee.
