# How much remake rate can a sign job absorb before the margin is gone?

Date: 2026-12-24 | Category: **rediscovered** | Confidence: 0.7

## 1. First-principles answer (derived before searching)

**Primitives.** A custom sign has one buyer, so a wrong one is worth about zero. The buyer pays once, however many times it is made. A remake is therefore pure cost with no revenue attached. A remake can also go wrong.

**Symbols, all as a share of price.** c = direct cost. m = 1 - c = gross margin. h = overhead the job must carry. n = m - h = net margin. r = chance any one attempt has to be redone. L = cost of a remake relative to the original direct cost (1 = same cost; above 1 with rush freight or a second crew trip; below 1 if only one panel is redone or a supplier absorbs some of it).

**Expected remakes per job.** Attempts fail independently at rate r, so the expected number of remakes is r + r^2 + r^3 + ... = r / (1 - r).

**Break-even.** The remake bill equals the margin available:

    L * c * r / (1 - r) = margin

**Result 1: gross profit.** Set margin = m and L = 1. The solution is r = m. *The remake rate that wipes out gross profit equals the gross margin.* A 40% margin job dies at a 40% remake rate. That sounds comfortable, and it is the wrong comfort.

**Result 2: net profit.** Overhead is still owed, so the margin available is n, not m:

    r* = n / (n + L * c)

**Worked example (illustrative numbers, not Brand 9 data).** c = 0.60, m = 0.40, h = 0.30, n = 0.10:

| Case | Remake cost, share of price | Break-even rate |
|---|---|---|
| Gross profit only, same-cost remake | 0.60 | 40% |
| Net profit, same-cost remake | 0.60 | 14.3% |
| Net profit, remake costs 1.5x (rush, second trip) | 0.90 | 10% |
| Net profit, shop full, remake displaces a similar paid job | 1.00 | 9.1% |

The last row adds the displaced job's 0.40 gross margin to the remake's direct cost of 0.60. When the shop is full, a remake costs a full sale price.

**Result 3: jobs lost per remake.** One remake consumes L * c / n jobs' worth of net profit: 6 good jobs in the base case, 9 at 1.5x. This is easier to use day to day than a rate.

**Result 4: break-even is not the target.** The target is where the next dollar of checking stops paying. A check costing k that lowers the remake rate by D is worth doing when

    k < D * (remake cost + goodwill lost)

For a $300 order with $180 direct cost and L = 1.2, a remake costs $216. A check that removes two points of remakes is worth up to $4.32 an order, about 6.5 minutes at $40 an hour, before goodwill. On a $3,000 order the same check is worth about 65 minutes. *Checking effort should scale with remake cost, not be equal for every order.*

**What this says about particular jobs:**

1. **Weight the rate by dollars.** Ten remade yard signs and one remade monument are not the same event.
2. **Errors differ in reach.** A scratched panel redoes one panel (small L). A wrong phone number on an approved proof redoes the whole run (L = 1 or more). The effort belongs on proof content, size and quantity.
3. **Install errors sit at the top.** They add a second trip to a remade sign.
4. **A supplier's free reprint does not make L zero.** Freight, handling and delay stay with the shop.

**Weak points.** Failures are not independent: a wrong file fails every time until someone fixes the file. The model ignores buyers who never return. One very large failed job can hurt a small shop even when the average is fine.

## 2. Corpus answer

Evidence limit: full pages were unreachable from this environment (signs101.com and asq.org both failed to load), so this rests on search-result summaries. Nothing below was read in the original.

- **Trade practice.** No authoritative remake-rate benchmark for sign shops turned up. In a Signs101 thread asking for an acceptable percentage, one owner adds an allowance to every estimate and another absorbs mistakes as lost money; no average was settled. ([Signs101 thread](https://signs101.com/threads/acceptable-percentage-of-mistakes-redos.96727/post-1022473)) Signs of the Times lists wasted material and mistakes among pricing cost factors. ([pricing primer](https://signsofthetimes.com/a-sign-pricing-primer/))
- **Repeated rework.** A process-cost patent sums rework cost over successive attempts, each weighted by the chance of reaching it, the same structure as section 1. ([US 9020625](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9020625))
- **When to check.** Deming's kp rule: inspect everything when the defect rate exceeds k1/k2 (cost to inspect one / cost of a defect that gets through), otherwise inspect nothing. Sampling in between is rarely optimal. ([SPC for Excel](https://spcforexcel.com/knowledge/basic-statistics/inspecting-supplier-material), [later discussion](https://scilit.com/publications/5aafa28ba3ee06f9bc19a4b9e6041137))
- **Overall size.** Cost of poor quality is commonly quoted at 10-20% of sales, with wide ranges by industry. These figures are secondhand and include far more than remakes. ([ANSI blog on ASQ TR2](https://blog.ansi.org/ansi/asq-tr-22024-cost-of-quality/?amp=1), [ReliaMag](https://reliamag.com/articles/cost-of-poor-quality-scrap-rework-returns/))

## 3. Delta: rediscovered

Result 4 is Deming's kp rule. If a check catches every error, D equals the error rate p, and "k < D * remake cost" becomes "p > k1/k2". The repeated-attempt sum is standard as well.

The net-margin limit, n / (n + L * c), did not appear in the searches. It is simple algebra on ordinary cost accounting, so its absence from a few searches is not evidence that it is new.

The corpus also sharpened the answer. Section 1 said checking effort should scale with remake cost. Deming's version is stricter: for any one check, do it on every order above a cost threshold and on none below it. Partial effort is usually the wrong choice.

## 4. Commentary

- **The trap is the gross-margin comfort.** The same job reads as surviving a 40% remake rate or a 14% one, depending on whether overhead is counted.
- **Testable on real jobs.** Log each remake with its cost, cause and who paid. Remake dollars divided by direct-cost dollars, compared with n / c (0.167 in the base case), shows how much of the net margin remakes are eating.
- **Practical rule.** Choose a check, divide its cost by the errors it prevents per order, and run it on every order whose remake would cost more than that.
