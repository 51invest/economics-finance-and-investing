---
lang: en
title: Valuation Sensitivity and Scenarios
slug: valuation-sensitivity-and-scenarios
summary: >-
  Test how much a valuation conclusion depends on its key assumptions using
  sensitivity tables and probability-weighted scenarios; all example numbers are
  hypothetical.
---

## Problem and output

The input is a base-case DCF, credible ranges for its key parameters and a set of defined scenarios. The output is not a new target price. It is the response of value to each parameter, a scenario range, a probability-weighted value where probabilities are stated, and a list of assumptions worth checking first. The question is "how robust is the conclusion, and what would overturn it?"

## Inputs and data requirements

Base free cash flow, a five-year forecast, perpetual growth, the discount rate, bounds for each parameter with a rationale, and scenario probabilities with trigger conditions. Bounds should come from historical ranges, peer ranges or market-implied values, with the source stated. MD&A and risk factors in filings can set scenario triggers. Align the price, statements and forecast to the same date; keep currency and nominal or real treatment consistent; label any probability that is an assumption rather than an estimate.

The SEC investor guide explains that management’s discussion and analysis presents management’s view of results, of known trends or uncertainties that could materially affect results, and of critical accounting estimates and assumptions; when those estimates change the reported figures change, so scenario triggers need a stated source [3].

## Assumptions

Teaching assumptions: every amount in this article is in CNY millions; the currency is a label this article invents, pointing at no real company and at no currency-specific data from any source. FCF1 = 100 (that is, 100 million yuan), received at year-end, then 8% annual growth from year 2 through year 5, then 2.5% in perpetuity; r = 9%. `EV = Σ FCF_t/(1+r)^t + TV/(1+r)^5`, with `TV = FCF5 × (1+g∞)/(r - g∞)`. Base EV is about 1,844.7, and the present value of terminal value is 75.6% of it. Sensitivity changes only r and g∞; scenarios separately change cash flow, growth and discount rate.

The discounting relation here follows OpenStax: each period’s cash flow and the terminal value are discounted at the required return, so terminal value, growth and the discount rate jointly determine value, and the same section lists the limits of the DCF model [2].

## Steps

1. Recompute the base case: FCF5 = 136.0, terminal value PV = 1,394.4, EV = 1,844.7.
2. Build a 3×3 table for r = 8%, 9%, 10% and g∞ = 2.0%, 2.5%, 3.0%; EV ranges from 1,515.4 to 2,370.4.
3. Measure one-at-a-time effects: +1 percentage point in r cuts EV by 13.7%; +0.5 percentage points in g∞ adds 6.7%.
4. Define scenarios: bear (FCF1 = 80, g = 0%, r = 10%, g∞ = 2%), base, and bull (FCF1 = 108, g = 11%, r = 8.5%, g∞ = 3%).
5. Value them: 936.6, 1,844.7 and 2,563.1.
6. Weight 30%, 50% and 20%: the expected value is 1,716.0, 7.0% below the base case.
7. Write the trigger for each scenario (demand, price, cost, rates) and note the tails the scenarios omit.

Forecast first, then scenario, is OpenStax’s order: cash-flow forecasts rest on many assumptions, changing one variable propagates through the formula, recession and expansion scenarios can be compared this way, and growth by itself does not guarantee higher profit or cash [1].

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-012-chain-title fig-inv-012-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-012-chain-title">INV-012: three-stage chain</title>
    <desc id="fig-inv-012-chain-desc">Rebuild the base: Fix FCF and discount rate; Three scenarios: Pessimistic, base, optimistic; Weight them: Probabilities and triggers</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Rebuild the base</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Fix FCF and discount rate</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Three scenarios</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Pessimistic, base, optimistic</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Weight them</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Probabilities and triggers</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-012 — Rebuild the base → Three scenarios → Weight them. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

The table shows that terminal value dominates: small changes in r and g∞ move the conclusion. The scenario range is 936.6 to 2,563.1, the top about 2.7 times the bottom, and the weighted value sits below the base case, so the base case is not the expected value once a downside is admitted. The weights are judgement, not data. Report the range, the weights and the single-variable elasticities together rather than one number. Sensitivity is a local, one-at-a-time comparison that holds other inputs fixed; if r and g∞ move together, the actual range is wider.

## Failure conditions

- parameter ranges have no rationale, or a sensitivity table is read as a probability distribution
- r is close to or below g∞, so terminal value explodes
- scenarios overlap or probabilities do not sum to 100%
- the same cash flows are paired with different discount rates without a reason
- tax, FX, dilution or minority interests are ignored
- the weighted result is presented as a forecast or target price

## Verification

Plug each parameter set back into the model; cross-check with an exit multiple or a dividend discount model; test alternative forecast horizons and FCF definitions; confirm the scenario ranking survives an alternative model; record intermediate values so the table can be rebuilt.

## Reproduction

Formulas: `EV = Σ_{t=1}^{5} FCF_1(1+g)^{t-1}/(1+r)^t + TV/(1+r)^5`, `TV = FCF_5(1+g∞)/(r-g∞)`, and `E(V) = Σ p_i V_i`. Build the 3×3 grid with a spreadsheet data table or a loop, keeping one decimal place.

## Sensitivity table: every cell needs a consistent assumption

Fix a baseline first: free cash flow 200, perpetual growth g and discount rate r, with value=FCF×(1+g)÷(r-g). At r=8% and g=3%, value is 4,120; at r=9% and g=3%, 3,433; at r=10% and g=3%, 2,943; at r=9% and g=2%, 2,914.

Read the direction of change first. A one-point rise in r cuts value from 4,120 to 3,433, or 16.7%. A one-point fall in g cuts it from 3,433 to 2,914, or 15.1%. Both moving adverse gives 2,943, a 28.6% cut.

Each cell needs a consistent set of assumptions. If the discount rate rises because growth is stronger, cash-flow forecasts should rise too; if it rises because risk premia are higher, cash flows can stay unchanged. Moving r without the numerator turns the table into number collage.

Refutation: if value remains above the market price under reasonable assumptions, the original judgement must be redone; if probability weighting puts the result outside the range, the weights lack evidence. The residual risk is terminal-value dominance, where a small change in perpetual growth is amplified.

Compute terminal-value share separately. In a perpetual-growth model it can exceed 70% of enterprise value, so a fall in g from 3% to 2% is amplified through the terminal value. When reading the sensitivity table, check the terminal share before the first few years of cash flow, or recent forecasts will dominate the eye.

Probability weighting is not averaging four cells. If each scenario's probability comes from a macro model or historical frequency, cite it; without evidence, show a range and do not give an expected value. The residual risk is that the discount rate and growth assumption move together, which one-variable sensitivity understates.

## Boundary case: A four-cell sensitivity table: discount rates of 8/9/10% and growth of 2/3%

With base free cash flow of 200, perpetual growth g and discount rate r, value = FCF × (1 + g) ÷ (r - g). At r = 8% and g = 3%, value is 4,120; at 9% and 3%, 3,433; at 10% and 3%, 2,943; at 9% and 2%, 2,914. A one-point rise in the discount rate cuts value from 4,120 to 3,433, or 16.7%; a one-point fall in growth cuts it from 3,433 to 2,914, or 15.1%. When both move against the holder, value is 2,943, a 28.6% decline.

The conclusion reverses when the cash-flow forecast moves with the macro scenario: if a higher discount rate comes with stronger growth, free cash flow is also revised up, so moving r without the numerator is wrong. The boundary is that a sensitivity table is conditional recomputation, not a probability-weighted conclusion. If probabilities are attached to cells, they need a basis, not guesswork.

All numbers are teaching assumptions, not investment advice.

A sensitivity table must also state how cash flow and the discount rate move together. If growth changes capital spending and working capital, free cash flow cannot stay fixed; if risk premium rises with leverage, the discount rate is not independent. Each cell needs a consistent set of assumptions, or the table is only a number collage.

## Related

- Required prerequisite: Cash-Flow Valuation: A Research Process (INV-009).
- Related reading: Cash-Flow Valuation: A Research Process (INV-009), Comparability in Relative Valuation (INV-010), Reverse Valuation and Expectations (INV-011).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Valuation sensitivity is not producing more numbers; it is finding which assumption flips the conclusion. Move revenue growth, margin, discount rate and terminal multiple one notch each and observe the value; then combine variables into optimistic, base and stress worlds. The higher the terminal value share, the more the model depends on long-run assumptions; a small discount-rate change amplifies the terminal effect. Probability weighting does not dress uncertainty as precision; it writes the ranges and correlations of key drivers explicitly. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Valuation Sensitivity and Scenarios: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Valuation Sensitivity and Scenarios — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Valuation Sensitivity and Scenarios: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Test how much a</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">valuation conclus…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Test how much a</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">valuation</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">conclusion</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">depends on its</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">key assumptions…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Formulas: EV =…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Formulas: EV =</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Σ_{t=1}^{5}</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">FCF_1(1+g)^{t-1}</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">/(1+r)^t +…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Base free cash</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">flow, a five-year…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Base free cash</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">flow, a five-yea</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">r forecast,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">perpetual</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">growth, the…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reading order: test the problem, then the mechanism, then whether the judgment overreaches.</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">If a middle step lacks evidence, later conclusions are hypotheses, not facts.</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Structural illustration, not a new data chart; sample is the article's own argument.</text>
  </svg>
  <figcaption>Figure 2: Valuation Sensitivity and Scenarios — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Valuation Sensitivity and Scenarios: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Valuation Sensitivity and Scenarios: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">parameter ranges have no</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rationale, or a sensitivity</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">table is read as a</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">probability distribution r…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The input is a base-case</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">DCF, credible ranges for</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">its key parameters and a</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">set of defined scenarios.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Valuation Sensitivity and Scenarios — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Valuation Sensitivity and Scenarios: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Valuation Sensitivity and Scenarios: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Test how much a</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">valuation conclusion…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">parameter ranges</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">have no rationale…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The input is a base-case DCF,</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">credible ranges for its key…</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Check</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Define first, then compare; never judge</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">labels only</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Correlation is not causation; a local case is not universal</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Comparison illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Valuation Sensitivity and Scenarios — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-inv-012-title p7-inv-012-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-inv-012-title">Valuation sensitivity to discount rate and growth</title>
    <desc id="p7-inv-012-desc">Four combinations of FCF 200, g 2%–3% and r 8%–10%; teaching assumptions.</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">Value</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">r8% g3%</text>
      <rect x="180.0" y="60" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">4,120</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">r9% g3%</text>
      <rect x="180.0" y="114" width="175.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="363.0" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">3,433</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">r10% g3%</text>
      <rect x="180.0" y="168" width="150.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="338.0" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">2,943</text>
    </g>
    <g>
      <text x="18" y="238" fill="var(--text)" font-size="11.5" font-family="inherit">r9% g2%</text>
      <rect x="180.0" y="222" width="148.5" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="336.5" y="238" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">2,914</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>Figure 5: valuation sensitivity to discount rate and growth. FCF 200, g 2%–3%, r 8%–10%; teaching example, not investment advice.</figcaption>
</figure>



## Exercises

1. **Concept.** Why can the probability-weighted value be lower than the base case?
2. **Calculation.** What is EV when r = 10% and g∞ = 2.5%?
3. **Judgement.** If terminal value falls from 75.6% to 50% of EV, does sensitivity rise or fall?
4. Explain the causal chain between “sensitivity analysis” and “scenario analysis” with the article's framework, and name one observable indicator.
5. In "Valuation Sensitivity and Scenarios": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
7. **Source check.** Return to source [1], Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth, and locate one checkable fact about "sensitivity analysis" used in "Valuation Sensitivity and Scenarios". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
8. **Source check (advanced).** In "Valuation Sensitivity and Scenarios", which claim does registered core source [1] ("Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Cash-Flow Valuation: A Research Process (INV-009). Using the core concepts of "Valuation Sensitivity and Scenarios", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Valuation Sensitivity and Scenarios" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Valuation Sensitivity and Scenarios": INV-012: three-stage chain. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** The downside loss is larger than the upside gain and carries non-zero weight; the base case is only one scenario.

**2.** About CNY 1,592.8 million. Substituting into the same model: the five cash flows are worth about 438.3 and the terminal value about 1,154.5, which is the r = 10% / g∞ = 2.5% cell of the grid, roughly 13.7% below the base 1,844.7.

**3.** It falls; more value comes from near-term cash flow, so r and g∞ matter less.

**8.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth" (https://openstax.org/books/principles-finance-2e/pages/18-5-forecasting-cash-flow-and-assessing-the-value-of-growth, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Cash-Flow Valuation: A Research Process (INV-009). In light of the article's core idea: Test how much a valuation conclusion depends on its key assumptions using sensitivity tables and probability-weighted scenarios; all example numbers are hypothetical. Also state the boundary or counterexample: Test how much a valuation conclusion depends on its key assumptions using sensitivity tables and probability-weighted scenarios; all example numbers are hypothetical. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Test how much a valuation conclusion depends on its key assumptions using sensitivity tables and probability-weighted scenarios; all example numbers are hypothetical.

**11.** Reference answer — Figure 1, "INV-012: three-stage chain". Caption: Figure 1: a three-stage chain in INV-012 — Rebuild the base → Three scenarios → Weight them. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.

</details>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | The section explains that cash-flow forecasts rest on many assumptions and are commonly followed by scenario analysis in which changing one variable flows through the whole forecast, allowing recession and expansion cases to be compared; growth alone does not guarantee higher profit or cash. |
| [2] OpenStax | The section discounts forecast cash flows and a terminal value at the required return, showing that terminal value, growth and the discount rate jointly determine value, and lists the model's limitations. |
| [3] U.S. Securities and Exchange Commission | The guide explains that MD&A presents management's view of results, known trends or uncertainties that could materially affect results, and critical accounting estimates and assumptions whose changes can affect reported numbers. |
| [4] OpenStax | Used to check the public definition or institutional background for “sensitivity analysis” and “scenario analysis”; all worked numbers remain teaching assumptions. |
| [5] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Probability of dying among children ages 5-9 years (per 1,000)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Probability of dying among adolescents ages 10-14 years (per 1,000)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Probability of dying among adolescents ages 15-19 years (per 1,000)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Probability of dying among youth ages 20-24 years (per 1,000)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-012-01"></div>

## Sources

1. OpenStax. “Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth.” <https://openstax.org/books/principles-finance-2e/pages/18-5-forecasting-cash-flow-and-assessing-the-value-of-growth> (accessed 2026-10-30)
2. OpenStax. “Principles of Finance 2e, 11.3 Discounted Cash Flow (DCF) Model.” <https://openstax.org/books/principles-finance-2e/pages/11-3-discounted-cash-flow-dcf-model> (accessed 2026-10-30)
3. U.S. Securities and Exchange Commission. “Investor Bulletin: How to Read a 10-K.” <https://www.sec.gov/files/reada10k.pdf> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
7. World Bank. *Probability of dying among children ages 5-9 years (per 1,000) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.DYN.0509> (accessed 2026-12-19)
8. World Bank. *Probability of dying among adolescents ages 10-14 years (per 1,000) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.DYN.1014> (accessed 2026-12-19)
9. World Bank. *Probability of dying among adolescents ages 15-19 years (per 1,000) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.DYN.1519> (accessed 2026-12-19)
10. World Bank. *Probability of dying among youth ages 20-24 years (per 1,000) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.DYN.2024> (accessed 2026-12-19)
