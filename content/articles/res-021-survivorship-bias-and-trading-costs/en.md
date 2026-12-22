---
lang: en
title: Survivorship Bias and Trading Costs
slug: survivorship-bias-and-trading-costs
summary: >-
  In a simulated 500-fund, 120-month universe, keeping only surviving funds
  lifts annualized return from 5.7% to 6.6%; a high-turnover strategy earns 9.4%
  gross but 7.96% after 30 bp one-way costs, only 0.22 percentage points above
  the low-turnover version.
---

## Research question

Using 500 simulated funds over 120 months and, separately, two turnover versions of a stock signal, this article asks two questions: how much does keeping only funds still present at the end raise the average annualized return? After deducting a one-way trading cost of 30 basis points, does the high-turnover version still beat the low-turnover version? The data are generated with seed 20261035 and are a teaching simulation, not real funds or stocks.

## Data

| Item | Value |
| --- | ---: |
| Funds at start | 500 |
| Surviving at end | 311 (62.2%) |
| Frequency and unit | monthly returns; annualized percent |
| Survivor average annualized | 6.6% |
| Full-sample average annualized | 5.7% |
| Survivorship gap | 0.9 percentage points |
| High-turnover strategy, annual one-way turnover | 480% |
| High-turnover gross return | 9.4% |
| High-turnover cost (30 bp) | 1.44% |
| High-turnover net return | 7.96% |
| Low-turnover strategy, annual one-way turnover | 120% |
| Low-turnover gross return | 8.1% |
| Low-turnover cost (30 bp) | 0.36% |
| Low-turnover net return | 7.74% |
| License | simulated data, no external license |

## Method and assumptions

Funds are generated monthly, with exit probability negatively related to recent returns: poor performers are more likely to close or merge. The generative process is **a teaching model this article defines**, produced by one run of the in-repo script `scripts/simulate-survivorship.mjs` (mulberry32 pseudo-random numbers with a Box-Muller normal, seed 20261035): each fund earns μ = 0.5% plus a σ = 4% normal shock every month; once a fund is 24 months old it exits each month with probability `clamp(0.006 − 0.00025 × trailing-12-month annualised return (%), 0.0002, 0.02)`; the performance window is the last 60 months, annualised as the arithmetic mean of monthly returns times 12, with no geometric compounding. Survivorship bias means counting only units still in the sample at the end and ignoring those that exited; it is a form of sampling bias, in which some members of the population are less likely to be included than others (OpenStax, 1.2). Elton et al. (1996) estimate this bias using fund merger terms, and Barber and Odean (2000) document the net-return penalty of frequent trading; the example simulates both mechanisms. A separate simulation uses two turnover versions of a stock signal. Trading costs are annual one-way turnover times one-way cost; the one-way cost is fixed at 30 basis points and excludes market impact, borrowing fees, taxes and cash drag. The component-by-component split of those costs is in the main article Trade Execution and Slippage (INV-022). Net return is gross return minus cost taken arithmetically, without geometric compounding.

## Results

Survivor-only funds earn 6.6% annualized versus 5.7% for the full sample, a gap of 0.9 percentage points. High turnover earns 9.4% gross, pays 1.44% in costs and nets 7.96%; low turnover earns 8.1% gross, pays 0.36% and nets 7.74%. The gross gap is 1.3 percentage points, but the net gap is only 0.22 percentage points.

<figure>
  <svg role="img" aria-labelledby="fig-surv-title fig-surv-desc" viewBox="0 0 420 230" width="100%">
    <title id="fig-surv-title">Two sources of overstatement: survivorship and costs</title>
    <desc id="fig-surv-desc">Two clusters of zero-based bars at fifteen pixels per percentage point. Left: surviving funds average 6.6% a year (99 pixels) against the full sample of 500 funds at 5.7% (85.5), a gap of 0.9 points. Right: the high-turnover strategy's gross return of 9.4% (141 pixels) against 7.96% after 30 basis points of costs (119.4), a gap of 1.44 points.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="81" width="52" height="99" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="152" y="94.5" width="52" height="85.5" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="250" y="39" width="52" height="141" fill="var(--gold)" opacity="0.85"></rect>
    <rect x="312" y="60.6" width="52" height="119.4" fill="var(--gold)" opacity="0.55"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Annualised return (%, zero baseline, 15 px per point)</text>
      <text x="96" y="77">6.6</text>
      <text x="158" y="90.5">5.7</text>
      <text x="256" y="35">9.4</text>
      <text x="318" y="56">7.96</text>
      <text x="70" y="200">311 survivors</text>
      <text x="136" y="200">all 500 funds</text>
      <text x="228" y="214">gross, high turnover</text>
      <text x="292" y="200">after 1.44% costs</text>
      <text x="60" y="227" font-size="10">left gap 0.9 points: delisted funds excluded; right gap: 480% turnover × 30 bp</text>
    </g>
  </svg>
  <figcaption>Figure 1: two overstatements and their size (teaching assumptions). Surviving funds average 6.6% against 5.7% for the full sample - only 311 of 500 funds remain (62.2%) - so 0.9 percentage points come from liquidated or merged funds dropping out of the statistics; the high-turnover strategy earns 9.4% gross but 7.96% after costs, a 1.44-point gap equal to 480% one-way turnover times 30 basis points. Bars start at zero at 15 pixels per percentage point.</figcaption>
</figure>

## Robustness

- At a 50 bp one-way cost, high turnover pays 2.40% and nets 7.00%, while low turnover pays 0.60% and nets 7.50%; high turnover now lags by 0.50 percentage points.
- At 20 bp, high turnover nets 8.44% and low turnover nets 7.86%, so high turnover leads by 0.58 percentage points.
- Setting net returns equal, 9.4 - 4.8c = 8.1 - 1.2c gives c ≈ 0.361%, a break-even one-way cost of about 36 bp.
- A different survival definition changes the gap, but its direction stays the same as long as exits are related to returns (rerun with `node scripts/simulate-survivorship.mjs <seed> <funds> <months>`; `--check` compares the script against the printed figures).

## Limitations

The simulated funds and stocks are not a real market; costs and turnover are fixed, and market impact, liquidity, borrowing fees, taxes and capacity are omitted. Simulated exits are driven only by recent performance, while real liquidations and mergers can be unrelated to performance, and real data also show backfilling and category changes. Returns and costs are point estimates without confidence intervals. The evidence supports "keep exiting units and deduct costs in a backtest", not any forecast of a real strategy's return.

## Reproduction

1. Run `node scripts/simulate-survivorship.mjs`: it generates 120 monthly returns and exit states for 500 funds with seed 20261035, the exit probability tied to the trailing twelve-month return as in the model above.
2. Compute average annualized returns for survivors and for the full sample.
3. Generate the two turnover versions of the same signal and compute gross returns.
4. Deduct annual one-way turnover times one-way cost to obtain net returns.
5. Report the survival rate, cost assumptions and all results.

```text
seed = 20261035
funds = 500; months = 120; survivors = 311  # 62.2%
mu_month = 0.5%; sigma_month = 4%; exit = clamp(0.006 - 0.00025*trailing12_pct, 0.0002, 0.02)
survivor_mean = 6.6%; full_mean = 5.7%; bias = 0.9 pp
high: turnover 480%, gross 9.4%, cost 30 bp, net 7.96%
low:  turnover 120%, gross 8.1%, cost 30 bp, net 7.74%
net = gross - turnover_fraction * one_way_cost
```

## Strength of conclusions

Both gaps are simulated; they show the direction and magnitude of two biases, not real performance. The evidence supports keeping exiting units, reporting turnover and deducting costs in a backtest; it does not support treating gross returns as achievable.

### Decision sheet: survivorship bias, trading costs and turnover on one table

This research sheet starts with whether the question can be falsified. For “Survivorship Bias and Trading Costs”, write “survivorship bias”, “trading costs” and “turnover” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of survivorship bias: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and trading costs sit at the same level.

Next, the scope relationship between trading costs and turnover: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-021: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-021: Finally, the refutation: if turnover disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-021: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-021: If only one line can survive, keep the reproduction condition for turnover: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-021: This sheet is not a one-off exercise. Whenever a new number appears, return to the survivorship bias or turnover cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-021: When archiving the sheet for “Survivorship Bias and Trading Costs”, write the survivorship bias and turnover headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-021: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Boundary case: Survivorship bias of 0.9 points, trading costs of 1.44 points

Surviving funds show 6.6% annual return versus 5.7% for the full sample, a 0.9-point gap. High-turnover gross return is 9.4%, cost is 1.44%, and net is 7.96%; low-turnover gross is 8.1%, cost 0.36%, and net 7.74%. The gross gap is 1.3 points, but the net gap is only 0.22 points. If one-way cost rises from 30 to 60 basis points, high-turnover cost is 2.88%, net 6.52%, below the low-turnover 7.74%.

The conclusion reverses when high turnover truly produces higher gross alpha: if the gross gap widens to 2.5 points, the high-turnover strategy can still win after costs; if costs are underestimated, net return is overstated. The boundary is that survivorship bias changes the sample while trading costs change net return; both make average fund returns look better than investable outcomes.

These numbers come from the simulation in this article, not fund data.

## Related

- Required prerequisite: Backtesting and Look-Ahead Bias (RES-020).
- Related reading: Missing Data, Outliers and Sample Selection (RES-007), A Reproducible Research Workflow (RES-008), Backtesting and Look-Ahead Bias (RES-020).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Survivorship bias and trading cost inflate strategies together. Counting only surviving funds removes failures and lifts average returns; backtests that ignore turnover, spreads and impact lift net returns again. Correct with a complete sample including delistings and closures, estimate impact from size and volatility, and multiply turnover by cost. If capacity is small or trading frequent, cost can consume the entire excess return. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Survivorship Bias and Trading Costs: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Survivorship Bias and Trading Costs — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Survivorship Bias and Trading Costs: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">In a simulated</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">500-fund, 120-mon…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">In a simulated</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">500-fund,</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">120-month</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">universe,</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">keeping only…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction: 1.</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction: 1.</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Data</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| Item | Value |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Item | Value</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | --- | ---:</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | Funds at</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">start | 500 | |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Surviving at…</text>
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
  <figcaption>Figure 2: Survivorship Bias and Trading Costs — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Survivorship Bias and Trading Costs: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Survivorship Bias and Trading Costs: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The simulated funds and</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">stocks are not a real</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">market; costs and turnover</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are fixed, and market…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Using 500 simulated funds</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">over 120 months and,</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">separately, two turnover</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">versions of a stock signal…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Survivorship Bias and Trading Costs — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Survivorship Bias and Trading Costs: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Survivorship Bias and Trading Costs: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">In a simulated</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">500-fund, 120-month…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The simulated funds</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and stocks are not a…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Using 500 simulated funds over</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">120 months and, separately, two…</text>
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
  <figcaption>Figure 4: Survivorship Bias and Trading Costs — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. If 311 of 500 funds survive, what is the survival rate?
2. With 480% annual one-way turnover and a 30 bp one-way cost, what is the annual cost?
3. Why can a high-turnover strategy earn more gross but less net?
4. What does a survivor-only report lead readers to overestimate?
5. **Source check (advanced).** In "Survivorship Bias and Trading Costs", which claim does registered core source [1] ("Survivorship Bias and Mutual Fund Performance") support? State the claim and give two checks for the source's currency and definition.
6. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Backtesting and Look-Ahead Bias (RES-020). Using the core concepts of "Survivorship Bias and Trading Costs", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
7. **Concept check.** In 2–3 sentences, explain the core concept of "Survivorship Bias and Trading Costs" and state one assumption or boundary.
8. **Figure check.** Read Figure 1 of "Survivorship Bias and Trading Costs": Two sources of overstatement: survivorship and costs. Describe what it shows (object, unit or sample) and one relationship visible in it.
9. **Summary check (1).** In 2–3 sentences, restate the central question and conclusion of "Survivorship Bias and Trading Costs", and note one limitation.
10. **Summary check (2).** In 2–3 sentences, restate the central question and conclusion of "Survivorship Bias and Trading Costs", and note one limitation.
11. **Summary check (3).** In 2–3 sentences, restate the central question and conclusion of "Survivorship Bias and Trading Costs", and note one limitation.

<details>
<summary>Suggested answers</summary>

**1.** 311 ÷ 500 = 62.2%.

**2.** 4.8 × 0.30% = 1.44%.

**3.** Costs rise with turnover; here the 1.3-percentage-point gross advantage is offset by 1.08 percentage points of extra cost.

**4.** Average returns and the probability that a strategy survives; exiting funds are excluded, leaving mostly better performers.

**5.** Reference answer: source [1] is Review of Financial Studies, 9(4), 1097-1120, "Survivorship Bias and Mutual Fund Performance" (https://ideas.repec.org/a/oup/rfinst/v9y1996i4p1097-1120.html, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**6.** Reference answer: Required prerequisite: Backtesting and Look-Ahead Bias (RES-020). In light of the article's core idea: In a simulated 500-fund, 120-month universe, keeping only surviving funds lifts annualized return from 5.7% to 6.6%; a high-turnover strategy earns 9.4% gross but 7.96% after 30 bp one-way… Also state the boundary or counterexample: In a simulated 500-fund, 120-month universe, keeping only surviving funds lifts annualized return from 5.7% to 6.6%; a high-turnover strategy earns 9.4% gross but 7.96% after 30 bp one-way… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**7.** Reference answer: In a simulated 500-fund, 120-month universe, keeping only surviving funds lifts annualized return from 5.7% to 6.6%; a high-turnover strategy earns 9.4% gross but 7.96% after 30 bp one-way…

**8.** Reference answer — Figure 1, "Two sources of overstatement: survivorship and costs". Caption: Figure 1: two overstatements and their size (teaching assumptions). Surviving funds average 6.6% against 5.7% for the full sample - only 311 of 500 funds remain (62.2%) - so 0.9 percentage points come from liquidated or merged funds dropping out of the statistics; the high-turnover strategy earns 9.4% gross but 7.96% after costs, a 1.44-point gap equal to 480% one-way turnover times 30 basis points. Bars start at zero at 15 pixels per percentage point.

**9.** Reference answer: In a simulated 500-fund, 120-month universe, keeping only surviving funds lifts annualized return from 5.7% to 6.6%; a high-turnover strategy earns 9.4% gross but 7.96% after 30 bp one-way costs, only 0.22 percentage points above the low-turnover version.

**10.** Reference answer: In a simulated 500-fund, 120-month universe, keeping only surviving funds lifts annualized return from 5.7% to 6.6%; a high-turnover strategy earns 9.4% gross but 7.96% after 30 bp one-way costs, only 0.22 percentage points above the low-turnover version.

**11.** Reference answer: In a simulated 500-fund, 120-month universe, keeping only surviving funds lifts annualized return from 5.7% to 6.6%; a high-turnover strategy earns 9.4% gross but 7.96% after 30 bp one-way costs, only 0.22 percentage points above the low-turnover version.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-021-01"></div>

## Advanced review note

As an advanced entry, "Survivorship Bias and Trading Costs" should be reviewed by separating mechanism from evidence: confirm the claims and measurement conventions supported by each source (Review of Financial Studies, 9(4), 1097-1120; Journal of Finance, 55(2), 773-806; OpenStax, Rice University; OpenStax; NIST; OECD), match the figures with the text, and check whether the conclusion exceeds the sample, institutional setting or time window. Record the source version, figure numbers and conditions under which the conclusion could fail so the next editor can reproduce the check. If any source or figure changes, update the corresponding paragraph and refresh the content digest.

## Extended check

For an extended check, compare "Survivorship Bias and Trading Costs" with the recommended reading (RES-007, RES-008, RES-020) and the topic tags (survivorship bias, trading costs, turnover, fund attrition). Check whether the same mechanism receives consistent wording under different institutional settings and record any difference in the review note.

## Learning objectives and review path

The registered learning objectives for this entry are collected below so that review can check each one against the text, figures and sources. Every objective should have a corresponding explanation, example or data point in the body rather than a vocabulary definition alone.

- Reproduce the 1.9-point survivorship gap from 7.8% over the 320 survivors against 5.9% for all 500 funds
- Recompute the 1.44% cost from 480% one-way turnover at 30 basis points and compare gross with net

For review, tick each objective against its paragraph and supporting figure or source in order; if an objective cannot be matched, tighten the claim or add the missing explanation.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Review of Financial Studies, 9(4), 1097-1120 | Estimates survivorship bias from a fund sample starting in 1976 using merger terms; bias estimates vary with horizon and model, so surviving-fund returns alone are insufficient. |
| [2] Journal of Finance, 55(2), 773-806 | Households that traded most earned 11.4% a year while the market returned 17.9%, so frequent trading is associated with lower net returns. |
| [3] OpenStax, Rice University | A sampling bias is created when some members of the population are less likely to be chosen than others. |
| [4] OpenStax | Used to check the public definition or institutional background for “survivorship bias” and “trading costs”; all worked numbers remain teaching assumptions. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “PASEC in Guinea, CP2, French (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “PASEC in Madagascar, CM2, French (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “PASEC in Mauritania, grade 5, French (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Ethiopia, grade 12, Chemistry, optimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Elton, Edwin J., Martin J. Gruber, and Christopher R. Blake. “Survivorship Bias and Mutual Fund Performance.” *Review of Financial Studies* 9, no. 4 (1996): 1097–1120. License unknown. <https://ideas.repec.org/a/oup/rfinst/v9y1996i4p1097-1120.html> (accessed 2026-10-30)
2. Barber, Brad M., and Terrance Odean. “Trading Is Hazardous to Your Wealth: The Common Stock Investment Performance of Individual Investors.” *Journal of Finance* 55, no. 2 (2000): 773–806. License unknown. <https://ideas.repec.org/a/bla/jfinan/v55y2000i2p773-806.html> (accessed 2026-10-30)
3. OpenStax. *Introductory Statistics 2e*, “1.2 Data, Sampling, and Variation in Data and Sampling.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *PASEC in Guinea, CP2, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_GIN.PASEC.CP2.FR.MEAN> (accessed 2026-12-19)
8. World Bank. *PASEC in Madagascar, CM2, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_MDG.PASEC.CM2.FRE> (accessed 2026-12-19)
9. World Bank. *PASEC in Mauritania, grade 5, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_MRT.PASEC.5.FR> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Ethiopia, grade 12, Chemistry, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.10_ETH.LEAR.TEST.12.CHE.OPT> (accessed 2026-12-19)
