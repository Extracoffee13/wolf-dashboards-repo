# How many proof revisions should a fixed price include?

Date: 2027-01-01
Delta category: rediscovered
Confidence: 0.6

## Question

A sign shop quotes one fixed price that covers design and production. The customer sees a proof and may ask for changes. How many rounds should the price cover, and what should happen after that?

## First-principles answer

Written before any search. All figures are made-up illustrations, not Brand 9 data.

**A proof is an inspection, made at the last cheap moment.** Before production, a change costs some design time. After production, it costs a remake. So the shop wants the customer to look hard at the proof and report every problem. Any rule that discourages that is working against the shop.

**Revisions come from three sources, and they need different rules.**

1. *Shop error.* The proof does not match what the customer asked for. The shop caused it and should pay, without limit.
2. *Discovery.* The customer could not describe what they wanted until they saw it. This is a normal part of custom work and can be priced in advance.
3. *Change of mind or scope.* New wording, a new size, a second decision-maker with other ideas. The customer controls this, so the customer should carry it.

Only the second belongs under a revision allowance. A single count that mixes all three charges customers for the shop's mistakes and gives away new work.

**Why not unlimited?** If a round costs the shop $40 and the customer nothing, the customer will ask for any change worth more than nothing to them. Some of those changes are worth $2. Cost and decision sit with different people.

**Why not charge from the first round?** Suppose a $40 fee makes 1 customer in 20 stay quiet about a real problem, and a remake costs $900. That silence costs 0.05 x $900 = $45 a job, more than the fee brings in. A proof is worth having only if objecting to it is free, at least once.

**How many, then?** Revisions are not spread evenly. Suppose 85% of customers are easy, approving any given proof with probability 0.7, and 15% are hard, approving with probability 0.25. Then:

| Rounds used (n) | Chance a job asks for more | Share of those who are hard | Expected cost still to come at $40 a round |
|---|---|---|---|
| 0 | 37% | 31% | $89 |
| 1 | 16% | 52% | $111 |
| 2 | 9% | 73% | $133 |
| 3 | 5% | 87% | $147 |

The average job needs only 0.8 rounds, about $33. What matters is the last column: **each extra round asked for is evidence that more will follow.** If the approval rate were the same for everyone, the column would be flat and no round would be a better place to stop than any other. The mixture of customers is what makes a limit useful.

Enforcing the limit also has a cost: an awkward conversation, and some chance of losing the customer. Call it D. Stop when the expected cost still to come exceeds D. If D is $100, include one round. If D is $120, include two. If D is $140, include three. So the answer is a small number, **one to three, with two a sensible middle**, and it rises with the value of the relationship.

**The limit should trigger a change of method, not just a fee.** By the third request the customer is probably hard, and the likely cause is that the brief is wrong or the real decision-maker has not been in the room. A fourth proof does not fix that. A ten-minute call might. The fee matters less as income than as a reason to stop and ask.

**Three design consequences**

- *Price the average in.* About $33 a job must be recovered somewhere. On a $3,000 sign that is 1%. On a $150 banner it is 22%, so small jobs need a cheaper process: a template, or the customer's own file with one check.
- *Count rounds, not changes.* Each round has a fixed cost to reopen, re-export and wait. Counting rounds rewards the customer for gathering every comment, and every decision-maker, into one reply.
- *State it before the first proof.* A limit announced at round three reads as a penalty. Stated up front, it prompts the customer to prepare.

**Answer.** Include two rounds of customer-preference changes. Correct shop errors free, always. Re-quote changes of scope at once, even in round one. When the allowance runs out, talk before drawing again, then charge for time.

**Weakest assumptions.** The 85/15 split and D are invented, and the answer moves with them. The table also assumes a customer's approval chance stays constant. If each round teaches the designer something, later rounds should succeed more often, which argues for more patience. The 1-in-20 silence figure is a guess too.

## Corpus answer

Searched after the section above was written. The cloud session's network settings blocked all four pages it tried to open, so this rests on search summaries, not full texts.

- **Sign shops: two is the most common number found.** The search summary reported two sign sellers that include two revisions and then charge, and one shop that modifies a chosen sketch up to twice and then charges $75 a change. Pages in those results include [Sttark](https://sttark.helpscoutdocs.com/article/138-design-revisions), [Perfect Golf Event](https://help.perfectgolfevent.com/support/solutions/articles/33000236241-are-there-additional-costs-for-the-design-or-shipping-of-signs-and-banners-) and a [Signs101 thread](https://signs101.com/threads/sign-design-revisions.161417). The summary did not say which page each policy came from.
- **Agencies: two to three rounds**, then hourly or per-round billing, according to [Mediabistro](https://www.mediabistro.com/be-inspired/advice-from-the-pros/when-does-a-revision-become-billable-the-question-every-agency-answers-too-late/), which calls this common practice and not a universal standard.
- **Printers split changes by cause.** Author's alterations are billed to the client; printer's errors are not ([WhatTheyThink](https://whattheythink.com/articles/76-aas-vs-pes-viva-la-difference/), [Printing Industry Exchange](https://www.printindustry.com/Newsletters/Newsletter-143.aspx)).
- **Many rounds point to a process problem.** [GoProof](https://www.goproof.net/blog/design-review-feedback-loops-how-to-break-the-cycle), a vendor blog, blames projects that run past four rounds on a drifting brief, unclear authority or scattered feedback. [ManyPixels](https://www.manypixels.co/blog/get-a-designer/design-approval-process) prefers a kickoff call to extra rounds.
- **No economic model turned up.** One search for research on the best number of revisions found only general contract theory.

## Comparison

**Rediscovered.** The number (two), the split by cause, and the advice to fix the brief all match existing practice.

- **What the derivation adds:** a reason for having a limit at all. It works because customers differ, so a request for another round is evidence of a hard customer. The sources found give the number without that reason. One search is too little to call the idea novel.
- **Where it disagrees with a source:** the summary says one signage seller counts error corrections toward its two revisions. If that includes the shop's own errors, it discourages customers from reporting exactly what a proof exists to catch. Printing custom sides with the derivation.
- **What the derivation missed:** naming one approver at the start. It treated the absent decision-maker as something to discover at round three, when asking on day one costs almost nothing. It also left "round" loosely defined, and sources describe disputes over whether small tweaks count.
- **What agreement does not prove:** the 85/15 split was chosen, not measured, and a different D gives one or three. Matching the common answer supports the structure of the argument more than the number.

## Possible use

Draft terms, untested:

> Your price includes two rounds of changes. A round is one reply with all your comments, from the person who approves the job. We fix our own mistakes free, at any point. New sizes, wording or concepts are quoted separately. After two rounds we will call you before drawing again.

To replace the invented figures, log three things per job: rounds used, cause of each round (shop error, preference, scope), and design minutes. Around 50 jobs would show roughly how many customers need more than two rounds.
