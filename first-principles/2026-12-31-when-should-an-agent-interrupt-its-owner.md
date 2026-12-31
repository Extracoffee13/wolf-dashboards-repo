# How should an agent decide when to interrupt its owner?

Date: 2026-12-31
Delta category: rediscovered
Confidence: 0.6

## Question

An agent works while its owner is busy elsewhere. It meets something uncertain. Should it act alone, interrupt now, or leave a note for later?

## First-principles answer

Written before any search. All figures are made-up illustrations.

**An interruption buys the owner's judgment and pays with the owner's attention.** It is worth buying only if the judgment could change what happens. There are three options, not two:

1. Act, and mention it in the next digest.
2. Hold, and ask in the next digest.
3. Interrupt now.

**Terms**

- p: chance the agent's own choice is wrong
- L: loss if it is wrong, counting only what cannot be undone, plus the cost of undoing the rest
- k: share of those errors the owner would actually catch when asked
- C: cost of an interruption now; c: cost of one more digest line
- r: loss per hour while the matter waits; t: hours until the owner next looks

**Step 1: act or ask?** Asking removes p × k × L of expected loss. So ask, in some form, when:

    p × k × L > c + cost of waiting for the answer

Three things follow. Uncertainty alone is not a reason to ask: an unsure agent with an easily undone action should act. Confidence alone is not a reason to act: at p = 1% and L = $50,000 the stake is still $500. And k matters: if the owner knows no more than the agent, asking moves the blame without reducing the loss.

**Step 2: now or later?** Once asking is justified, the digest is the rival, not silence. Interrupting now gains only the loss avoided during the wait:

    p × k × r × t > C − c

With C = $10, c = $2, p = 0.5 and k = 0.8, a problem losing $10 an hour is worth $20 of attention if the owner is five hours away, and $8 if two hours away. The first beats the $8 premium; the second only ties. So **severity decides whether to tell the owner, and urgency decides whether to tell them now.** A serious matter that will be no worse tomorrow belongs in the digest. An irreversible deadline is the limiting case: all of the loss lands at one moment, so what counts is whether that moment comes before the owner next looks.

**Step 3: each alert taxes the next one.** An owner learns how often alerts matter and adjusts how carefully to read them. Suppose careful reading falls from 90% to 50% once 20 marginal alerts a month arrive, and one real event a month is worth $500 if read. The noise costs 0.4 × $500 = $200 a month, or $10 per marginal alert, on top of the visible $10. The agent sending the alert does not see this cost, and several agents sharing one owner each see even less of it. So the bar must sit above the visible cost, and the attention budget has to be shared across agents instead of being set by each one.

**Step 4: silence must mean something.** If the agent speaks only when something is wrong, silence has two explanations: all is well, or the agent is broken. With a 2% daily chance of quietly failing, the chance it has failed at some point in 30 silent days is 1 − 0.98^30, about 45%. By then silence says little. The remedy is not a daily all-clear, which Step 3 taxes. It is a check by something else that the agent ran and produced its output, which speaks only when that is missing.

**Step 5: the same problem twice.** A repeat alert carries no new information unless the state has changed, the loss has grown past a new threshold, or there is reason to think the first was missed. A standing problem therefore needs one alert and then a place where it stays visible.

**Step 6: when interrupting, make it cheap.** C is mostly the time to rebuild context and decide. A message with the fact, the consequence, a recommendation and a default ("I will do X at 5pm unless you say otherwise") lowers C. A default is safe only if X is something the agent was already allowed to do. Silence is not consent.

**Answer.** Act alone when the loss is small or can be undone. Ask when p × k × L is large. Interrupt only when the loss before the owner's next look exceeds the cost of attention, including the damage to future alerts. Have something else watch for the agent's own failure.

**Weakest assumptions.** The agent must estimate p, and an agent that is wrong is often also wrong about how likely it is to be wrong. So actions with very large L need a fixed rule that ignores p. The model also treats permission as a cost question. Some actions are the owner's to decide whatever the sums say.

## Corpus answer

Searched after the section above was written. The cloud session's network settings blocked opening the pages, so this rests on search summaries, not full texts.

- **The core rule dates from 1999.** Horvitz's [Principles of Mixed-Initiative User Interfaces](https://erichorvitz.com/uiact.htm) has a system weigh the expected value of acting, asking and doing nothing, with the user's attention as a cost. It also advises deferring action to a less distracting time.
- **Now versus later was formalized as bounded deferral.** [Horvitz, Apacible and Subramani](https://www.interruptions.net/literature/Horvitz-UM05b.pdf) hold an alert until the user is free, up to a set limit. In their studies most busy spells ended within a minute or two. A [related patent](https://patents.google.com/patent/US7529683) chooses the limit by minimizing expected cost.
- **Operations teams use the same split.** Google's [SRE book](https://sre.google/sre-book/monitoring-distributed-systems/) separates pages from tickets and email, and treats a page as a costly interruption that should be actionable.
- **False alarms do reduce response.** [Bliss, Gilson and Deaton (1995)](https://stars.library.ucf.edu/scopus1990/1980) found people roughly match how often they respond to how reliable the alarm is. About 10% of subjects in [Bliss's 1993 dissertation](https://stars.library.ucf.edu/rtd/3614/) went all or nothing instead.
- **Silence is handled with a dead man's switch.** Prometheus users keep a [Watchdog alert](https://training.promlabs.com/training/monitoring-and-debugging-prometheus/metrics-based-meta-monitoring/end-to-end-watchdog-alerts/) always firing, and an outside service raises the alarm if it stops.
- **Recent agent research is still working on this.** [One paper](https://arxiv.org/pdf/2610.41129) finds that uncertainty alone does not settle whether to ask, and that an agent with other work to do can gain by asking early. [DelegationBench](https://arxiv.org/pdf/2610.05532) separates asking for a missing fact from asking for permission.

## Comparison

**Rediscovered.** Steps 1 and 2 are Horvitz's expected-value rule and bounded deferral. Step 3 is the cry-wolf effect, and Step 4 is the dead man's switch.

- **What the derivation adds:** little that is new. It puts four separate literatures into one rule, and it points out that several agents sharing one owner each undercount the attention they use. The search did not look for prior work on that last point, so it is not claimed as novel.
- **What the derivation missed:** asking early. It assumed the agent stops while it waits. An agent that can carry on with other work pays much less to wait, so it should ask as soon as it sees the question coming.
- **What it treated too lightly:** permission. The derivation mentions it only as a weakness, but a missing fact and a missing permission are different questions. The cost sums apply to the first. The second needs a fixed list.
- **A correction to Step 2:** its example uses only the $8 visible premium. Adding Step 3's $10 of hidden cost makes the bar $18. The five-hour case ($20) still passes, narrowly, and the two-hour case ($8) clearly fails.

## Possible use

A rule for scheduled agents, untested:

1. If the action needs the owner's permission, ask, whatever the sums say.
2. If it can be undone cheaply, act and log it.
3. If the loss will not grow before the owner next looks, put it in the digest.
4. Otherwise interrupt once, with the fact, the consequence and a recommendation. Repeat only if something changes.
5. Run an outside check that each scheduled agent produced its output.
