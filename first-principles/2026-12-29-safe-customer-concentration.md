# What customer concentration is safe for a small shop?

Date: 2026-12-29
Delta category: rediscovered
Confidence: 0.6

## Question

One customer makes up a large share of a sign shop's sales. How large a share is safe, and what makes it safe?

## First-principles answer

Written before any search. All figures are made-up illustrations, not Brand 9 data.

**"Safe" means the shop outlives losing the customer.** A share of sales is not a danger in itself. The danger is running out of cash between losing the customer and replacing the work. So the question is about cash and time, and the share is one input.

**Measure everything in months of normal sales.**

- s: the customer's share of sales
- m: contribution margin, the part of each sales dollar left after materials, freight and other costs that stop when the job stops
- p: profit margin, after paying the owner a market wage
- T: months to replace the lost work, or to cut the overhead that served it
- D: months of the customer's sales sitting unpaid
- R: cash plus credit that would still be available on the bad day

**Step 1: when does losing them cause a loss at all?** The shop stops earning s×m each month. It was making p. It starts losing money only when s×m > p, so the first threshold is:

    s* = p / m

At a 10% profit and a 45% contribution margin, that is 22%. Below it, losing the customer wipes out some or all of the profit but burns no cash. A shop at 5% profit crosses the line at 11%. The threshold depends on the shop's own margins, so no single percentage can suit every shop.

**Step 2: how much cash does the gap burn?** If the lost work refills evenly over T months, the shortfall shrinks to zero before T is up. Adding it up:

    burn = (s×m − p)² × T / (2×s×m)

It grows faster than the share does, because only the part above s* hurts.

**Step 3: leaving and defaulting are different events.** A customer who leaves usually still pays what they owe. A customer who goes broke does not, and the shop has already paid for the materials and labor in those invoices. That adds s×D to the loss.

| Share | Burn if they leave, T = 6 | Burn if they leave, T = 12 | Loss if they default, T = 12, D = 1.5 |
|---|---|---|---|
| 20% | 0.00 | 0.00 | 0.30 |
| 30% | 0.03 | 0.05 | 0.50 |
| 40% | 0.11 | 0.21 | 0.81 |
| 50% | 0.21 | 0.42 | 1.17 |
| 60% | 0.32 | 0.64 | 1.54 |

(Months of normal sales, with m = 45% and p = 10%.)

In this example the unpaid invoices matter more than the lost work at every share shown. Turned around, with T = 12, the largest share a given reserve can carry through a default is about 30% with half a month of sales in reserve, 45% with one month, and 72% with two.

**Step 4: count customers by what could take them out together.** Ten homebuilders in one region are ten names but one housing market. For a downturn, their shares add up. The reverse also holds: divisions of one large company may buy separately, so one can leave without the others, but they share one credit risk. The share to test is the largest group that one event could remove.

**Step 5: the big account is not what makes the shop fragile.** Suppose the shop adds a large customer and no new overhead. If that customer later leaves, the shop is back where it started, and kept the profit in between. The damage comes from the lease, machine or hire taken on to serve them, because those costs stay. So:

- Turning away good work to improve the percentage makes the shop poorer, not safer.
- Matching the length of the commitment to the length of the customer's commitment does make it safer. Overtime, trade partners and short rentals can leave when the customer does.
- Part of the account's profit should go to the reserve that covers its loss.

**Answer.** A share is safe when R covers both the burn while replacing the work and the unpaid invoices, for the largest group of customers one event could remove. Below p/m, losing the work alone burns nothing, though unpaid invoices can still hurt. Above it, safety has to be paid for with reserves, faster payment or overhead that can be cut.

**Weakest assumption.** T is guessed and treated as independent of the event. In a downturn, replacement work dries up at the same moment, so T is longest exactly when it is needed. R may also shrink, because a bank can cut a credit line when it sees the same customer fail.

## Corpus answer

Searched after the section above was written. The cloud session's network settings blocked opening the pages, so this rests on search summaries, not full texts.

- **The usual answer is a fixed percentage.** [BizBuySell](https://www.bizbuysell.com/learning-center/article/evaluating-customer-concentration/) tells buyers no customer should pass 10% of revenue. [Sofer Advisors](https://soferadvisors.com/insights/blog/customer-concentration-why-it-cuts-sale-price-10-to-30-percent/) puts the first flag at 20% and says SBA lenders cut back at 25–30%. These are advisor and broker sites. No primary SBA source turned up.
- **Lenders cap it through unpaid invoices.** Lenders against receivables often [stop counting a single customer's invoices above a set share](https://www.abfjournal.com/understanding-the-concept-and-rationale-of-standard-accounts-receivable-ineligibles/). One source gave a typical range of 15–25%.
- **Research is split on whether concentration hurts.** [Patatoukas (2012)](https://newsroom.haas.berkeley.edu/research/less-more-unexpected-value-suppliers-have-few-major-customers-2/) found suppliers with a few big customers were more profitable. [Irvine, Park and Yildizhan](https://mpra.ub.uni-muenchen.de/53886/) found it hurts early in a firm's public life and helps later, because serving big customers means larger fixed costs. A [later paper](https://link.springer.com/article/10.1007/s11142-018-9469-8) argues the average effect on suppliers is negative. All of this concerns public companies, not small shops.
- **Sign shops do run concentrated.** One owner in a [Signs101 thread](https://www.signs101.com/threads/good-bad-of-depending-on-just-a-few-large-clients.162052) reported about 60% of sales from 10 clients. No sign-specific threshold was found.

## Comparison

**Rediscovered.** The first threshold, p/m, is the "margin of safety" from standard break-even accounting, applied to one customer. The point that fixed costs taken on for a big customer cause the damage matches Irvine, Park and Yildizhan.

- **What the derivation adds:** it links those known pieces to a cash reserve, and separates a customer leaving from a customer defaulting. That shows why a flat 10% or 25% rule can be too strict for a shop with cash and too loose for one without.
- **What the derivation missed:** bargaining power. It held margin fixed, but a customer who knows they are half the sales can push for lower prices and slower payment. That lowers p and raises D, so the shop gets weaker before anyone leaves. It also missed that buyers and lenders apply the flat rules anyway, so concentration can cut the sale price or credit line of a shop that is safe on cash.
- **Not a corpus error.** An outsider cannot see a shop's margins or cash, so a flat percentage is a reasonable screen for them. It is a poor target for the owner.

## Possible use

A check to run on real books, not a finding about Brand 9:

1. Group customers by what could remove them together: same parent company, or same housing market.
2. Take the largest group's share and compare it with p/m.
3. Add their unpaid invoices to the burn estimate, and compare the total with cash on hand.
4. If cash falls short, try faster payment terms or deposits first, then a larger reserve, then swapping fixed overhead for trade partners.
5. Track price and days-to-pay for the largest account. Slippage in either is the early warning.
