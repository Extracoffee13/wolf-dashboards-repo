# First-Principles Spike — 2026-12-09

**Question:** For a small real-estate hold, which matters more over 10 years: entry cap rate or rent growth? Derive the break-even.

**Delta category:** rediscovered (with one novel edge)
**Confidence:** 0.75

---

## 1. First-principles answer (derived before any retrieval)

**Primitives.** A property is a claim on a stream of net operating income (NOI). You pay price P. Year-1 NOI = c·P, where c is the entry cap rate. NOI grows at g per year. You sell at year 10 at an exit cap c_x applied to year-11 NOI. Money comes back two ways: cash each year (income) and the sale (capital).

**Step 1: the unlevered return identity.** If the exit cap equals the entry cap, the price grows exactly with NOI. Each year you get yield c on the current value, and the value grows by g. So the unlevered IRR = c + g, exactly. This is the Gordon growth identity run in reverse: c = r − g, so r = c + g.

Consequence: **one point of entry cap is worth exactly one point of sustained annual growth.** The break-even between deal A (c_A, g_A) and deal B (c_B, g_B) is:

    g_B − g_A = c_A − c_B

Worked example. A buys at an 8% cap with 1% growth. B buys at a 5% cap with 4% growth. Both IRRs are 9%. So on the headline number the question "which matters more?" has no answer: they are interchangeable one for one.

**Step 2: they are not interchangeable once you look at what is known and when the money arrives.**

1. *Certainty.* The entry cap rate is a fact on the day you close: price and in-place NOI. Growth is a forecast. A known 3-point yield edge goes up against a 3-point growth edge that you must earn every year for 10 years. Forecast error compounds: a 1-point growth miss over 10 years is (1.01)^10 ≈ 10.5% of terminal NOI.
2. *Timing.* A collects about 84% of its price back as cash over 10 years (8% × a growing annuity factor ≈ 10.5). B collects about 60% (5% × ≈12.0). So B's return sits much more in the sale, which means it depends on the market on one future date.
3. *Exit-cap sensitivity is asymmetric.* Value = NOI / c, so dV/V = −dc/c. A 50 bp cap expansion cuts value by 50/550 ≈ 9.1% at a 5% cap, but only 50/850 ≈ 5.9% at an 8% cap. **Low-cap assets carry more "cap duration" (about 1/c)**, and B also holds more of its value in that exit. So the risk of the exit cap moving falls hardest on the growth deal, twice over.
4. *Leverage and survival.* With debt at rate i, positive leverage on day one requires c > i (roughly, before amortization). The debt service coverage ratio (DSCR) in year 1 depends only on entry NOI and the loan, not on growth. Small holds die from cash-flow shortfalls in years 1–3, not from a weak IRR in year 10. Entry cap governs survival. Growth only matters if you survive to collect it.
5. *Capex.* "Rent growth" is not NOI growth. Older, higher-cap assets often need more capex, so their true g is lower than rent growth suggests. Measure g after capex reserves, or the comparison is biased toward the high-cap deal.
6. *The market already prices growth.* c = r − g means a low cap is low because the market already expects high g. Buying B only adds value if your growth forecast beats the market's implied g. Buying A only adds value if the market's discount for low growth is too steep. The real question is which input is mispriced, not which input "matters more".

**Break-even with risk.** Require the growth deal to clear the yield deal by a premium for forecast error and exit-cap duration:

    g_B − g_A > (c_A − c_B) + π,   where π ≈ σ_g·√T/T + Δc_x·(1/c_B − 1/c_A)/T

Here σ_g is the uncertainty in your growth forecast, T is the hold in years, and Δc_x is the likely move in exit cap. For a small, levered, single-asset hold, π is plausibly 50–150 bp.

**Answer.** On paper they trade one for one (IRR = c + g − Δcap/T). For a *small* hold, entry cap rate matters more because it is certain, it is front-loaded, it sets DSCR and survival, and it lowers exit-cap sensitivity. A growth thesis has to beat the yield gap plus a risk premium of roughly 0.5–1.5 points per year.

## 2. Corpus answer (retrieved after derivation)

- Practitioner and academic sources use the identity **total return = income return + capital return**, with **income return ≈ cap rate** and **capital return ≈ NOI growth − change in cap rate**. NCREIF's index-review slides add a **sector capex drag of about 1.2% per year**. The NMHC Research Foundation paper uses IRR ≈ cap rate + income growth and argues low caps are justified only if growth is sustained.
- The growing-perpetuity framing (value = NOI / (r − g)) is standard. Origin Investments notes that a cap rate embeds both the required return and the expected growth.
- The data show income dominates realized returns. NCREIF NPI one-year total return to 2Q 2026 was 5.0%: 4.7% income and 0.3% appreciation. Callan notes that as spreads narrow, more of the return shifts to the "more speculative" appreciation component.
- Familiar maxims: "you make your money when you buy" and "positive leverage requires cap > cost of debt".

## 3. Delta

**Category: rediscovered.** The core identity (IRR ≈ c + g − Δcap, income ≈ cap) and the capex adjustment came out of the derivation independently and match the orthodox answer. The finding that income makes up most of realized return supports the conclusion that entry cap matters more.

**Novel edge (small):** the corpus states the identity but does not usually give an explicit *risk-adjusted break-even* that puts three things together: (a) the 1/c exit-cap duration asymmetry, (b) the back-loading of growth deals, and (c) the fact that DSCR survival depends on entry NOI alone. Together these give a rule a small operator can use: *demand that growth beat the cap gap by 50–150 bp*. The corpus treats each piece separately.

**Commentary.** The derivation missed only one thing the corpus had: a specific capex-drag number (~1.2% a year). The derivation knew capex mattered but could not size it. That is typical: reasoning finds the structure, retrieval finds the constants.

## 4. Implication for Hartley Capital

When screening small holds, compare deals on **c + g_after_capex**, not on headline cap or headline rent growth. Then require any lower-cap "growth" deal to clear the higher-cap alternative by at least 100 bp, and check year-1 DSCR on in-place NOI only.

Sources: NMHC Research Foundation, "Explaining High Apartment Returns" (nmhc.org); Origin Investments on cap rates and growth (origininvestments.com); NCREIF 2Q 2026 NPI snapshot, press release and index-review slides (ncreif.org); Callan real estate indicators (slideshare); Plante Moran on cap rates (plantemoran.com).
