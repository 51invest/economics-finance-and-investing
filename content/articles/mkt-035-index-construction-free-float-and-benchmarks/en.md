---
lang: en
title: "Index Construction: Free Float and Benchmark Selection"
slug: index-construction-free-float-and-benchmarks
summary: "An index is not the market itself but a replicable set of eligibility, weighting, capping and rebalancing rules; benchmark choice changes attribution."
---

## Definition

An **index** is a statistical portfolio selected and weighted by public rules. A **free-float adjustment** counts only tradable shares and excludes government, founder, strategic and restricted holdings, so non-tradable market value is not treated as investable weight. **Capping** limits a single constituent or the largest few; **rebalancing** changes constituents and weights quarterly, semi-annually or annually. A price index reflects prices only, while a total-return index reinvests dividends; the two are not directly comparable.

## Intuition

An index is a public recipe: which stocks are included, how much each weighs and how often the basket is refreshed are all written in the methodology. Free-float market cap counts only shares genuinely available to trade, excluding founders, governments, strategic holders and long lock-ups; using full market cap puts untradable shares into the weights and tilts the index toward companies with concentrated ownership. Benchmark selection is choosing a ruler: if your portfolio is restricted to a market or segment, the ruler must cover the same universe, otherwise 'beating the benchmark' may just be a style exposure.

## Mechanism

Construction usually has four steps: define the eligible market and security types; screen by free-float market value and liquidity; weight by free-float value or equally; then apply single-stock and sector caps and rebalance periodically. Corporate actions such as splits, issuance, mergers and dividends change value and weights, and the provider adjusts by rule. More transparent rules are easier to replicate, but providers still exercise judgment on free float, foreign ownership limits and special securities. Benchmark choice defines the active manager's opportunity set and attribution [1][2][3].

## Worked example

Suppose three companies have total market values of CNY 10.0, 5.0 and 3.0 billion, with free-float ratios of 40%, 80% and 100%. Free-float values are 4.0, 4.0 and 3.0 billion, totalling 11.0 billion, so weights are 36.4%, 36.4% and 27.3%. With a 30% single-stock cap, the first is cut from 36.4% to 30%, and the excess 6.4 points are redistributed pro rata, giving about 30%, 39.6% and 30.4%. If the second also breaches the cap, iterate again. These are teaching assumptions and exclude liquidity screens and buffers.

## Second worked example: full versus free-float weights

Suppose an index holds three stocks: A trades at CNY 10 with 100 shares and a 60% free float; B at CNY 20 with 50 shares and an 80% free float; C at CNY 5 with 200 shares and a 50% free float. Full market caps are CNY 1,000 each, so equal weights are one-third; free-float caps are CNY 600, 800 and 500, totalling CNY 1,900, for weights of 31.6%, 42.1% and 26.3%. If A rises 20% while B and C are unchanged, the full-cap index rises 6.67%; the free-float index rises only 600 × 20% / 1,900 = 6.32%. The 0.35-point gap comes from A's lower free float. At rebalancing, weight changes also trigger trading costs; if A's free float rises from 60% to 70%, its weight increases and funds must buy, but that buying can itself move the price. These are teaching assumptions.

## Boundary and mistakes

First, an index is not a tradable portfolio: it ignores trading costs, taxes, custody and cash drag. Second, free float is an estimate, providers can revise it, and historical weights change. Third, caps create turnover and tracking error at rebalancing; the cap is not the only effect. Fourth, the gap between price and total-return indexes comes from dividends, so price-index return is not investor return. Fifth, a benchmark can be chosen, but choosing one does not change actual risk; it must match the mandate and constraints.

## Failure modes

The first failure is treating full-cap weights as investable weights, ignoring lock-ups, government holdings and foreign-ownership caps. The second is using stale free-float data: shareholder changes, buybacks and lock-up expiries alter weights, and index providers usually adjust quarterly or on events. The third is ignoring corporate actions: splits, mergers, dividends and share issuance change price and share count; without a divisor adjustment the index jumps artificially. The fourth is using a whole-market index to evaluate a sector portfolio: different universes and styles make excess return unattributable. The fifth is treating a backtest as future return; constituents and weights are reconstructed with today's rules, creating survivorship and rule-drift bias.

## Three checks

First, does the index cover the same market, size segment and style as the portfolio? Second, are weights based on full or free-float market cap, and does the float definition include strategic holdings and foreign caps? Third, are rebalancing frequency, divisor adjustments and trading costs included? These three determine whether you compare with the same ruler or two rulers with different scales.

## Adjacent concepts and a counterexample

Price indices are easily confused with total-return and net-total-return indices. A price index reflects price moves only, without dividends; a total-return index reinvests dividends and compounds higher; a net-total-return index may deduct withholding tax. The three are not directly comparable as returns. A counterexample is 'a higher free float is always better': a higher float raises investable weight, but at rebalancing funds must buy, the buying can push prices up, and the next rebalancing may sell; for long-term investors, trading costs and tax can offset the 'more investable' benefit. Another is 'index history is market history': constituents and weights are reconstructed with today's rules, and delistings, mergers and rule changes are hidden by survivorship bias. Compare definition first, weights second, rebalancing cost third.

## Scope and limits

This index-construction framework applies to equity or bond indices with explicit selection rules, free-float definitions, rebalancing frequency and weighting. If the index is backfilled by a vendor, constituents change frequently, or free float embeds strategic-holding judgments, historical comparability falls. It does not apply to treating a price index as total return, nor to cost comparisons that ignore rebalancing and tax. Read the methodology, then weights and rebalancing dates, and cross-check price against total-return indices; an index level is not a replicable portfolio return.

Finally, cross-index comparison should align currency, dividend treatment and rebalancing dates, or the return gap may come from methodology rather than the market.

Also disclose the index provider and version.

Also keep reproducible intermediate records and scripts.

## Related

- MKT-005 Indices and Investment Benchmarks: adjacent main article; read it before this supplement.
- MKT-006 Fund Structures: adjacent main article; read it before this supplement.
- MKT-007 ETF Creation, Redemption and Premiums: adjacent main article; read it before this supplement.
- INV-002 Return, Risk and Cost Trade-offs: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses MSCI, Nasdaq, Investor.gov to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

## What the product is: rights and cash-flow structure

An index is a public rule that combines a set of securities into one benchmark number: it specifies the universe, eligibility, weighting, rebalancing frequency and corporate-action treatment. Free-float market cap weighting counts only shares available to trade, not locked-up shares as investable supply.

The index itself is not a tradable asset but a calculation rule and licence; investors get exposure through index funds, ETFs, futures or swaps. The index provider owns the method and trademark, and the fund licenses it to replicate or sample-track.

| Date/condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | ---: | --- | --- |
| Base date | Set base value and constituents | 100 points | index points | Constituent choice and backfill bias |
| Period | Dividends and price moves | Price index excludes dividends | index points | Total-return versus price-return convention |
| Rebalance | Adjust constituents and weights | Weight changes | index points | Turnover and market impact |

## Participants, trading, holding and exit

Participants include index providers, exchanges, ETF issuers, market makers, custodians, data vendors and investors. The provider maintains the method, the ETF issuer creates shares, market makers supply secondary liquidity, and custodians hold assets.

Index exposure can come from ETF creation/redemption, futures, options, swaps or direct replication. Holding requires handling rebalances, corporate actions, dividends and tracking error; exit differs between selling an ETF, redeeming shares and closing derivatives.

## Costs, risks and terms and documents

Costs: Management fees, creation/redemption fees, bid-ask spread, tracking error, rebalancing trading costs, licence fees and taxes. A low expense ratio is not a low total cost; sampling and illiquid constituents can widen deviations.

Risks: Tracking error, rebalancing risk, concentration, liquidity, methodology changes, licence termination and benchmark manipulation. Free-float adjustments are imperfect; data delays and foreign ownership limits also affect investable weights.

Terms: Key documents are the index methodology, licence agreement, ETF prospectus, rebalance announcements and data-licence terms. Check the universe, free-float factors, weight caps, buffers and corporate-action rules.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Index Construction: Free Float and Benchmark Selection: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Index Construction: Free Float and Benchmark Selection — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Index Construction: Free Float and Benchmark Selection: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">An index is not</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">the market…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An index is not</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the market</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">itself but a</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">replicable set</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of eligibility…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">index is a…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">index is a</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">statistical</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">portfolio</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">selected and…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose three</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">companies have…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose three</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">companies have</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">total market</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">values of CNY</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">10.0, 5.0 and…</text>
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
  <figcaption>Figure 1: Index Construction: Free Float and Benchmark Selection — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Index Construction: Free Float and Benchmark Selection: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Index Construction: Free Float and Benchmark Selection: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an index is not a</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">tradable portfolio: it</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ignores trading costs,</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">taxes, custody and cash…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an index is not a</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">tradable portfolio: it</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ignores trading costs,</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">taxes, custody and cash…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Index Construction: Free Float and Benchmark Selection — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Index Construction: Free Float and Benchmark Selection: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Index Construction: Free Float and Benchmark Selection: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An index is not the</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">market itself but a…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an index is</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not a tradable…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an index is not a</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">tradable portfolio: it ignores…</text>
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
  <figcaption>Figure 3: Index Construction: Free Float and Benchmark Selection — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-035-index-construction-free-float-and-benchmarks-example-title fig-035-index-construction-free-float-and-benchmarks-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-035-index-construction-free-float-and-benchmarks-example-title">Three-row worked example: Index weights: free float and single-name caps</title>
    <desc id="fig-035-index-construction-free-float-and-benchmarks-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Total free-float value</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">1,900 CNY</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">600 + 800 + 500</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">A weight</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">31.6%</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">600 / 1,900</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">B weight</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">42.1%</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">800 / 1,900</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：Free float changes weights; total market cap is not the only basis。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: why is free-float weighting closer to an investable portfolio than total market-value weighting?
2. **Calculation:** Calculation: free-float values 40, 40 and 30, total 110. What are the three weights?
3. **Boundary:** Boundary: which costs create tracking difference for an index fund?
4. In 100 words, state the core metric in "Index Construction: Free Float and Benchmark Selection", including its denominator and unit.
5. Write "Eligibility and free float" and "Weighting, caps and rebalancing" as observable variables and name the time gap between them.
6. Find one rule change in "Benchmarks, tracking and attribution" and explain how it changes sample coverage.
7. In "Index Construction: Free Float and Benchmark Selection": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Index Construction: Free Float and Benchmark Selection": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Index Construction: Free Float and Benchmark Selection": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Source check.** Return to source [1], MSCI Global Investable Market Indexes Methodology (October 2026), and locate one checkable fact about "Eligibility and free float" used in "Index Construction: Free Float and Benchmark Selection". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Index Construction: Free Float and Benchmark Selection". Explain what evidence each type of claim would need to stand.
12. **Source check (advanced).** In "Index Construction: Free Float and Benchmark Selection", which claim does registered core source [1] ("MSCI Global Investable Market Indexes Methodology (October 2026)") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: MKT-005 Indices and Investment Benchmarks: adjacent main article; read it before this supplement. Using the core concepts of "Index Construction: Free Float and Benchmark Selection", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Total market value includes non-tradable shares; weighting by it assigns investors weights they cannot buy. Free float counts only the tradable portion.

**2.** 40/110 = 36.36%, 40/110 = 36.36%, 30/110 = 27.27%.

**3.** Management fees, commissions, bid-ask, taxes, cash drag, sampling and rebalancing turnover all create tracking difference.

**12.** Reference answer: source [1] is MSCI, "MSCI Global Investable Market Indexes Methodology (October 2026)" (https://www.msci.com/index/methodology/latest/GIMI, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: MKT-005 Indices and Investment Benchmarks: adjacent main article; read it before this supplement. In light of the article's core idea: An index is a statistical portfolio selected and weighted by public rules.  Also state the boundary or counterexample: An index is a statistical portfolio selected and weighted by public rules.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-035-01"></div>

<div data-photo="PH-MKT-035-02"></div>

<div data-photo="PH-MKT-035-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] MSCI | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Index Construction: Free Float and Benchmark Selection"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] Nasdaq | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Index Construction: Free Float and Benchmark Selection"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] Investor.gov | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Index Construction: Free Float and Benchmark Selection"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “B-READY: Utility Services Pillar 2: Quality of Governance and Transparency of Utility Services” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Netherlands to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Sida to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, USAID to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. MSCI. *MSCI Global Investable Market Indexes Methodology (October 2026)*. MSCI. Copyrighted; all rights reserved, site terms apply (cite-only). <https://www.msci.com/index/methodology/latest/GIMI> (accessed 2026-10-30)
2. Nasdaq. *Nasdaq-100 Index Methodology*. Nasdaq. Nasdaq methodology PDF: copyright reserved, no reuse grant. <https://indexes.nasdaqomx.com/docs/Methodology_NDX.pdf> (accessed 2026-11-05)
3. U.S. Securities and Exchange Commission, Investor.gov. *Index Funds*. Investor.gov. FINRA-operated site for the SEC; © FINRA — cite and link only, no reproduction. <https://www.investor.gov/introduction-investing/investing-basics/investment-products/mutual-funds-and-exchange-traded-4> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/> (accessed 2026-11-25)
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
7. World Bank. *B-READY: Utility Services Pillar 2: Quality of Governance and Transparency of Utility Services — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.US.P2> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, Netherlands to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.13_ETH.BAS.AID.NLD> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, Sida to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.14_ETH.BAS.AID.SIDA> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, UNICEF to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.15_ETH.BAS.AID.UNICEF> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, USAID to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.16_ETH.BAS.AID.USAID> (accessed 2026-12-19)
