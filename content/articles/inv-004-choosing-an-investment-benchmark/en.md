---
lang: en
title: Choosing an Investment Benchmark
slug: choosing-an-investment-benchmark
summary: >-
  Choose the reference from goals and investable range first, then align return,
  fee and frequency conventions; all example numbers are hypothetical and a
  market index itself cannot be bought.
---

## Problem and output

A benchmark answers two questions: whether the portfolio carries the risk that was planned, and what “good” is measured against. Inputs are objectives and constraints, holdings, and candidate index methodologies. The output is a benchmark statement fixing the covered market, construction rules, weighting, rebalancing schedule, return convention and change rules.

## Inputs and data requirements

- objectives, horizon, liquidity needs and risk capacity (see INV-001)
- holdings, weights, currency and valuation date
- the index methodology document and its version date
- return convention: price index or total return including dividends
- fee basis and rate, plus the tracking difference of the tracking product
- comparison frequency and sample period, covering at least one rebalancing cycle
- data source, license and retrieval date

## Assumptions

The example assumes one currency and one calendar year; a 0.60% annual portfolio fee deducted from gross return; an index fund with a 0.20% fee and a -0.15% tracking difference as the proxy; no taxes; example returns on a price basis with dividends not considered; and teaching assumptions rather than forecasts.

## Steps

1. **Write the goals before the benchmark.** The benchmark should cover the market and risks the portfolio holds, not the index that rose most.
2. **Read the methodology.** Record the universe, eligibility rules, weighting method, weight caps and rebalancing frequency.
3. **Find an investable proxy.** An index cannot be invested in directly (see MKT-005); funds or derivatives track it, so fees and tracking difference must be included.
4. **Align conventions.** Currency, period, frequency, price or total return, and before or after fees must match.
5. **Compute the relative difference.** `excess = (1 + r_p) / (1 + r_b) - 1`, and record the standard deviation of monthly relative returns as tracking error.
6. **Write the conditions for changing the benchmark in advance.** Underperformance alone is not one.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-004-chain-title fig-inv-004-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-004-chain-title">INV-004: three-stage chain</title>
    <desc id="fig-inv-004-chain-desc">Write the goal: Horizon, risk and investable scope; Align conventions: Currency, fees, frequency; Set replacement rules: Write the conditions in advance</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Write the goal</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Horizon, risk and investable scope</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Align conventions</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Currency, fees, frequency</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Set replacement rules</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Write the conditions in advance</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-004 — Write the goal → Align conventions → Set replacement rules. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Example

Assume a portfolio earns 8.2% gross, so `8.2%-0.60% = 7.6%` net; the benchmark index returns 7.5% on a price basis; the proxy fund returns `7.5%-0.20%-0.15% = 7.15%` net.

- versus the proxy fund: `1.076 / 1.0715 - 1 = 0.42%`
- versus the index itself: `1.076 / 1.075 - 1 = 0.09%`

The gap is about 0.33 percentage points. If 0.30 percentage points of trading costs were omitted, 7.6% becomes 7.9%, and the comparison becomes `1.079 / 1.0715 - 1 = 0.70%`. In this article's judgment, consistent bases matter more than the headline number.

## Interpreting the result

A benchmark is a ruler; changing it changes the conclusion. The base definition of indexes and benchmarks is in MKT-005; the SEC states "You cannot invest directly in a market index, but because index funds track a market index they provide an indirect investment option." and that an index fund "An index fund may underperform its index because of fees and expenses, trading costs, and tracking error." [1]. Construction drives exposure (this article's judgment): the Nasdaq-100 is designed to measure the performance of 100 of the largest Nasdaq-listed non-financial companies. The Index employs a modified market capitalization weighting scheme. It runs a December annual reconstitution, which includes a rebalance, plus March, June and September rebalances, and its concentration limits work in two tiers: at company level, "If any company's initial weight exceeds 24%" the weights are cut so no company exceeds 20%, and companies above 4.5% are capped at a 40% aggregate if their sum reaches 48%; at security level, stage 1 caps any security above 15% at 14%, and stage 2 reduces a top-five aggregate of "40% or greater" to 38.5% [2]. FTSE Russell builds its Russell US Indexes modularly by segment and style, rolls sub-indexes up to the Russell 3000, markets them as benchmarks, and moves reconstitution from annual to semi-annual in 2026 [3]. Confirm that constituents, weights and rebalancing rules fit the portfolio before comparing.

## Failure conditions

- a benchmark that does not match the portfolio, such as small-cap against large-cap
- a price index compared with a portfolio that receives dividends, or the reverse
- a gross index compared with a net portfolio, omitting trading costs and taxes
- changing the benchmark after underperformance, or showing only the best of several
- a sample shorter than one rebalancing cycle, or mixing monthly and annual frequencies
- ignoring methodology changes, such as the 2026 move to semi-annual Russell US reconstitution
- reading tracking error as stock-selection skill

## Verification

1. Recompute against a second, closely related benchmark.
2. Recompute on a total-return basis to see the effect of dividends.
3. Confirm the sample covers at least one reconstitution and one rebalance.
4. Have a second person recompute from the same data.

## Reproduction

The benchmark statement records the index name and version date, provider, universe, weighting method and caps, rebalancing dates, return convention, proxy product and fee, tracking difference, comparison frequency and change conditions. Relative difference and tracking error use the formulas above; missing months are dropped and logged.

### Decision sheet: investment benchmark, index methodology and tracking error on one table

This portfolio sheet starts with constraints, not views. For “Choosing an Investment Benchmark”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “investment benchmark” and “index methodology” are compared. This is a method article: write the inputs, steps and failure conditions in full.

First, the scope of investment benchmark: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between index methodology and tracking error: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-004: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-004: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of investment benchmark survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-004: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-004: If only one line can survive, keep the rebalancing rule for tracking error: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-004: This sheet is not a one-off exercise. Whenever a new number appears, return to the investment benchmark or tracking error cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-004: When archiving the sheet for “Choosing an Investment Benchmark”, write the investment benchmark and tracking error headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-004: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Boundary case: A 60/40 portfolio against a 50/50 benchmark: tracking difference is not skill

A portfolio holds 60% stocks and 40% bonds; the benchmark holds 50% and 50%. If stocks rise 20% and bonds fall 5%, the portfolio returns 0.6 × 20% + 0.4 × (-5%) = 10%, while the benchmark returns 0.5 × 20% + 0.5 × (-5%) = 7.5%, so the portfolio leads by 2.5 points. If the benchmark is changed to 60/40, its return is 10% and the portfolio matches it. If the fund charges 0.5% and the benchmark 0.1%, the net gap narrows by another 0.4 points.

The conclusion reverses when the benchmark is not investable or uses different construction rules: if it holds assets the portfolio cannot own or uses a different tax convention, tracking difference cannot be attributed to skill. The boundary is that a benchmark first defines the risk budget and only then defines good or bad. Replacing the original benchmark with a better-performing index turns benchmark choice into an ex-post story.

All numbers are teaching assumptions, not portfolio performance.

Benchmark comparison also depends on currency, tax and rebalancing rules. A local-currency versus foreign-currency gap may come from exchange rates; pre-tax versus after-tax differences may come from tax rates; different rebalancing frequencies change risk exposure. Align these conventions before judging whether active management adds value.

## Related

- Required prerequisite: Return, Risk and Cost Trade-offs (INV-002).
- Related reading: Writing Investment Goals and Constraints (INV-001), Real Returns and Purchasing Power (INV-003), Frequency and Time Alignment (RES-003).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Choosing a benchmark is choosing whom to compare with, what to compare and over what horizon. A broad index measures market beta, a style index measures style exposure and a custom benchmark fits a multi-asset portfolio. Construction, rebalancing, tax treatment and fees all affect the comparison; comparing a total-return portfolio with a price index overstates active management. The benchmark should be investable and replicable, or relative return has no economic meaning. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Choosing an Investment Benchmark: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Choosing an Investment Benchmark — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Choosing an Investment Benchmark: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Choose the</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">reference from…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Choose the</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reference from</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">goals and</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">investable</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">range first…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The benchmark…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The benchmark</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">statement</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">records the</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">index name and…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">objectives,</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">horizon, liquidit…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">objectives,</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">horizon, liquidi</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ty needs and</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risk capacity</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">(see INV-001)…</text>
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
  <figcaption>Figure 2: Choosing an Investment Benchmark — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Choosing an Investment Benchmark: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Choosing an Investment Benchmark: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a benchmark that does not</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">match the portfolio, such</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">as small-cap against</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">large-cap a price index…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A benchmark answers two</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">questions: whether the</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">portfolio carries the risk</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">that was planned, and what…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Choosing an Investment Benchmark — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Choosing an Investment Benchmark: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Choosing an Investment Benchmark: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Choose the reference</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">from goals and…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a benchmark that</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">does not match the…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A benchmark answers two</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">questions: if the portfolio…</text>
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
  <figcaption>Figure 4: Choosing an Investment Benchmark — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Convention gap.** A portfolio returns 6.4% net; the index returns 6.0% total; the proxy fund charges 0.25% with a tracking difference of -0.05%. What is the relative difference?
2. **Not directly investable.** Why can a portfolio not simply be compared with the index level change?
3. **Changing rulers.** When should a benchmark be replaced?
4. Explain the causal chain between “investment benchmark” and “index methodology” with the article's framework, and name one observable indicator.
5. In "Choosing an Investment Benchmark": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Transfer.** Apply the mechanism of "investment benchmark" from "Choosing an Investment Benchmark" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
7. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Choosing an Investment Benchmark". Explain what evidence each type of claim would need to stand.
8. **Source check (advanced).** In "Choosing an Investment Benchmark", which claim does registered core source [1] ("Investor Bulletin: Index Funds") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Return, Risk and Cost Trade-offs (INV-002). Using the core concepts of "Choosing an Investment Benchmark", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Choosing an Investment Benchmark" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Choosing an Investment Benchmark": INV-004: three-stage chain. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** The proxy returns `6.0%-0.25%-0.05% = 5.70%` net, so `1.064 / 1.057 - 1 = 0.66%`. Against the index itself it is `1.064 / 1.06 - 1 = 0.38%`.

**2.** An index cannot be bought directly; a fund carries fees and tracking difference, and the portfolio also pays trading costs and taxes.

**3.** When objectives, constraints or the investable range change materially, with the condition written down beforehand. Short-term underperformance is not a reason.

**8.** Reference answer: source [1] is Investor.gov (U.S. Securities and Exchange Commission), "Investor Bulletin: Index Funds" (https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-26, accessed 2026-11-03), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Return, Risk and Cost Trade-offs (INV-002). In light of the article's core idea: Choose the reference from goals and investable range first, then align return, fee and frequency conventions; all example numbers are hypothetical and a market index itself cannot be bought. Also state the boundary or counterexample: Choose the reference from goals and investable range first, then align return, fee and frequency conventions; all example numbers are hypothetical and a market index itself cannot be bought. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Choose the reference from goals and investable range first, then align return, fee and frequency conventions; all example numbers are hypothetical and a market index itself cannot be bought.

**11.** Reference answer — Figure 1, "INV-004: three-stage chain". Caption: Figure 1: a three-stage chain in INV-004 — Write the goal → Align conventions → Set replacement rules. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.

</details>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Investor.gov (U.S. Securities and Exchange Commission) | Verbatim: A market index measures the performance of a “basket” of securities (like stocks or bonds)… (the page quotes the word basket) and You cannot invest directly in a market index, but because index funds track a market index they provide an indirect investment option. Weighting: In a market-cap-weighted index, securities with a higher market capitalization value account for a greater share of the overall value of the index. and Some market indexes, such as the Dow Jones Industrial Average, are “price-weighted.” Reason for shortfall: An index fund may underperform its index because of fees and expenses, trading costs, and tracking error. Note the page's word is trading costs, not transaction costs. |
| [2] Nasdaq, Inc. | Verbatim (NDX methodology file): index description "is designed to measure the performance of 100 of the largest Nasdaq-listed non-financial companies. The Index employs a modified market capitalization weighting scheme."; annual event "An Annual Reconstitution & Rebalance is conducted in December"; quarterly "A Rebalance is conducted in March, June, and September." The concentration rules come in two tiers that must not be merged: company-level - "If any company's initial weight exceeds 24%" then "Stage 1: The weights are adjusted such that no company's weight exceeds 20%.", whose Stage 2 addresses companies above 4.5% whose sum reaches 48% and is capped at 40%; security-level - "Stage 1: If any security's initial weight exceeds 15%, then the weights are adjusted such that no security's weight exceeds 14%." and "If their sum is 40% or greater, then that group of securities will have its aggregate weight adjusted down to 38.5%.", with non-top-five securities capped at the lesser of 4.4% or the fifth-largest weight. |
| [3] FTSE Russell (LSEG) | Russell US Indexes use modular construction by market segment and investment style, every sub-index rolls up to the Russell 3000, the indexes can be used as performance benchmarks, and FTSE Russell has announced that reconstitution changes from annual to semi-annual in 2026. |
| [4] OpenStax | Used to check the public definition or institutional background for “investment benchmark” and “index methodology”; all worked numbers remain teaching assumptions. |
| [5] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Energy imports, net (% of energy use)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, DFID to Sierra Leone (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Belgium to Vietnam (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Denmark to Zambia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Sida to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-004-01"></div>

## Sources

1. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. “Investor Bulletin: Index Funds.” Investor.gov. <https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-26> (accessed 2026-10-30)
2. Nasdaq, Inc. “Nasdaq-100 Index Methodology (NDX).” <https://indexes.nasdaq.com/docs/Methodology_NDX.pdf> (accessed 2026-10-30)
3. FTSE Russell. “Russell US Indexes.” (the source terms require prior written permission for external links, so no hyperlink is given here; URL recorded in the source metadata) (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
7. World Bank. *Energy imports, net (% of energy use) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.IMP.CONS.ZS> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, DFID to Sierra Leone (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_SLE.TOTA.AID.DFID> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, Belgium to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_VNM.TOTA.AID.BEL> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, Denmark to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_ZMB.TOTA.AID.DNK> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, Sida to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_AFG.TOTA.AID.SIDA> (accessed 2026-12-19)
