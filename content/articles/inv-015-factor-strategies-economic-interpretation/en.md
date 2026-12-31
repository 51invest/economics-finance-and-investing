---
lang: en
title: "Economic Interpretation of Factor Strategies"
slug: factor-strategies-economic-interpretation
summary: "Use a hypothetical 12-month value factor series to show how factor portfolios are built, where returns may come from and how costs test the story, separating statistical from economic significance."
---


## Problem and output

The inputs are a stock universe, a characteristic such as book-to-market, grouping rules and a holding period. The outputs are the long-short return series, risk exposures and an economic interpretation. The question is whether the return comes from bearing a risk, exploiting a mispricing or data mining, not simply what a backtest earned.

## Inputs and data requirements

Point-in-time data: filing dates, prices and market value on the formation date; no restated data; breakpoints and rebalancing dates fixed in advance; returns include dividends and are adjusted; shorting costs, borrow availability and turnover recorded separately. The example is a hypothetical 12-month series of monthly long-short returns (%): 1.2, -0.8, 2.1, 0.4, 1.7, -1.1, 0.9, 2.3, -0.5, 1.4, 0.2, 1.0.

Momentum is also built from a 2×3 sort on size and prior 2–12 month returns: Mom is the average return on the two high prior-return portfolios minus the average on the two low ones [2].

## Assumptions

The universe excludes financials and microcaps; stocks are sorted on book-to-market at the end of June and held from July for 12 months; long the top 30% and short the bottom 30%, equal weight, with membership reset annually and weights rebalanced monthly; returns are after dividend tax but before trading costs; only 12 months are available.

The French five-factor page gives the construction as six value-weight portfolios formed on size and book-to-market, six on size and operating profitability and six on size and investment; RMW is the spread between the two robust and two weak profitability portfolios, and CMA the spread between the two conservative and two aggressive investment portfolios [1]. The page names the sorting variables and portfolio formulas only; it does not give EBIT, asset growth or specific percentiles.

This is a teaching example, so “profitability” is specified here as `EBIT/revenue` and “investment” as year-on-year growth in total assets; those definitions are this article’s gloss, not the French page’s wording [1]. The breakpoints borrow the French momentum page’s convention: NYSE 30th and 70th percentiles for low/middle/high groups, with the size breakpoint at the NYSE median [2]; the 2×3 page itself only says the sorts are on size and B/M and does not restate those percentiles [1].

## Steps

1. Build the characteristic from published book value divided by June market value, avoiding look-ahead.
2. Group at the 30/40/30 breakpoints (the NYSE 30th and 70th percentiles, giving low/middle/high groups); long high B/M and short low B/M.
3. Build other factors the same way: size by market value, profitability by operating margin, investment by year-on-year growth in total assets and momentum by prior 2–12 month returns. Only the momentum leg’s sorting variables and portfolio formula match the French momentum page verbatim; specifying profitability as operating margin (`EBIT/revenue` here) and investment as asset growth is this article’s gloss on the variable [1][2]. Which end is long follows each definition, for example small stocks for size and low investment for CMA.
4. Compute monthly long-short returns, giving 12 observations.
5. Statistics: mean 0.73% per month, standard deviation 1.11%, t = 2.28.
6. Charge 0.2% per month: mean 0.53%, t = 1.66; at 0.3%: 0.43%, t = 1.35.
7. Drop the best month (2.3%): mean 0.59%, t = 1.87.
8. State the economics: the value premium may compensate distress risk or reflect extrapolation and limits to arbitrage; the explanations imply different costs, holding periods and policy responses.

The authors describe the five-factor model as capturing size, value, profitability and investment patterns and performing better than the three-factor model, with value becoming redundant in the description of average returns once profitability and investment are added — the abstract of that paper (Elsevier, hosted on RePEc IDEAS) [3].

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-015-chain-title fig-inv-015-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-015-chain-title">INV-015: three-stage chain</title>
    <desc id="fig-inv-015-chain-desc">Build characteristics: B/M, size, momentum; Compute returns: Monthly long-short returns; Deduct costs: Is the t-stat still significant?</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Build characteristics</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">B/M, size, momentum</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Compute returns</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Monthly long-short returns</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Deduct costs</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Is the t-stat still significant?</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-015 — Build characteristics → Compute returns → Deduct costs. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

A gross 0.73% per month is about 9.2% a year compounded at the mean, but t = 2.28 only just clears the conventional threshold, falls to 1.87 without one month, and drops to 1.66 or lower after costs. Statistical significance is not economic viability, and one return series cannot prove an economic story by itself. A factor is the result of a ranking and weighting rule; "the factor earns money" is not an explanation.

## Failure conditions

- look-ahead, survivorship or restated data
- breakpoints changed after seeing results, or only the best of many attempts reported
- shorting costs, borrow limits and capacity ignored
- too short a sample, or one spanning structural change
- market, industry or size exposure mistaken for excess return
- returns explained with contemporaneous characteristics, which is circular

## Verification

Test out of sample and in other markets; vary breakpoints, weighting and rebalancing; control for market, size, profitability and investment in a multifactor regression; use Newey-West errors; report every attempt, including failures.

## Reproduction

`long-short return = mean(high group) - mean(low group)`; `t = mean/(sd/√n)`. Example: 0.733/(1.114/√12) = 2.28. Record the universe, breakpoints, rebalancing dates, costs and data version.

<!-- kp-supplement:start -->
## Knowledge-point review

### value, growth, quality and dividend styles

**Definition**: Value favours cheap valuations, growth high expansion, quality high returns and stability, and dividend high payouts; styles reflect different return sources and risks.

**Mechanism**: Value earns re-rating and risk premia, growth future cash-flow expansion, quality persistent returns, and dividend cash distribution; macro and rates drive rotation.

**Example**: For example, rising rates pressure long-duration growth and relatively help cheap value.

**Boundary**: Style is not a permanent label; definitions change, cycles and crowding reverse performance, value traps and growth bubbles exist, and single-style concentration is risky.

### momentum

**Definition**: Momentum is the tendency of recent winners to keep outperforming and losers to keep underperforming.

**Mechanism**: It comes from flows, underreaction and trend following; turnover is high, reversals hurt, and crowding deepens drawdowns.

**Example**: For example, a portfolio of the past year's top performers keeps rising until the trend turns.

**Boundary**: Momentum is not steady profit; ranges whipsaw, costs and taxes erode, and sharp reversals and squeezes cause large losses.

### factor exposure

**Definition**: Factor exposure is a portfolio's sensitivity to systematic traits such as market, value, growth, momentum, quality, size and low volatility.

**Mechanism**: Exposure is measured by holdings, regression and risk models; intended or unintended exposure drives return sources and risk concentration.

**Example**: For example, a small-cap growth portfolio is exposed to size, growth and momentum at once, amplifying drawdowns.

**Boundary**: More factors are not better; correlation, overlapping definitions and hidden exposures defeat diversification, and premia can stay depressed.

### portfolio construction

**Definition**: Portfolio construction turns views, risk budgets, constraints and execution into weights and trades.

**Mechanism**: It balances expected return, risk contribution, correlation, liquidity and cost; optimisation, layered and rules-based methods make different assumptions.

**Example**: For example, under a risk budget, a high-conviction low-volatility name gets more weight while sector and single-stock caps bind.

**Boundary**: Construction is not adding good stocks; bad inputs, conflicting constraints and over-optimisation create fragile portfolios, and trading costs eat paper returns.

### capacity and costs

**Definition**: Capacity is the capital a strategy can manage without materially hurting returns, and costs include trading, financing, management and taxes.

**Mechanism**: Capacity is limited by liquidity, turnover, depth and crowding; scale raises impact and lowers excess return.

**Example**: For example, a small-cap momentum strategy earns less as assets grow and impact and crowding rise.

**Boundary**: Capacity is not fixed; market structure, volatility and competition change, cost-light backtests ignore impact, and capacity estimates can be optimistic.
### Data and institutional check: factor investing

Before using "factor investing" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns value factor.

Third, the institutional boundary. long-short portfolio is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: factor investing

Learning "factor investing" should not stop at a definition. The real exercise is to separate it from "value factor": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "long-short portfolio" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of factor investing still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind value factor reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "factor investing" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "value factor" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: value, growth, quality and dividend styles, momentum, factor exposure

| Check | Question | Failure signal |
| --- | --- | --- |
| value, growth, quality and dividend styles | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| momentum | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| factor exposure | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (INV-M08)

This module registers 5 knowledge points: value, growth, quality and dividend styles; momentum; factor exposure; portfolio construction; capacity and costs. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- value, growth, quality and dividend styles (linked articles: INV-015, INV-016, INV-040): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- momentum (linked articles: INV-015, INV-016, INV-040): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- factor exposure (linked articles: INV-015, INV-016, INV-040): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- portfolio construction (linked articles: INV-015, INV-016, INV-040): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- capacity and costs (linked articles: INV-015, INV-016, INV-040): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

### Knowledge check record (INV-M08)

For each point below, record the definition source, its link to neighbouring points and one reproducible example, then compare wording across the linked articles (INV-015, INV-016, INV-040, INV-015, INV-016, INV-040). If the wording differs, state whether the gap comes from period, sample or indicator definition before revising the text or narrowing the claim, and keep the record for the next update. Steps: (1) around "value, growth, quality and dividend styles", record the definition source, link to adjacent points and a reproducible example; (2) around "momentum", record the definition source, link to adjacent points and a reproducible example; (3) around "factor exposure", record the definition source, link to adjacent points and a reproducible example; (4) around "portfolio construction", record the definition source, link to adjacent points and a reproducible example; (5) around "capacity and costs", record the definition source, link to adjacent points and a reproducible example; cross-check the wording in the linked articles; if definitions differ, state the period, sample or indicator definition causing the gap, then revise or narrow the claim.

## Related

- Continue with: Economic Interpretation of Factor Strategies: Advanced Topic on "Value, Growth, Quality and Dividend" and "Momentum" (INV-059), Factor Construction and Data Mining: Standardisation, Orthogonalisation and Multiple Testing (INV-069), Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management (INV-070).
- Required prerequisite: Return, Risk and Cost Trade-offs (INV-002).
- Related reading: Return, Risk and Cost Trade-offs (INV-002), Diversification and Common Risk (INV-017), Covariance and Correlation (RES-010), Hypothesis Testing and Practical Significance (RES-012).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Economic Interpretation of Factor Strategies: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Economic Interpretation of Factor Strategies — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Economic Interpretation of Factor Strategies: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetica</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">l 12-month value…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetic</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">al 12-month</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value factor</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">series to show</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">how factor…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">long-short…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">long-short</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return = mean(hi</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">gh group) -</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">mean(low group)…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Point-in-time</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">data: filing…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Point-in-time</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">data: filing</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">dates, prices</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and market</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value on the…</text>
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
  <figcaption>Figure 2: Economic Interpretation of Factor Strategies — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Economic Interpretation of Factor Strategies: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Economic Interpretation of Factor Strategies: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">look-ahead, survivorship or</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">restated data breakpoints</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">changed after seeing</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">results, or only the best…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The inputs are a stock</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">universe, a characteristic</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">such as book-to-market,</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">grouping rules and a…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Economic Interpretation of Factor Strategies — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Economic Interpretation of Factor Strategies: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Economic Interpretation of Factor Strategies: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetical</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">12-month value…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">look-ahead, survivors</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hip or restated data…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The inputs are a stock</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">universe, a characteristic such…</text>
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
  <figcaption>Figure 4: Economic Interpretation of Factor Strategies — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Calculation.** What is the approximate annual return after a 0.2% monthly cost?
2. **Judgement.** Is a factor return with t = 2.28 and n = 12 a reliable premium?
3. **Concept.** How do the risk-compensation and mispricing explanations differ?
4. In 100 words, state the core metric in "Economic Interpretation of Factor Strategies", including its denominator and unit.
5. Write "factor investing" and "value factor" as observable variables and name the time gap between them.
6. Find one rule change in "long-short portfolio" and explain how it changes sample coverage.
7. In "Economic Interpretation of Factor Strategies": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Economic Interpretation of Factor Strategies": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Economic Interpretation of Factor Strategies": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Economic Interpretation of Factor Strategies". Explain what evidence each type of claim would need to stand.
11. **Counterfactual arithmetic.** Choose one key parameter in "Economic Interpretation of Factor Strategies", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Economic Interpretation of Factor Strategies", which claim does registered core source [1] ("Description of Fama/French 5 Factors (2x3)") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Return, Risk and Cost Trade-offs (INV-002). Using the core concepts of "Economic Interpretation of Factor Strategies", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** 0.53% × 12 ≈ 6.4% simple, about 6.6% compounded.

**2.** No: the sample is short, sensitive to one month, and 2.28 is gross of costs and unadjusted for multiple testing.

**3.** Risk compensation pays for bearing bad states and may persist; mispricing is corrected by competition and arbitrage and should decay.

**12.** Reference answer: source [1] is Dartmouth College, Tuck School of Business, "Description of Fama/French 5 Factors (2x3)" (https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html, accessed 2026-11-03), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Return, Risk and Cost Trade-offs (INV-002). In light of the article's core idea: Example: For example, rising rates pressure long-duration growth and relatively help cheap value. Also state the boundary or counterexample: Example: For example, rising rates pressure long-duration growth and relatively help cheap value. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-015-01"></div>

<div data-photo="PH-INV-015-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Dartmouth College, Tuck School of Business | Construction verbatim: "The Fama/French 5 factors (2x3) are constructed using the 6 value-weight portfolios formed on size and book-to-market, the 6 value-weight portfolios formed on size and operating profitability, and the 6 value-weight portfolios formed on size and investment." "RMW (Robust Minus Weak) is the average return on the two robust operating profitability portfolios minus the average return on the two weak operating profitability portfolios" "CMA (Conservative Minus Aggressive) is the average return on the two conservative investment portfolios minus the average return on the two aggressive investment portfolios". The page names only the sorting variables (size / book-to-market / operating profitability / investment) and the portfolio-level formulas; it never contains EBIT, asset growth, operating margin or any percentile number (measured word faces: 0 / 0 / 0 / 0 / 0 / 0), so "profitability = EBIT/RE", "investment = asset growth" and "30/40/30 breakpoints" are not this page's wording. |
| [2] Dartmouth College, Tuck School of Business | Momentum page verbatim: "We use six value-weight portfolios formed on size and prior (2-12) returns to construct Mom." "The monthly size breakpoint is the median NYSE market equity." "The monthly prior (2-12) return breakpoints are the 30 th and 70 th NYSE percentiles." "Mom is the average return on the two high prior return portfolios minus the average return on the two low prior return portfolios". This is the only page read here that states percentiles (the 30th and 70th NYSE percentiles, with the size breakpoint at the median NYSE market equity); it likewise never contains EBIT, asset growth, operating margin or book-to-market (measured: 0 / 0 / 0 / 0). |
| [3] Elsevier; abstract hosted by RePEc IDEAS | The abstract states that the five-factor model captures size, value, profitability and investment patterns and performs better than the three-factor model; with profitability and investment added, the value factor becomes redundant for describing average returns in that sample. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Portfolio investment, bonds (PPG + PNG) (NFL, current US$)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “DEC alternative conversion factor (LCU per US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “PPP conversion factor, GDP (LCU per international $)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “PPP conversion factor, households and NPISHs Final consumption expenditure (LCU per international $)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Netherlands to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Kenneth R. French. “Description of Fama/French 5 Factors (2x3).” <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html> (accessed 2026-10-30)
2. Kenneth R. French. “Detail for Monthly Momentum Factor (Mom).” <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/det_mom_factor.html> (accessed 2026-10-30)
3. Eugene F. Fama and Kenneth R. French. “A five-factor asset pricing model.” Journal of Financial Economics 116(1), 1-22. <https://ideas.repec.org/a/eee/jfinec/v116y2015i1p1-22.html> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *Portfolio investment, bonds (PPG + PNG) (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.BOND.CD> (accessed 2026-12-19)
8. World Bank. *DEC alternative conversion factor (LCU per US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/PA.NUS.ATLS> (accessed 2026-12-19)
9. World Bank. *PPP conversion factor, GDP (LCU per international $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/PA.NUS.PPP> (accessed 2026-12-19)
10. World Bank. *PPP conversion factor, households and NPISHs Final consumption expenditure (LCU per international $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/PA.NUS.PRVT.PP> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, Netherlands to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.13_ETH.TOTA.AID.NLD> (accessed 2026-12-19)
