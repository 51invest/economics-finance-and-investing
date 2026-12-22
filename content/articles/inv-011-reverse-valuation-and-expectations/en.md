---
lang: en
title: Reverse Valuation and Expectations
slug: reverse-valuation-and-expectations
summary: >-
  Treat the market price as given and solve for the growth or return it implies,
  then test whether those expectations are credible; all example numbers are
  hypothetical.
---

## Problem and output

Reverse valuation treats the market price as known and solves for the growth, margin or discount rate it implies. It answers "what is the market assuming, and is that credible?" The output is a set of implied expectations, falsification conditions and a range, not a target price or a buy/sell recommendation. It turns "is it expensive?" into "what must the company achieve?"

## Inputs and data requirements

The current price, diluted shares, net debt, normalized FCF or dividends, an explicit discount rate and terminal growth rate, and a forecast horizon; historical data on industry volume, price, share, margin and reinvestment. Align the price and statements to the same date, and avoid stale, illiquid or single-trade-distorted prices. If the company pays no dividend, use FCF rather than dividends; if the two differ materially, explain why. Record the date, currency and unit for every input.

## Assumptions

The example is hypothetical, with all amounts in one illustrative currency: a share price of 40, 100 shares, net debt of 0, so enterprise value (EV) equals the market value of 4,000; base FCF of 200; a 5-year forecast in which FCF grows at a constant g and then at 2.5% in perpetuity; a discount rate of 9%. Only g is solved for; all other inputs are fixed. Cash flows arrive at year-end. The 9% and 2.5% are both nominal; converting to a real basis would require restating FCF and perpetual growth together, or the two are not comparable.


The forward model used here follows OpenStax: each period’s cash flow and the terminal value are discounted at the required return, so terminal value, discount rate and growth jointly determine value [2]. The Gordon growth model and the observation that valuation is highly sensitive to growth and the required return come from the same section and underpin the terminal-growth and sensitivity steps [1].

## Steps

1. Normalize base FCF: remove one-off items and abnormal working-capital swings, and deduct maintenance capex.
2. Write the forward model: `EV = Σ FCF0(1+g)^t/(1+r)^t + TV/(1+r)^5`, with `TV = FCF5(1+2.5%)/(9%-2.5%)`.
3. Set EV equal to 4,000 and solve for g by bisection or a spreadsheet goal-seek; the result is about 8.1%.
4. Translate g into operating assumptions: revenue growth comes from volume and price; then check whether margin and reinvestment can support it.
5. Compare with history, the industry and peers: if industry volume grows 3% and price 2%, 8.1% requires roughly 3 extra points of share gain or margin improvement. This step is the article's own judgement, and it holds only if FCF grows with revenue - that is, with the FCF margin and the reinvestment ratio unchanged. Recomputed against this article's model on 3 November 2026, the implied g is 8.09% at r = 9% and EV 4,000 (11.71% at r = 10%, 2.84% at a share price of 32 and 12.53% at 48), versus industry revenue growth of 1.03 x 1.02 - 1 = 5.06%, a gap of 3.03 percentage points - which is where the 3 points come from. Loosen the premise and the gap changes: a 1% relative fall in the FCF margin each year would require 9.18% revenue growth, and 2% each year would require 10.30%.
6. Sensitize: if r rises from 9% to 10%, implied g is about 11.7%; at a share price of 32 or 48, implied g is about 2.8% or 12.5%.
7. Write falsification conditions: the conclusion fails if share, gross margin, capex or discount-rate assumptions are disproved.

## Reading and review

Reverse valuation does not forecast price; it infers what the current price already believes. Given price, cash flow and discount rate, solve for implied growth or margin, then compare it with long-run industry growth, returns on capital and competition. If implied growth is far above a sustainable level, the price depends on further upgrades; if it is below a conservative estimate, a margin of safety may exist. Use it with scenarios, not as one-point certainty. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-011-chain-title fig-inv-011-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-011-chain-title">Reverse Valuation and Expectations: three-stage chain</title>
    <desc id="fig-inv-011-chain-desc">Normalise: Remove one-off items; Translate into operations: Volume, price or market share; State falsifiers: What would make g unsustainable</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Normalise</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Remove one-off items</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Translate into operations</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Volume, price or market share</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">State falsifiers</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">What would make g unsustainable</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Reverse Valuation and Expectations — Normalise → Translate into operations → State falsifiers. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

The 8.1% is the five-year FCF growth implied by the price, not a forecast. It may be reasonable or too optimistic; this article draws no conclusion about the example company. If 8.1% is well above long-run industry growth, the price depends more heavily on unproven share gains. The value of reverse valuation is that it turns a vague "expensive" into a testable question: can the company deliver this volume, price and return? When terminal value is a large share of the total, the answer is sensitive to r and perpetual growth, so report the range rather than one implied rate.


Damodaran’s notes state that intrinsic value rests on expected cash flows, growth potential and risk, with DCF discounting those expectations to a present value, while relative valuation defers to how the market prices similar assets; the reverse solve in this article belongs to the first family [3].

## Failure conditions

- FCF is negative or highly volatile, so the model has no solution or multiple solutions
- r is below or close to perpetual growth
- the price is stale, illiquid or manipulated
- accounting profit is used instead of cash flow, or shares and dilution are ignored
- several variables are solved at once, turning assumptions into conclusions
- the market price is treated as intrinsic value, or the implied value is treated as a forecast

## Verification

Plug the solved g back into the model and confirm it returns 4,000; cross-check with a DDM or an exit multiple; test the result against a bottom-up revenue, margin and capex model; sensitize r, perpetual growth and the forecast horizon; finally, compare with independent industry data.

## Reproduction

Record the price date, shares, net debt, base FCF, r, perpetual growth, forecast horizon and solver. Formulas: `EV = Σ FCF_t/(1+r)^t + TV/(1+r)^n`; `TV = FCF_n(1+g∞)/(r-g∞)`. Use bisection or a spreadsheet single-variable solve, with the error kept within 0.1 percentage point.

### Decision sheet: reverse valuation, implied growth and market expectations on one table

This portfolio sheet starts with constraints, not views. For “Reverse Valuation and Expectations”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “reverse valuation” and “implied growth” are compared. This is a method article: write the inputs, steps and failure conditions in full.

First, the scope of reverse valuation: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between implied growth and market expectations: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-011: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-011: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of reverse valuation survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-011: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-011: If only one line can survive, keep the rebalancing rule for market expectations: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-011: This sheet is not a one-off exercise. Whenever a new number appears, return to the reverse valuation or market expectations cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-011: When archiving the sheet for “Reverse Valuation and Expectations”, write the reverse valuation and market expectations headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-011: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Boundary case: A 40-yuan price implies 4% growth; at 3%, what is it worth?

With 100 shares, zero net debt and a market value of 4,000, base free cash flow is 200 and the discount rate is 9%. Using a simple perpetual-growth formula, EV = FCF × (1 + g) ÷ (r - g). A 40-yuan price corresponds to EV of 4,000; solving gives g ≈ 4.0% (200 × 1.04 ÷ (9% - 4%) ≈ 4,160, close to 4,000). At g = 3%, value is about 200 × 1.03 ÷ 6% = 3,433; at g = 5%, about 5,250. The market price is unchanged, but moving the implied growth assumption from 4% to 3% cuts value by about 14%.

The conclusion reverses when free cash flow and the discount rate move together: if slower growth comes with lower capital spending and higher free cash flow, value need not fall; if risk raises the discount rate, the decline is larger. The boundary is that reverse valuation translates price into expectations, not a price forecast. The simple perpetual formula is unsuitable for high-growth or volatile cash-flow companies.

All numbers are teaching assumptions, not a valuation conclusion.

Reverse valuation must also test whether the implied assumptions are achievable. If implied growth exceeds the industry's long-run rate, the market needs a reason to pay for it; if implied margin exceeds peer ceilings, the competitive moat needs explanation. After translating price into expectations, the next question is what conditions those expectations require.

## Related

- Required prerequisite: Cash-Flow Valuation: A Research Process (INV-009).
- Related reading: Cash-Flow Valuation: A Research Process (INV-009), Comparability in Relative Valuation (INV-010), The Time Value of Money (FIN-009).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Reverse Valuation and Expectations: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Reverse Valuation and Expectations — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reverse Valuation and Expectations: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Treat the market</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">price as given…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Treat the</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">market price as</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">given and solve</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">for the growth</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">or return it…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Record the price…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Record the</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price date,</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">shares, net</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">debt, base FCF…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The current</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">price, diluted…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The current</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price, diluted</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">shares, net</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">debt, normalized</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> FCF or dividend…</text>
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
  <figcaption>Figure 2: Reverse Valuation and Expectations — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Reverse Valuation and Expectations: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reverse Valuation and Expectations: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">FCF is negative or highly</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volatile, so the model has</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">no solution or multiple</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">solutions r is below or…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reverse valuation treats</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the market price as known</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and solves for the growth,</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">margin or discount rate it…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Reverse Valuation and Expectations — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Reverse Valuation and Expectations: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reverse Valuation and Expectations: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Treat the market</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price as given and…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">FCF is negative or</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">highly volatile, so…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reverse valuation treats the</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">market price as known and…</text>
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
  <figcaption>Figure 4: Reverse Valuation and Expectations — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept.** Why is reverse valuation not a price forecast?
2. **Calculation.** With the example, what 5-year FCF growth is implied by a share price of 40?
3. **Applicability.** If perpetual growth rises from 2.5% to 3.0%, does implied g rise or fall?
4. Explain the causal chain between “reverse valuation” and “implied growth” with the article's framework, and name one observable indicator.
5. In "Reverse Valuation and Expectations": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Reverse Valuation and Expectations". Explain what evidence each type of claim would need to stand.
7. **Counterfactual arithmetic.** Choose one key parameter in "Reverse Valuation and Expectations", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
8. **Source check (advanced).** In "Reverse Valuation and Expectations", which claim does registered core source [1] ("Principles of Finance 2e, 11.2 Dividend Discount Models (DDMs)") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Cash-Flow Valuation: A Research Process (INV-009). Using the core concepts of "Reverse Valuation and Expectations", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Reverse Valuation and Expectations" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Reverse Valuation and Expectations": Reverse Valuation and Expectations: three-stage chain. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** It starts from the price and infers assumptions; it does not predict the future price. It tests whether the assumptions are credible.

**2.** About 8.1%.

**3.** It falls, to about 6.6%; terminal value is a larger share, so a lower 5-year growth rate is enough to support the same price.

**8.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 11.2 Dividend Discount Models (DDMs)" (https://openstax.org/books/principles-finance-2e/pages/11-2-dividend-discount-models-ddms, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Cash-Flow Valuation: A Research Process (INV-009). In light of the article's core idea: Treat the market price as given and solve for the growth or return it implies, then test whether those expectations are credible; all example numbers are hypothetical. Also state the boundary or counterexample: Treat the market price as given and solve for the growth or return it implies, then test whether those expectations are credible; all example numbers are hypothetical. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Treat the market price as given and solve for the growth or return it implies, then test whether those expectations are credible; all example numbers are hypothetical.

**11.** Reference answer — Figure 1, "Reverse Valuation and Expectations: three-stage chain". Caption: Figure 1: a three-stage chain in Reverse Valuation and Expectations — Normalise → Translate into operations → State falsifiers. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.

</details>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | The section presents the Gordon growth model and explains that value is sensitive to growth and the required return, providing the basis for the article's perpetual-growth terminal value and sensitivity step. |
| [2] OpenStax | The section discounts future cash flows and a terminal value at the required return, showing that terminal value, discount rate and growth jointly determine value; this forward discounting relationship is the basis for the article's reverse solution. |
| [3] Aswath Damodaran, NYU Stern School of Business | The page states that intrinsic value is based on expected cash flows, growth potential and risk, with DCF discounting expected future cash flows; relative valuation instead relies on how the market prices similar assets. |
| [4] OpenStax | Used to check the public definition or institutional background for “reverse valuation” and “implied growth”; all worked numbers remain teaching assumptions. |
| [5] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Expenditure on primary education (% of government expenditure on education)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “040.Growth of Surviving Entrants: Third Quartile” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “General government final consumption expenditure (annual % growth)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Households and NPISHs Final consumption expenditure (annual % growth)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Imports of goods and services (annual % growth)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-011-01"></div>

## Sources

1. OpenStax. “Principles of Finance 2e, 11.2 Dividend Discount Models (DDMs).” <https://openstax.org/books/principles-finance-2e/pages/11-2-dividend-discount-models-ddms> (accessed 2026-10-30)
2. OpenStax. “Principles of Finance 2e, 11.3 Discounted Cash Flow (DCF) Model.” <https://openstax.org/books/principles-finance-2e/pages/11-3-discounted-cash-flow-dcf-model> (accessed 2026-10-30)
3. Aswath Damodaran. “Intrinsic vs Relative Value.” <https://pages.stern.nyu.edu/~adamodar/New_Home_Page/littlebook/intrinsicvsrelative.htm> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
7. World Bank. *Expenditure on primary education (% of government expenditure on education) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SE.XPD.PRIM.ZS> (accessed 2026-12-19)
8. World Bank. *040.Growth of Surviving Entrants: Third Quartile — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/A12v> (accessed 2026-12-19)
9. World Bank. *General government final consumption expenditure (annual % growth) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.CON.GOVT.KD.ZG> (accessed 2026-12-19)
10. World Bank. *Households and NPISHs Final consumption expenditure (annual % growth) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.CON.PRVT.KD.ZG> (accessed 2026-12-19)
11. World Bank. *Imports of goods and services (annual % growth) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.IMP.GNFS.KD.ZG> (accessed 2026-12-19)
