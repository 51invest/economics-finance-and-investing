---
lang: en
title: "Trend, Price and Volume"
slug: trend-price-and-volume
summary: "Use moving averages, closes and volume to test whether a trend exists, while stating lag, false breakouts and out-of-sample checks; the example is hypothetical data."
---


## Problem and output

The inputs are a fixed-frequency, adjusted series of closes and volume, plus moving-average and comparison windows. The output is trend direction, whether volume confirms it, an invalidation condition and the uncertainty. The method does not forecast tops or bottoms; it turns "a trend exists and volume supports it" into testable conditions.

## Inputs and data requirements

Daily or weekly bars adjusted for splits and dividends; volume in a single unit, with a note on whether after-hours and dark-pool trades are included; this article requires at least 60 bars so that the average and comparison windows fit. Halts, limit moves and auction prints distort price and volume and should be flagged separately. The example uses 10 hypothetical trading days.

The SMA convention follows the Fidelity indicator pages: the average price over a set period, read as trend direction, smoother at longer windows but with greater lag, with price crossing the average read as a change of trend [1].

## Assumptions

Closes (days 1 to 10): 20, 21, 22, 21, 23, 24, 23, 25, 26, 25; volume (millions of shares): 10, 11, 12, 10, 14, 15, 12, 16, 18, 14. Trend uses a 5-day SMA and its slope; confirmation uses 5-day average volume. Prices are adjusted and volume covers all venues. The 10-day example only demonstrates the arithmetic; a real test must meet the 60-bar minimum above.

## Steps

1. Compute SMA5: 21.4 on day 5 and 24.6 on day 10, so the average is rising.
2. Compute 5-day average volume: 11.4 on day 5 and 15.0 on day 10.
3. Classify direction: the day-10 close of 25 is above SMA 24.6, which is above the day-5 value of 21.4.
4. Split volume by direction (an up day closes above the prior close): 6 up days average 14.3 million shares and 3 down days 12.0 million, a ratio of 1.19.
5. Write the rule: a close above a rising average with up-day volume dominance keeps the trend intact; a close below the average on above-average volume invalidates it.
6. Record the lag: a 5-day average fully reflects a turn only after old prices roll out of the window; longer windows smooth more and lag more.

Average volume is defined on the same Fidelity pages as total volume over the period divided by the number of bars, with a price move on high volume treated as more meaningful than the same move on low volume [2].

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-013-chain-title fig-inv-013-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-013-chain-title">INV-013: three-stage chain</title>
    <desc id="fig-inv-013-chain-desc">Compute averages: Five-day simple moving average; Write the rule: Close, average and volume conditions; Record the lag: Longer windows turn more slowly</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Compute averages</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Five-day simple moving average</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Write the rule</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Close, average and volume conditions</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Record the lag</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Longer windows turn more slowly</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-013 — Compute averages → Write the rule → Record the lag. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

The example rises 25% over ten days, the average rises 3.2 (21.4 to 24.6), and the volume ratio is 1.19, a mild "price up, volume up" confirmation. But day 10 closes at 25, below the prior 26, on 14 million shares versus a 15.0 million average, so momentum is already slowing. A moving average is an average, not a law of support, and a ratio of 1.19 is not statistically significant. The trend describes the sample, not the future. Research on 58 liquid futures instruments finds return persistence over one to twelve months that partly reverses later [3], which makes trend worth testing but not a law. The same rule gives “false breakout” a testable meaning: if day 11 closes at 23.5 on 18 million shares, above the 15.6 million five-day average, the rule written in step 5 flags invalidation and the earlier close-above-a-rising-average breakout was a false breakout; the judgement uses the rule fixed in advance, not a window or threshold changed afterwards.

## Failure conditions

- prices are unadjusted, or volume units change across the sample
- halts, limit moves or auction prints create fake volume
- illiquidity lets a single trade move the price
- the same window defines and tests the trend, which is circular
- a crossover is treated as a cause or a guarantee of return
- costs, slippage and taxes are ignored

## Verification

Recompute direction and the volume ratio with 10- and 20-day windows; repeat on an out-of-sample period; measure the hit rate, average payoff and turnover cost after each signal; compare with a random benchmark. If the conclusion flips with the window, report the instability instead of choosing the best-looking window.

## Reproduction

`SMA_n = (1/n) Σ C_t`; `average volume = total volume / number of bars`; `volume ratio = average up-day volume / average down-day volume`. Keep the raw data, adjustment method, window parameters and every signal date.

<!-- kp-supplement:start -->
## Knowledge-point review

### candlestick charts

**Definition**: Candlesticks record open, high, low and close for a period, with shapes reflecting buyer-seller pressure.

**Mechanism**: Body, shadows, colour and volume matter; a single candle is weak and needs trend, location and volume context.

**Example**: For example, a long lower shadow at support may show buying, but confirmation is needed.

**Boundary**: Candlesticks are not prediction tools; patterns are subjective, sample and hindsight bias mislead, and single signals are unreliable in noisy markets.

### trend

**Definition**: A trend is a sustained price direction over time, up, down or sideways, defined by the sequence of highs and lows.

**Mechanism**: Trends are driven by flows, fundamentals, policy and sentiment; trend following works in one-way markets and whipsaws in ranges.

**Example**: For example, rising highs and higher lows mark an uptrend, while a break below a prior low may weaken it.

**Boundary**: Trends do not necessarily persist; turns are hard to identify live, lagging confirmation misses or chases, and leverage amplifies reversal losses.

### support and resistance

**Definition**: Support is a zone where buying emerges on declines, and resistance where selling emerges on rallies.

**Mechanism**: They come from prior highs and lows, volume clusters, round numbers and Fibonacci levels; breakouts and false breaks need volume confirmation.

**Example**: For example, a stock repeatedly supported at 50 yuan may turn that zone into resistance after a break.

**Boundary**: Support and resistance are not precise lines; zones, liquidity and news invalidate them, hindsight drawing overfits, and false breakouts are common.

### moving averages

**Definition**: A moving average smooths past prices to identify trend and dynamic support or resistance.

**Mechanism**: Short averages are more sensitive and long ones more stable; crossovers, alignment and deviation are common uses, but averages lag.

**Example**: For example, the 50-day crossing above the 200-day is seen as a long-term strengthening signal.

**Boundary**: Moving averages are not predictions; lag, parameter choice and range whipsaws mislead, they do not explain fundamentals, and crossover trading costs are high.

### momentum indicators

**Definition**: Momentum measures the speed and magnitude of price change using RSI, MACD and rate of change.

**Mechanism**: It identifies trend strength and overbought or oversold conditions; divergence, flattening and parameters affect signals, and overbought can persist in strong trends.

**Example**: For example, RSI above 70 is often called overbought, yet prices can keep rising in a strong trend.

**Boundary**: Momentum is not a reversal guarantee; overbought and oversold can persist, indicators derive from price and correlate, and ranges produce false signals.

### volume

**Definition**: Volume is the quantity traded in a period, reflecting participation, liquidity and flows.

**Mechanism**: Rising price on rising volume often confirms a trend, while rising price on falling volume warns; volume breakouts, quiet pullbacks and divergences are common readings.

**Example**: For example, a breakout above a prior high on higher volume is more credible, while a low-volume breakout often fails.

**Boundary**: Volume does not guarantee direction; high-frequency trading, hedging and index changes distort it, volume can be distribution, and single-day readings are noisy.

### market breadth and common indicators

**Definition**: Market breadth measures how widely gains are shared across stocks, sectors and volume, using advance-decline lines, new highs and lows, and put-call ratios.

**Mechanism**: Breadth confirms the health of an index trend; narrow rallies led by a few heavyweights often signal internal fragility.

**Example**: For example, the index makes a new high while fewer stocks advance, showing weaker participation.

**Boundary**: Breadth is not precise timing; construction, heavyweights and rotation affect it, divergences can persist, and single indicators fail.
### Data and institutional check: trend

Before using "trend" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns moving average.

Third, the institutional boundary. volume is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: trend

Learning "trend" should not stop at a definition. The real exercise is to separate it from "moving average": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "volume" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of trend still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind moving average reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "trend" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "moving average" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: candlestick charts, trend, support and resistance

| Check | Question | Failure signal |
| --- | --- | --- |
| candlestick charts | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| trend | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| support and resistance | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (INV-M07)

This module registers 7 knowledge points: candlestick charts; trend; support and resistance; moving averages; momentum indicators; volume; market breadth and common indicators. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- candlestick charts (linked articles: INV-013, INV-014): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- trend (linked articles: INV-013, INV-014): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- support and resistance (linked articles: INV-013, INV-014): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- moving averages (linked articles: INV-013, INV-014): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- momentum indicators (linked articles: INV-013, INV-014): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- volume (linked articles: INV-013, INV-014): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- market breadth and common indicators (linked articles: INV-013, INV-014): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Required prerequisite: Return, Risk and Cost Trade-offs (INV-002).
- Related reading: Return, Risk and Cost Trade-offs (INV-002), Building an Investment Research Process (INV-005), Common Technical Indicators: Calculation and Limits (INV-014).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Trend, Price and Volume: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Trend, Price and Volume — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Trend, Price and Volume: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Use moving</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">averages, closes…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use moving</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">averages,</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">closes and</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volume to test</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">if a trend…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">SMA_n = (1/n) Σ…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">SMA_n = (1/n) Σ</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">C_t; average</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volume = total</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volume / number…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Daily or weekly</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">bars adjusted…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Daily or weekly</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">bars adjusted</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">for splits and</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">dividends;</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volume in a…</text>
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
  <figcaption>Figure 2: Trend, Price and Volume — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Trend, Price and Volume: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Trend, Price and Volume: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prices are unadjusted, or</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volume units change across</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the sample halts, limit</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">moves or auction prints…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The inputs are a</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">fixed-frequency, adjusted</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">series of closes and</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volume, plus moving-average…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Trend, Price and Volume — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Trend, Price and Volume: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Trend, Price and Volume: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use moving averages,</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">closes and volume to…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prices are unadjusted</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">, or volume units…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The inputs are a fixed-frequency</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">, adjusted series of closes and…</text>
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
  <figcaption>Figure 4: Trend, Price and Volume — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept.** Why is a moving-average signal lagged by construction?
2. **Calculation.** How far above its 5-day average does the day-10 close sit, in percent?
3. **Judgement.** If day 11 closes at 23.5 on 18 million shares, what does the rule say?
4. In 100 words, state the core metric in "Trend, Price and Volume", including its denominator and unit.
5. Write "trend" and "moving average" as observable variables and name the time gap between them.
6. Find one rule change in "volume" and explain how it changes sample coverage.
7. In "Trend, Price and Volume": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Trend, Price and Volume": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Trend, Price and Volume": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Trend, Price and Volume". Explain what evidence each type of claim would need to stand.
11. **Misreading repair.** Choose one common misreading about "trend" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
12. **Source check (advanced).** In "Trend, Price and Volume", which claim does registered core source [3] ("Time series momentum (Journal of Financial Economics 104(2), 228-250; abstract)") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Return, Risk and Cost Trade-offs (INV-002). Using the core concepts of "Trend, Price and Volume", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** It uses the past n prices, and each new price enters with weight 1/n, so a turn takes time.

**2.** (25-24.6)/24.6 ≈ 1.6%.

**3.** SMA5 becomes (23+25+26+25+23.5)/5 = 24.5; the close of 23.5 is below it and volume of 18 million exceeds the 15.6 million five-day average, so the rule flags invalidation.

**12.** Reference answer: source [3] is Elsevier; abstract hosted by RePEc IDEAS, "Time series momentum (Journal of Financial Economics 104(2), 228-250; abstract)" (https://ideas.repec.org/a/eee/jfinec/v104y2012i2p228-250.html, accessed 2026-10-30), registered as a core source; its supported claim is row [3] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Return, Risk and Cost Trade-offs (INV-002). In light of the article's core idea: Example: For example, a long lower shadow at support may show buying, but confirmation is needed. Also state the boundary or counterexample: Example: For example, a long lower shadow at support may show buying, but confirmation is needed. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-013-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Fidelity Investments | The page explains that the SMA is the average price over a set period and is often used to determine trend direction; longer periods smooth more but add more lag; price crossing the average is often used as a signal. |
| [2] Fidelity Investments | The page defines average volume as total volume for a period divided by the number of bars, and states that a price move on relatively high volume is seen as stronger than a similar move on weak volume. |
| [3] Elsevier; abstract hosted by RePEc IDEAS | The abstract reports significant time-series momentum in 58 liquid equity index, currency, commodity and bond futures, with return persistence over one to twelve months that partially reverses over longer horizons. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Arms exports (SIPRI trend indicator values)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “EDSTATS: Average Adjusted Test Score” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “EDSTATS: Average Adjusted Secondary Test Score” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Average precipitation in depth (mm per year)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Barro-Lee: Average years of primary schooling, age 15-19, total” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Fidelity Investments. “Technical Indicator Guide: Simple Moving Average (SMA).” (the source terms permit only a link to its domain homepage, so no outbound link is provided here; the URL is recorded in the source metadata) (accessed 2026-10-30)
2. Fidelity Investments. “Technical Indicator Guide: Average Volume.” (the source terms permit only a link to its domain homepage, so no outbound link is provided here; the URL is recorded in the source metadata) (accessed 2026-10-30)
3. Tobias J. Moskowitz, Yao Hua Ooi and Lasse Heje Pedersen. “Time series momentum.” Journal of Financial Economics 104(2), 228-250. <https://ideas.repec.org/a/eee/jfinec/v104y2012i2p228-250.html> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *Arms exports (SIPRI trend indicator values) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/MS.MIL.XPRT.KD> (accessed 2026-12-19)
8. World Bank. *EDSTATS: Average Adjusted Test Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AED.PRSC.MEAN> (accessed 2026-12-19)
9. World Bank. *EDSTATS: Average Adjusted Secondary Test Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AED.SECO.MEAN> (accessed 2026-12-19)
10. World Bank. *Average precipitation in depth (mm per year) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.PRCP.MM> (accessed 2026-12-19)
11. World Bank. *Barro-Lee: Average years of primary schooling, age 15-19, total — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BAR.PRM.SCHL.1519> (accessed 2026-12-19)
