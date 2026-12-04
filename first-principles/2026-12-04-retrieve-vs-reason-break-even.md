# First-Principles Spike — 2026-12-04

**Question:** When should an agent retrieve vs. reason — what is the break-even cost of a wrong retrieval?

*(Source: open item in `first-principles-backlog.md`. Chosen because the spike log shows the same few questions repeated over and over, with letter height vs. viewing distance spiked 15+ times. This one had never been spiked.)*

---

## 1. First-principles answer (written before any search)

**Primitives.** An agent has a question Q and a loss L if it acts on a wrong answer. It can:
- **Reason**: cost `c_r`, error rate `e_r`
- **Retrieve**: cost `c_t`, error rate `e_t`
- **Both**: cost `c_r + c_t`, and use any disagreement between them as a signal

An error only costs L if nothing downstream catches it. Call the catch rate `k`. So the expected cost of a path is `c + e·(1−k)·L`.

**Retrieval error is a product, not one number.** `1 − e_t = P(the right source is found) × P(the source is correct and current) × P(the agent applies it correctly to Q)`. Each factor can fail on its own. A search that returns the right page about the wrong product, or last year's price, still counts as a retrieval.

**The asymmetry that matters: catch rates differ.** A wrong answer from reasoning arrives without backing. The agent and its reviewers still treat it as a guess and check it. A wrong answer from retrieval arrives with a citation, so people check it less: `k_t < k_r`. A wrong retrieval does more damage than an equally likely wrong derivation, because it switches off the checking that would have caught it.

**Break-even.** Retrieve when

    c_t + e_t(1−k_t)L  <  c_r + e_r(1−k_r)L

This gives a maximum tolerable retrieval error rate:

    e_t*  =  [ e_r(1−k_r)L − (c_t − c_r) ] / [ (1−k_t)L ]

What follows from it:
1. **The kind of knowledge decides `e_r`.** For contingent facts (prices, codes, vendor specs, dates, what a portal shows right now), reasoning cannot produce the answer, so `e_r ≈ 1`. `e_t*` is then large: retrieve, even from a mediocre source. For derivable truths (geometry, unit economics, cap-rate arithmetic, legibility as visual angle), `e_r` is small. `e_t*` becomes tiny, often below what any real source achieves, and retrieval mostly adds false authority. Conventions (the constants an industry happens to use) sit in between: reasoning gets the structure and retrieval supplies the constant.
2. **Higher stakes push toward doing both, not toward retrieving.** As L grows, the cost terms stop mattering and only `e·(1−k)` counts. The cheapest way to cut that is two partly independent estimates plus a rule that disagreement means investigate. If errors are independent, the combined undetected error is about `e_r·e_t`.
3. **Order matters.** Reasoning first and then retrieving gives two independent samples. Retrieving first anchors the reasoning on the source, the errors become correlated, and the combined error falls back to about `e_t`. Same cost, very different error. This is the whole case for this spike protocol.
4. **The cheapest, most reliable retrieval is the agent's own history.** For "has this been done / what did we decide," `c_t` is near zero and `e_t` is near zero when the history is reachable. Failing to look is the most expensive kind of reasoning: it re-derives work that is already done. This spike log is the example: with each run on a fresh branch, the question picker could not see its own past and re-spiked letter height more than 15 times.

**Rule:** Classify Q first. Contingent → retrieve. Derivable → reason, and retrieve only as an independent check *after* reasoning. Anything about our own prior work → always retrieve. Where stakes are high, do both, in that order, and treat disagreement as the trigger to investigate.

---

## 2. Corpus answer (searched after writing §1)

The orthodox answer comes from the adaptive-retrieval research on retrieval-augmented generation (RAG):

- **Retrieve for long-tail facts, skip it for popular ones.** In *When Not to Trust Language Models* (Mallen et al., ACL 2023, PopQA), models do badly on less-popular facts and retrieval helps a lot there. On popular facts, retrieval can *hurt*. Their "Adaptive Retrieval" retrieves only when entity popularity falls below a threshold tuned for each relation type. It improves accuracy and lowers cost. [arxiv.org/abs/2212.10511](https://arxiv.org/pdf/2212.10511)
- **Let the model learn when to retrieve.** Self-RAG (Asai et al.) uses reflection tokens to decide when to retrieve and to critique what comes back. Follow-up work (RetrievalQA) finds these decisions still need threshold tuning, and plain prompting does not produce reliable retrieval decisions. [arxiv.org/abs/2402.16457](https://arxiv.org/pdf/2402.16457v2)
- **Wrong retrieval wins over correct reasoning.** ClashEval reports that GPT-4o drops its own correct answer for incorrect retrieved content more than 60% of the time. Related work shows that passages similar to the question but irrelevant to it, which retrievers tend to surface, mislead models. Mitigations such as CARE add a context assessor that decides whether to trust the retrieved text or the model's memory. [arxiv.org/html/2404.03302](https://arxiv.org/html/2404.03302v2) · [arxiv.org/html/2502.19779](https://arxiv.org/html/2502.19779v2)
- **Decision theory in general:** this is a value-of-information problem. Acquire information when its expected reduction in loss is greater than its cost. Anchoring (Tversky & Kahneman) is the standard account of why the first number you see biases what follows.

---

## 3. Delta

**Category: rediscovered**, with a smaller novel part.

**Matches the corpus.** "Retrieve when the fact can't be derived or is long-tail, reason when it is well known or derivable" is Mallen et al.'s popularity threshold in other words. "A wrong retrieval does more damage than a wrong derivation" matches ClashEval's finding that models override correct prior knowledge for wrong context more than 60% of the time. The break-even inequality is ordinary value-of-information reasoning.

**Where the first-principles framing goes further (the novel part):**
1. The corpus treats over-trust as a flaw of the *model* and fixes it inside the model (context assessors, reflection tokens). The derivation puts it in the *loss function* as a lower downstream catch rate (`k_t < k_r`). Citations suppress *reviewer and system* checking as well, so the fix belongs in the workflow too: label retrieved claims, still require a check on them.
2. Order as a lever for independence. Reasoning before retrieving turns two correlated estimates into two independent ones at the same cost. The RAG literature mostly asks *whether* to retrieve, not *in what order relative to reasoning*.
3. Retrieving your own history is a separate class: near-zero cost and near-zero error, yet the most often skipped. This spike log shows it: with each run on a fresh branch, the question picker could not see its own past and spiked letter height 15+ times.

**Commentary.** The reasoning reproduced the core result before any search. That supports the protocol. The useful output is operational: classify the question before choosing the path, reason before retrieving on derivable questions, and always retrieve your own history. **Action for this pipeline:** the backlog and log must be read from *all* prior spike branches, or merged to `main`. Otherwise the picker will keep re-spiking the same question.
