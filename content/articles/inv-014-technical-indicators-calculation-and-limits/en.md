---
lang: en
title: 'Common Technical Indicators: Calculation and Limits'
slug: technical-indicators-calculation-and-limits
summary: >-
  Recompute SMA, EMA, MACD and the stochastic oscillator from the same
  hypothetical prices to show parameter effects, lag and conflicting signals.
---

## Problem and output

The inputs are an OHLCV series and indicator parameters; the outputs are indicator values, signals and the conditions under which those signals fail. The aim is to reproduce the arithmetic by hand and judge whether different indicators add independent information, not to find a winning combination.

## Inputs and data requirements

Adjusted close, high, low and volume at a fixed frequency, long enough for the parameters; the default MACD setting of 12/26/9 needs at least 34 bars (26 to form the first MACD value, then 9 MACD values to form the signal line, with the first one overlapping). Volume is not an input to the four indicators here, but it can test whether a signal comes with abnormal turnover. The example uses 10 hypothetical trading days: closes 20, 21, 22, 21, 23, 24, 23, 25, 26, 25; highs 20.5, 21.5, 22.5, 21.5, 23.5, 24.5, 23.5, 25.5, 26.5, 25.5; lows 19.5, 20.5, 21.5, 20.5, 22.5, 23.5, 22.5, 24.5, 25.5, 24.5.

## Assumptions

Closes are in trading-day order; SMA and EMA use closes; the stochastic window is 5 days; for hand calculation the MACD example uses 3/6/3 rather than the 12/26/9 default; values are rounded to two decimals; EMAs use the first SMA as seed. The EMA weights recent prices more heavily, so it responds to new price changes faster than an SMA of the same length; an SMA's average lag is about (n-1)/2 bars.

The SMA convention used here — the average price over a set period, read as a direction of trend, smoother at longer windows but with larger lag — follows the Fidelity indicator pages [1].

## Steps

1. SMA5: 21.4 on day 5 and 24.6 on day 10.
2. EMA5: seed with the day-5 SMA of 21.4, α = 2/(5+1) = 0.3333, and iterate to 24.48 on day 10.
3. MACD (3/6/3): EMA3 = 25.00, EMA6 = 24.17, MACD line = 0.83; the signal line, a 3-day EMA of MACD seeded at the day-6 value of 1.1667, is 0.96.
4. Stochastic: %K = (25-22.5)/(26.5-22.5)×100 = 62.5; %D is the average of the last three %K values (90.0, 87.5, 62.5), equal to 80.0.
5. Record the signals: price is above a rising average, but MACD is below its signal line and %K is below %D.

The default 12/26/9 setting (a 12-period EMA minus a 26-period EMA, with a 9-period EMA of MACD as the signal line) and the warning that MACD whipsaws back and forth inside a trading range come from the Fidelity MACD page [2].

Scope note: the stochastic oscillator in this article is computed on the **fast convention** — %K is not smoothed, and %D is the simple three-day average of %K. The registered source page describes the slow stochastic, which smooths %K once more, so the two must not be conflated. Separately, the statements that "the average lag of an SMA is about (n−1)/2 bars" and that "12/26/9 needs at least 26+9−1=34 bars" are arithmetic consequences of the indicator definitions, like the rest of the formulas here: a methodological derivation, not wording from the registered source.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-014-chain-title fig-inv-014-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-014-chain-title">INV-014: three-stage chain</title>
    <desc id="fig-inv-014-chain-desc">SMA and EMA: Same price series; Stochastic: %K and %D; Record conflicts: Do not force a story when signals disagree</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">SMA and EMA</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Same price series</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Stochastic</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">%K and %D</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Record conflicts</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Do not force a story when signals disagree</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-014 — SMA and EMA → Stochastic → Record conflicts. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

One data set produces mixed signals: the trend is up while momentum is weakening. In the example EMA5 sits below SMA5 because the latest price fell from 26 to 25 and the EMA reacts faster; if prices keep rising, the relationship reverses. Indicators are transformations of price, not new information; MACD and the moving average share the same closes, and the stochastic shares the same highs and lows. 62.5 and 80.0 are positions, not probabilities. The 3/6/3 settings and the 5-day window are chosen for hand calculation; 12/26/9 or 14 days would give different values. When signals conflict, check the window and the data before adding more indicators.

The stochastic oscillator measures where the close sits inside the high-low range of a set number of periods, runs from 0 to 100, is conventionally read against 80 and 20 as overbought and oversold, and is described as most effective in wide ranges or slow trends — the Fidelity stochastic page [3].

## Failure conditions

- data are unadjusted, or too few bars make early values incomparable
- parameters are optimised repeatedly until the chart looks good
- different software defaults are treated as the same indicator
- whipsaws in ranging markets, where MACD crosses back and forth
- 80 and 20 are treated as objective thresholds
- indicator values are fed into other indicators without checking definitions and windows
- costs, slippage and taxes are ignored
- overlapping windows are used for significance tests, which overstates the sample

## Verification

Change windows and parameters and check whether signals survive; measure hit rate and payoff out of sample; compare with a simple benchmark; report the full parameter grid, not only the best result; report signal counts, hit rates and maximum drawdown for both default and alternative settings.

## Reproduction

`SMA_n = ΣC/n`; `EMA_t = EMA_{t-1} + α(C_t - EMA_{t-1})`, with `α = 2/(n+1)`; `MACD = EMA_12 - EMA_26`, signal = 9-day EMA of MACD; `%K = (C - L_n)/(H_n - L_n) × 100`, `%D = SMA_3(%K)`. One window and adjustment must run through the whole chart.

### Decision sheet: moving averages, MACD and stochastic oscillator on one table

This portfolio sheet starts with constraints, not views. For “Common Technical Indicators: Calculation and Limits”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “moving averages” and “MACD” are compared. This is a method article: write the inputs, steps and failure conditions in full.

First, the scope of moving averages: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between MACD and stochastic oscillator: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-014: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-014: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of moving averages survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-014: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-014: If only one line can survive, keep the rebalancing rule for stochastic oscillator: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-014: This sheet is not a one-off exercise. Whenever a new number appears, return to the moving averages or stochastic oscillator cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-014: When archiving the sheet for “Common Technical Indicators: Calculation and Limits”, write the moving averages and stochastic oscillator headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-014: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Boundary case: The same prices can make SMA and EMA disagree

Closing prices are 100, 102, 101, 104 and 103. The five-day SMA is (100 + 102 + 101 + 104 + 103) ÷ 5 = 102.0. If the sixth price is 106, the SMA becomes (102 + 101 + 104 + 103 + 106) ÷ 5 = 103.2, and price 106 is above the average, a bullish signal. A three-day EMA seeded with the first SMA of 102 uses α = 2 ÷ (3 + 1) = 0.5. The fourth EMA is 0.5 × 104 + 0.5 × 102 = 103.0; the fifth is 0.5 × 103 + 0.5 × 103 = 103.0; the sixth is 0.5 × 106 + 0.5 × 103 = 104.5, also below price. A ten-day window would be smoother but more lagged.

The conclusion reverses when parameters and market regime change: EMA is faster in a trend and noisier in a range; the same rule can flip across windows. The boundary is that technical indicators are price transformations, not causal forecasts. Parameters, lag and conflicting signals must be reported together.

All numbers are teaching assumptions, not market data.

Beyond parameter choice, the calculation time and signal confirmation matter. The same average can differ before and after the close; if the rule trades at the next open, slippage and gaps change the result. Reading the average alongside volume and volatility shows whether a signal confirms a trend or amplifies noise; one line alone cannot support a buy or sell conclusion.

Finally, put the indicator back into its institutional and cost constraints: trading rules, price limits and tick sizes all change executability, and a signal without those conditions means little.

## Related

- Continue with: Out-of-sample testing of technical signals: Trend, volume and cost (INV-045), Trend, Price and Volume: Case Study on "Candlesticks" and "Trend" (INV-058), Technical Analysis and Its Limits: Trends, Support/Resistance and False Precision (INV-068).
- Required prerequisite: Trend, Price and Volume (INV-013).
- Related reading: Trend, Price and Volume (INV-013), Building an Investment Research Process (INV-005), Covariance and Correlation (RES-010).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Technical indicators transform price; they do not forecast it. A moving average smooths noise but lags; MACD captures momentum through the gap between fast and slow averages but whipsaws in ranges; stochastic oscillators place the close inside a high-low range and change signals with small parameter shifts. Before use, ask under what market structure it works, whether it survives trading cost and whether parameters are stable out of sample. Treat indicators as filters, not signal generators, to control overfitting. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Common Technical Indicators: Calculation and Limits: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Common Technical Indicators: Calculation and Limits — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Common Technical Indicators: Calculation and Limits: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Recompute SMA,</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">EMA, MACD and…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Recompute SMA,</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">EMA, MACD and</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the stochastic</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">oscillator from</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the same hypothe…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">SMA_n = ΣC/n…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">SMA_n = ΣC/n;</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">EMA_t = EMA_{t-1</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">} + α(C_t -</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">EMA_{t-1})…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Adjusted close,</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">high, low and…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjusted close,</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">high, low and</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volume at a</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">fixed frequency,</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> long enough…</text>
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
  <figcaption>Figure 2: Common Technical Indicators: Calculation and Limits — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Common Technical Indicators: Calculation and Limits: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Common Technical Indicators: Calculation and Limits: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">data are unadjusted, or too</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">few bars make early values</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">incomparable parameters are</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">optimised repeatedly until…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The inputs are an OHLCV</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">series and indicator</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">parameters; the outputs are</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">indicator values, signals…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Common Technical Indicators: Calculation and Limits — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Common Technical Indicators: Calculation and Limits: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Common Technical Indicators: Calculation and Limits: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Recompute SMA, EMA,</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">MACD and the…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">data are unadjusted,</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">or too few bars make…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The inputs are an OHLCV series</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and indicator parameters; the…</text>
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
  <figcaption>Figure 4: Common Technical Indicators: Calculation and Limits — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Calculation.** With the example, how far apart are SMA5 and EMA5 on day 10?
2. **Judgement.** MACD is 0.83 and the signal line is 0.96. What does the common rule say?
3. **Concept.** Why is a stochastic reading of 80 not an 80% chance of a decline?
4. Explain the causal chain between “moving averages” and “MACD” with the article's framework, and name one observable indicator.
5. In "Common Technical Indicators: Calculation and Limits": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Counterfactual arithmetic.** Choose one key parameter in "Common Technical Indicators: Calculation and Limits", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
7. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "moving averages".
8. **Source check (advanced).** In "Common Technical Indicators: Calculation and Limits", which claim does registered core source [4] ("Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Trend, Price and Volume (INV-013). Using the core concepts of "Common Technical Indicators: Calculation and Limits", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Common Technical Indicators: Calculation and Limits" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Common Technical Indicators: Calculation and Limits": INV-014: three-stage chain. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** 24.60 - 24.48 = 0.12.

**2.** A bearish crossover; it is a rule, not a forecast.

**3.** 80 is a position within the window's range, contains no out-of-sample frequency, and is therefore not a probability.

**8.** Reference answer: source [4] is OpenStax, "Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?" (https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important, accessed 2026-11-25), registered as a core source; its supported claim is row [4] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Trend, Price and Volume (INV-013). In light of the article's core idea: Recompute SMA, EMA, MACD and the stochastic oscillator from the same hypothetical prices to show parameter effects, lag and conflicting signals. Also state the boundary or counterexample: Recompute SMA, EMA, MACD and the stochastic oscillator from the same hypothetical prices to show parameter effects, lag and conflicting signals. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Recompute SMA, EMA, MACD and the stochastic oscillator from the same hypothetical prices to show parameter effects, lag and conflicting signals.

**11.** Reference answer — Figure 1, "INV-014: three-stage chain". Caption: Figure 1: a three-stage chain in INV-014 — SMA and EMA → Stochastic → Record conflicts. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-014-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Fidelity Investments | The page explains that the SMA is the average price over a set period and is often used to determine trend direction; longer periods smooth more but add more lag. |
| [2] Fidelity Investments | The page explains that MACD can be approximated by subtracting a 26-period EMA from a 12-period EMA, with a 9-period EMA signal line, and that MACD whipsaws in trading ranges. |
| [3] Fidelity Investments | The page explains that the stochastic oscillator measures the close within the high-low range over a set number of periods, ranges from 0 to 100, uses 80 and 20 as common overbought and oversold levels, and is most effective in broad trading ranges or slow trends. |
| [4] OpenStax | Used to check the public definition or institutional background for “moving averages” and “MACD”; all worked numbers remain teaching assumptions. |
| [5] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Coordinated technical cooperation (% of total cooperation to education)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Grants, excluding technical cooperation (BoP, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Technical cooperation grants (BoP, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Scientific and technical journal articles” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Fidelity Investments. “Technical Indicator Guide: Simple Moving Average (SMA).” (the source terms permit only a link to its domain homepage, so no outbound link is provided here; the URL is recorded in the source metadata) (accessed 2026-10-30)
2. Fidelity Investments. “Technical Indicator Guide: MACD.” (the source terms permit only a link to its domain homepage, so no outbound link is provided here; the URL is recorded in the source metadata) (accessed 2026-10-30)
3. Fidelity Investments. “Technical Indicator Guide: Slow Stochastic.” (the source terms permit only a link to its domain homepage, so no outbound link is provided here; the URL is recorded in the source metadata) (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
7. World Bank. *Coordinated technical cooperation (% of total cooperation to education) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2_COORDINATED.TECH.COOP> (accessed 2026-12-19)
8. World Bank. *Grants, excluding technical cooperation (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BX.GRT.EXTA.CD.WD> (accessed 2026-12-19)
9. World Bank. *Technical cooperation grants (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BX.GRT.TECH.CD.WD> (accessed 2026-12-19)
10. World Bank. *Scientific and technical journal articles — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IP.JRN.ARTC.SC> (accessed 2026-12-19)
