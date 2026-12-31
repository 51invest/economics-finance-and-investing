---
lang: en
title: Interpreting Backtest Results
slug: interpreting-backtest-results
summary: >-
  Use a hypothetical 60-month backtest to separate statistical significance,
  trading costs, multiple trials and out-of-sample evidence, so a historical fit
  is not mistaken for a future return.
---

## Problem and output

A backtest applies a fixed rule to historical data and reports returns, drawdowns, turnover and statistics. The question is how much of the record comes from the rule, how much from sample selection, cost assumptions and luck, and whether it merits an out-of-sample test rather than being treated as a return promise.

## Inputs and data requirements

Use a point-in-time universe, adjusted prices, dividends, and delisting and suspension records. Register the rule, parameter grid and number of trials before looking at results. Charge costs on traded value and turnover, and match the benchmark by period, currency and exposure. The example is a hypothetical 60-month series of gross monthly returns: mean 0.90%, standard deviation 3.20%, risk-free rate 0.20% per month, one-way cost 0.10% per month, and 20 parameter trials.

## Assumptions

Returns are adjusted; the strategy rebalances monthly; the raw series is gross of costs; only the best of 20 trials is reported; the regime is unchanged; the benchmark has similar exposure. All numbers are teaching assumptions, not a strategy recommendation.

The Sharpe convention follows OpenStax: an average return without risk is meaningless, the Sharpe ratio is the portfolio risk premium divided by the standard deviation of returns, and both Sharpe and Treynor are relative measures that need a benchmark or peer comparison [3].

## Steps

1. Fix the rule, sample, costs and benchmark before computing anything.
2. Test the mean: `t = 0.90/(3.20/√60) = 2.18`.
3. Annualized Sharpe: `(0.90-0.20)/3.20×√12 = 0.76`.
4. Charge 0.10% per month: mean 0.80%, `t = 1.94`.
5. Apply a simple multiple-testing correction for 20 trials: the two-sided 5% threshold is about 3.02, so 2.18 fails.
6. Split the sample: the first 36 months have mean 0.70%, standard deviation 3.00% and t=1.40; the last 24 months have mean 1.20%, standard deviation 3.50% and t=1.68. Neither half is significant.
7. Compare with the benchmark and factor exposures to see whether the return is just market, size or industry beta. If changing the start date changes the conclusion, call the result fragile.

Presenting only the best of 20 trials is the textbook case of backtest overfitting and selection bias: Bailey and López de Prado explain in the Journal of Portfolio Management that a backtest optimizer searches for the parameter set with the best historical record, that reporting only positive results with an uncontrolled number of trials produces overly optimistic performance expectations, and that the Deflated Sharpe Ratio corrects for multiple-testing selection bias and non-normal returns [2].

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-016-chain-title fig-inv-016-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-016-chain-title">INV-016: three-stage chain</title>
    <desc id="fig-inv-016-chain-desc">Fix the rules: Sample, costs and benchmark; Multiple testing: The hurdle after 20 trials; Out of sample: Sub-periods and different starts</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Fix the rules</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Sample, costs and benchmark</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Multiple testing</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">The hurdle after 20 trials</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Out of sample</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Sub-periods and different starts</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-016 — Fix the rules → Multiple testing → Out of sample. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

0.90% a month is 10.8% simple annualized and about 11.35% compounded. After costs, 0.80% a month is about 10.03% compounded. The numbers look respectable, but t=2.18 is unremarkable after 20 trials, falls below 2 after costs, and is lower in both halves. Statistical significance is an in-sample signal-to-noise ratio; economic significance asks whether the return survives fees, capacity and risk; implementability asks about borrow, liquidity and trading constraints. A backtest generates a hypothesis, not proof of future returns: it narrows the candidate list but provides no confidence guarantee.

There is also a methodological reason a backtest can only raise a hypothesis: Bailey et al. report in the Journal of Computational Finance that standard anti-overfitting techniques such as hold-out tend to be unreliable in investment backtesting, and propose combinatorially symmetric cross-validation (CSCV) to estimate the probability of backtest overfitting (PBO) [1].

## Failure conditions

- look-ahead, survivorship or restated data
- changing parameters, breakpoints or the sample after seeing results
- reporting only the best trial and hiding failures
- ignoring costs, market impact, turnover and capacity
- a sample that is too short or spans a regime change
- a mismatched benchmark or exposure
- explaining returns with contemporaneous characteristics

## Verification

Run out-of-sample and walk-forward tests; vary parameters, groupings and weights; charge costs, turnover and capacity limits; compare factor exposures and benchmarks; report every trial, including failures; replicate with an independent data source.

## Reproduction

`t = mean/(sd/√n)`; `annualized Sharpe = (mean - risk-free rate)/sd × √12`; multiple-testing threshold `z = Φ⁻¹(1-0.05/(2×20)) ≈ 3.02`. Example: `2.18 = 0.90/(3.20/√60)`; `0.76 = 0.70/3.20 × 3.464`. Record the data version, universe, rebalancing dates, costs and number of trials.

## Reading checklist

A final check is the cost of the strategy in the real account: spreads, borrow, taxes and capital calls. A backtest that ignores them is a hypothesis about gross returns, not a plan for net returns.


### Decision sheet: backtest, overfitting and multiple testing on one table

This portfolio sheet starts with constraints, not views. For “Interpreting Backtest Results”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “backtest” and “overfitting” are compared. This is a method article: write the inputs, steps and failure conditions in full.

First, the scope of backtest: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between overfitting and multiple testing: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-016: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-016: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of backtest survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-016: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-016: If only one line can survive, keep the rebalancing rule for multiple testing: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-016: This sheet is not a one-off exercise. Whenever a new number appears, return to the backtest or multiple testing cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-016: When archiving the sheet for “Interpreting Backtest Results”, write the backtest and multiple testing headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-016: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Boundary case: Sixty months and twenty parameter sets: how much of the in-sample Sharpe is real?

Monthly excess return has a mean of 0.70% and a standard deviation of 3.20% over 60 months, giving a Sharpe of about 0.70 ÷ 3.20 × √60 = 1.69. After a one-way cost of 0.10%, the mean is 0.60% and the Sharpe about 1.45. If twenty parameter sets were tried, a rough independent-test calculation raises the expected maximum in-sample Sharpe. If out-of-sample data cover only 12 months, the standard error is about 1 ÷ √12 = 0.29, so a 1.45 Sharpe is not stable.

The conclusion reverses when costs are low, capacity is large and out-of-sample results agree: with low turnover and a 0.02% cost, net Sharpe is close to gross; only continued out-of-sample performance makes the strategy investable. The boundary is that a backtest is a historical fit, not future return. Multiple trials, costs and out-of-sample evidence are three separate gates.

All numbers are teaching assumptions, not strategy performance.

A backtest should also report trading frequency, capacity and extreme months. A high Sharpe may come from a few months or from a microcap strategy that cannot absorb capital; without drawdown, turnover and capacity, readers cannot judge replicability. Showing distribution and path together is more informative than one annualised number.

## Related

- Continue with: Factor Crowding, Capacity and Strategy Decay (INV-084).
- Required prerequisite: Economic Interpretation of Factor Strategies (INV-015).
- Related reading: Economic Interpretation of Factor Strategies (INV-015), Diversification and Common Risk (INV-017), Hypothesis Testing and Practical Significance (RES-012), Introduction to Linear Regression (RES-013).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

A backtest first needs the question “how many choices were made inside the sample?” Parameters, universe, entry rules and stop thresholds were all tried, so the final curve is a survivor of multiple testing. Read it through out-of-sample performance, net return after turnover and cost, capacity and drawdown tolerance. If it works only in certain years, identify the market structure of those years rather than treating it as a permanent law. Backtesting generates hypotheses; it does not prove the future. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Interpreting Backtest Results: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Interpreting Backtest Results — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Interpreting Backtest Results: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetica</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">l 60-month…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetic</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">al 60-month</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">backtest to</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">separate statist</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ical significanc…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction: t</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">= mean/(sd/√n)…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction: t</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">= mean/(sd/√n);</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">annualized</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Sharpe = (mean</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">- risk-free…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Use a point-in-ti</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">me universe…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a point-in-t</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ime universe,</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">adjusted prices,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> dividends, and</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">delisting and…</text>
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
  <figcaption>Figure 2: Interpreting Backtest Results — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Interpreting Backtest Results: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Interpreting Backtest Results: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">look-ahead, survivorship or</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">restated data changing</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">parameters, breakpoints or</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the sample after seeing…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A backtest applies a fixed</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rule to historical data and</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reports returns, drawdowns,</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">turnover and statistics.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Interpreting Backtest Results — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Interpreting Backtest Results: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Interpreting Backtest Results: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetical</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">60-month backtest to…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">look-ahead, survivors</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hip or restated data…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A backtest applies a fixed rule</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">to historical data and reports…</text>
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
  <figcaption>Figure 4: Interpreting Backtest Results — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Calculation.** What is the compounded annual return after a 0.10% monthly cost?
2. **Judgement.** Is t=2.18 from 20 trials reliable evidence?
3. **Concept.** How do statistical and economic significance differ?
4. Explain the causal chain between “backtest” and “overfitting” with the article's framework, and name one observable indicator.
5. In "Interpreting Backtest Results": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Misreading repair.** Choose one common misreading about "backtest" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
7. **Source comparison.** Compare source [1], The Probability of Backtest Overfitting, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
8. **Source check (advanced).** In "Interpreting Backtest Results", which claim does registered core source [1] ("The Probability of Backtest Overfitting") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Economic Interpretation of Factor Strategies (INV-015). Using the core concepts of "Interpreting Backtest Results", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Interpreting Backtest Results" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Interpreting Backtest Results": INV-016: three-stage chain. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** 0.80% a month: `1.008^12-1 ≈ 10.03%`.

**2.** No. The simple multiple-testing threshold is about 3.02, and the result is gross of costs and not tested out of sample.

**3.** Significance is in-sample signal-to-noise; economic viability requires surviving costs, capacity and risk.

**8.** Reference answer: source [1] is Journal of Computational Finance; author manuscript hosted by David H. Bailey, "The Probability of Backtest Overfitting" (https://www.davidhbailey.com/dhbpapers/backtest-prob.pdf, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Economic Interpretation of Factor Strategies (INV-015). In light of the article's core idea: Use a hypothetical 60-month backtest to separate statistical significance, trading costs, multiple trials and out-of-sample evidence, so a historical fit is not mistaken for a future return. Also state the boundary or counterexample: Use a hypothetical 60-month backtest to separate statistical significance, trading costs, multiple trials and out-of-sample evidence, so a historical fit is not mistaken for a future return. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Use a hypothetical 60-month backtest to separate statistical significance, trading costs, multiple trials and out-of-sample evidence, so a historical fit is not mistaken for a future return.

**11.** Reference answer — Figure 1, "INV-016: three-stage chain". Caption: Figure 1: a three-stage chain in INV-016 — Fix the rules → Multiple testing → Out of sample. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-016-01"></div>

<div data-photo="PH-INV-016-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Journal of Computational Finance; author manuscript hosted by David H. Bailey | The abstract states that standard anti-overfitting techniques such as hold-out tend to be unreliable in investment backtests and proposes combinatorially symmetric cross-validation to estimate the probability of backtest overfitting (PBO). |
| [2] Journal of Portfolio Management; author manuscript hosted by David H. Bailey | The abstract states that backtest optimizers search parameter combinations that maximize simulated historical performance, producing backtest overfitting, and that selection bias and uncontrolled trials create over-optimistic expectations; the Deflated Sharpe Ratio corrects for multiple-testing selection bias and non-normal returns. |
| [3] OpenStax, Rice University | The section states that an average return is meaningless without risk; the Sharpe ratio is the portfolio risk premium divided by the standard deviation of returns, and the Sharpe and Treynor measures are relative and need a benchmark or peer comparison. |
| [4] OpenStax | Used to check the public definition or institutional background for “backtest” and “overfitting”; all worked numbers remain teaching assumptions. |
| [5] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Learning poverty: Share of Female Children at the End-of-Primary age below minimum reading proficiency adjusted by Out-of-School Children (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Learning poverty: Share of Male Children at the End-of-Primary age below minimum reading proficiency adjusted by Out-of-School Children (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Primary school age children out-of-school (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Female primary school age children out-of-school (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. David H. Bailey, Jonathan M. Borwein, Marcos López de Prado and Qiji Jim Zhu. “The Probability of Backtest Overfitting.” <https://www.davidhbailey.com/dhbpapers/backtest-prob.pdf> (accessed 2026-10-30)
2. David H. Bailey and Marcos López de Prado. “The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.” <https://www.davidhbailey.com/dhbpapers/deflated-sharpe.pdf> (accessed 2026-10-30)
3. Julie Dahlquist and Rainford Knight. “Principles of Finance, 15.4 Applications in Performance Measurement.” OpenStax. <https://openstax.org/books/principles-finance/pages/15-4-applications-in-performance-measurement> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
7. World Bank. *Learning poverty: Share of Female Children at the End-of-Primary age below minimum reading proficiency adjusted by Out-of-School Children (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.LPV.PRIM.FE> (accessed 2026-12-19)
8. World Bank. *Learning poverty: Share of Male Children at the End-of-Primary age below minimum reading proficiency adjusted by Out-of-School Children (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.LPV.PRIM.MA> (accessed 2026-12-19)
9. World Bank. *Primary school age children out-of-school (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.LPV.PRIM.SD> (accessed 2026-12-19)
10. World Bank. *Female primary school age children out-of-school (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.LPV.PRIM.SD.FE> (accessed 2026-12-19)
