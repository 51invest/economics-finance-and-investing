---
lang: en
title: Macro Scenario Analysis
slug: macro-scenario-analysis
summary: "Turn a macro view into reproducible conditional paths: baseline, inflation-upside and recession cases mapped to portfolio exposures; all example numbers are hypothetical, not forecasts or advice."
---


## Problem and output

Macro scenario analysis turns a view on growth, inflation and policy into a few internally consistent, reproducible conditional paths, then asks how portfolio or company cash flows and valuations change. Outputs are a scenario table, exposure map, return range, triggers and review date. It is not a forecast or a trading instruction.

## Inputs and data requirements

- Horizon and decision: for example, a 12-month allocation review.
- Macro variables: real GDP, CPI, unemployment, the policy rate, the 10-year yield, credit spreads, exchange rates and commodity prices, with frequency, units and retrieval date.
- Starting point: latest actuals, publisher and vintage; label forecasts by source.
- Exposures: split by region, currency, industry, duration and floating-rate debt; for a company, match revenue and cost currencies.

## Assumptions

All figures are teaching assumptions, not forecasts, and are not tied to actual data for any date: a 12-month horizon; 60% global equities and 40% bonds; baseline real GDP +2.5%, CPI +2.5% year over year, policy rate 4.0%, 10-year yield 4.2% and portfolio return +6%; recession real GDP -1.0%, CPI +1.5% year over year, policy rate 2.5%, 10-year yield 3.0% and portfolio return -18%; inflation upside real GDP +0.5%, CPI +5.0% year over year, policy rate 6.0%, 10-year yield 5.2% and portfolio return -10%. This example assigns no probabilities; the expected value appears only as a worked demonstration in the steps. Against this site's published snapshot (dated 2026-10-29): `US_INFLATION_POLICY_RATE` reads 3.749% per annum for the effective federal funds rate in 2026-09, and `US_TREASURY_YIELD_CURVE` averages 4.989% for September 2026 on the 10-year Treasury with a latest reading of 4.98%. The baseline's 4.0% sits 0.25 points above the 3.749% reading, while its 4.2% sits about 0.79 points below the September daily average of 4.989% (0.78 points below the latest 4.98% reading); they demonstrate scenario mapping only and must not be read as current market conditions — anchoring the scenario to real starting values means substituting the snapshot readings and rewriting the whole example.

## Steps

1. State the decision and horizon.
2. Build the baseline from latest actuals and public projections; record publisher, date and assumptions [1][2].
3. Build two or three alternatives and check consistency: nominal GDP growth should be close to real GDP growth plus the GDP deflator; the policy-rate path should not contradict the growth and inflation story; credit spreads should match recession depth.
4. Map exposures by region, currency, rate and credit sensitivity; document elasticities.
5. Calculate first-round impacts, then policy responses, defaults and liquidity; report a range, not a point.
6. Assign probabilities only with evidence; explain subjectivity and compute expected value under `Σp = 1`.
7. Set triggers: CPI 1 percentage point above baseline, a 50 basis point policy move or a 200 basis point spread widening.

Formula: `E(r) = Σ p_i × r_i`, with `Σ p_i = 1`. If the probabilities are 50%, 30% and 20% for returns of +6%, -18% and -10%, then `E(r) = 0.5×6% + 0.3×(-18%) + 0.2×(-10%) = -4.4%`, the weighted value under those subjective probabilities.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-006-chain-title fig-inv-006-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-006-chain-title">Macro Scenario Analysis: three-stage chain</title>
    <desc id="fig-inv-006-chain-desc">Name the decision: Horizon and decision maker; Map exposures: Region, currency, rates, credit; Set triggers: CPI, policy rate, credit spreads</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Name the decision</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Horizon and decision maker</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Map exposures</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Region, currency, rates, credit</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Set triggers</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">CPI, policy rate, credit spreads</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Macro Scenario Analysis — Name the decision → Map exposures → Set triggers. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

The value lies in exposure and fragility, not a precise point. The baseline shows what happens if assumptions hold; alternatives show what would flip the result. The Federal Reserve calls its stress-test scenarios hypothetical, not economic forecasts; the IMF calls projection conditions working hypotheses [1][2]. The -18% to +6% range is therefore closer to the method's purpose than -4.4%; a substantial repricing of probabilities can flip the sign. Also ask whether correlations rise and liquidity disappears in stress.

## Failure conditions

- only GDP changes while inflation, policy rates and credit spreads contradict one another
- the baseline has no retrieval date or vintage, so it cannot be recomputed
- scenario probabilities are presented as objective frequencies, creating false precision
- only first-round effects are calculated, ignoring policy responses, defaults and liquidity
- exposures are split by country of registration rather than by revenue and cost currency, double-counting them
- only one downside scenario is built and stagflation is missing
- the scenario output is treated as a forecast or a trade recommendation

## Verification

1. Recompute nominal GDP from real GDP and inflation.
2. Check the policy-rate path against the growth and inflation narrative.
3. Compare the direction and size of impacts with historical or out-of-sample episodes.
4. Vary the elasticities, the probabilities and the starting point one at a time and check whether the conclusion still holds.
5. Ask another person to reproduce the portfolio return from the input table alone.

## Reproduction

The scenario table should list scenario name, horizon, optional probability, GDP, CPI, policy rate, 10-year yield, credit spread, equity and bond returns, portfolio return, assumptions, sources and retrieval date, plus an exposure table and formulas. If no probabilities are assigned, state that no expected value is calculated.

<!-- kp-supplement:start -->
## Knowledge-point review

### growth and inflation

**Definition**: Growth affects earnings, jobs and risk appetite, while inflation affects costs, rates and valuation; their combination defines the macro regime.

**Mechanism**: Strong growth with mild inflation usually helps risk assets, while weak growth with high inflation squeezes margins and valuations and limits policy.

**Example**: For example, firm demand with moderate wage growth can lift profits, while an energy shock raises costs at the same time.

**Boundary**: Growth and inflation are not single numbers; leading indicators, base effects, regions and distribution differ, and markets may already price them.

### policy and credit

**Definition**: Policy works through rates, fiscal, regulatory and industrial tools, while credit channels funds to the real economy via loans, bonds and shadow banking.

**Mechanism**: Easing lowers funding costs and expands credit but can build leverage and asset prices; tightening compresses demand and refinancing.

**Example**: For example, rate cuts and credit expansion boost property and investment, then tighter regulation makes leveraged firms struggle to refinance.

**Boundary**: Policy is not one-way stimulus; lags, weak transmission and credit divergence make effects uneven, and credibility and debt limit space.

### liquidity

**Definition**: Liquidity is the ability to sell an asset quickly without a large discount, and also the abundance of funding and market depth.

**Mechanism**: Market liquidity affects spreads and impact costs, funding liquidity affects refinancing and leverage, and both often deteriorate together under stress.

**Example**: For example, small-cap shares trade thinly and face wider spreads and deep discounts in a crisis.

**Boundary**: Liquidity is not constant; central-bank easing can improve funding without rescuing a stock, and the illusion of liquidity vanishes at turning points.

### economic and market cycles

**Definition**: Cycles are expansions and contractions of the economy, earnings, credit and valuation around trend, with different lengths and drivers.

**Mechanism**: They transmit through inventories, capex, credit and sentiment; assets differ in sensitivity to early, mid and late cycle.

**Example**: For example, early-cycle rate cuts and easier credit help property and small caps, while late-cycle inflation pressures long-duration assets.

**Boundary**: Cycles are not regular pendulums; length, policy and structure differ each time, mechanical historical mapping misleads, and markets anticipate or overshoot.

### scenarios and market reaction

**Definition**: Scenario analysis defines plausible combinations of growth, inflation, policy and risk, tracing cash flow and valuation rather than one point forecast.

**Mechanism**: Scenarios need probabilities, triggers and how much is priced; the same data can produce different reactions under different growth-inflation mixes.

**Example**: For example, above-expected inflation with weak growth may hurt both stocks and bonds as stagflation risk rises.

**Boundary**: Scenarios are not forecasts; probabilities are subjective, tails and feedback change paths, and reactions depend on positioning, liquidity and narrative.
### Data and institutional check: macro scenarios

Before using "macro scenarios" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns stress testing.

Third, the institutional boundary. scenario assumptions is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: macro scenarios

Learning "macro scenarios" should not stop at a definition. The real exercise is to separate it from "stress testing": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "scenario assumptions" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of macro scenarios still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind stress testing reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "macro scenarios" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "stress testing" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: growth and inflation, policy and credit, liquidity

| Check | Question | Failure signal |
| --- | --- | --- |
| growth and inflation | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| policy and credit | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| liquidity | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (INV-M03)

This module registers 5 knowledge points: growth and inflation; policy and credit; liquidity; economic and market cycles; scenarios and market reaction. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- growth and inflation (linked articles: INV-006, INV-028, INV-038): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- policy and credit (linked articles: INV-006, INV-028, INV-038): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- liquidity (linked articles: INV-006, INV-028, INV-038): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- economic and market cycles (linked articles: INV-006, INV-028, INV-038): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- scenarios and market reaction (linked articles: INV-006, INV-028, INV-038): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

### Knowledge check record (INV-M03)

For each point below, record the definition source, its link to neighbouring points and one reproducible example, then compare wording across the linked articles (INV-006, INV-028, INV-038, INV-006, INV-028, INV-038). If the wording differs, state whether the gap comes from period, sample or indicator definition before revising the text or narrowing the claim, and keep the record for the next update. Steps: (1) around "growth and inflation", record the definition source, link to adjacent points and a reproducible example; (2) around "policy and credit", record the definition source, link to adjacent points and a reproducible example; (3) around "liquidity", record the definition source, link to adjacent points and a reproducible example; (4) around "economic and market cycles", record the definition source, link to adjacent points and a reproducible example; (5) around "scenarios and market reaction", record the definition source, link to adjacent points and a reproducible example; cross-check the wording in the linked articles; if definitions differ, state the period, sample or indicator definition causing the gap, then revise or narrow the claim.

## Related

- Continue with: Macro Scenario Analysis: Case Study on "Growth and Inflation" and "Policy Credibility" (INV-056), Macro Scenarios and Asset Allocation: Growth, Inflation and Interest-Rate Quadrants (INV-064).
- Required prerequisite: Building an Investment Research Process (INV-005).
- Related reading: Return, Risk and Cost Trade-offs (INV-002), Frequency and Time Alignment (RES-003), Seasonal Adjustment and Revisions (RES-004).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Macro Scenario Analysis: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Macro Scenario Analysis — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Macro Scenario Analysis: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Turn a macro</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">view into reprodu…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Turn a macro</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">view into</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reproducible</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prerequisiteal</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">paths: baseline…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The scenario…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The scenario</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">table should</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">list scenario</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">name, horizon…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Horizon and</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">risk: for example…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Horizon and</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risk: for</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">example, a</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">12-month allocat</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ion review.…</text>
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
  <figcaption>Figure 2: Macro Scenario Analysis — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Macro Scenario Analysis: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Macro Scenario Analysis: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">only GDP changes while</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">inflation, policy rates and</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">credit spreads contradict</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">one another the baseline…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Macro scenario analysis</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">turns a view on growth,</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">inflation and policy into a</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">few internally consistent…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Macro Scenario Analysis — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Macro Scenario Analysis: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Macro Scenario Analysis: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Turn a macro view</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">into reproducible…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">only GDP changes</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">while inflation…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Macro scenario analysis turns a</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">view on growth, inflation and…</text>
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
  <figcaption>Figure 4: Macro Scenario Analysis — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="snap-inv-006-major-economies-cpi-5-en-t snap-inv-006-major-economies-cpi-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="snap-inv-006-major-economies-cpi-5-en-t">Consumer price inflation in major economies (2015–2026)</title>
<desc id="snap-inv-006-major-economies-cpi-5-en-d">Monthly CPI inflation for the United States, Japan, China and the United Kingdom from BIS long CPI statistics and for the euro area from ECB HICP; each series keeps its national definition.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,202.0 44.7,201.1 47.5,201.8 50.2,203.4 52.9,201.3 55.7,199.2 58.4,198.6 61.1,198.3 63.9,201.3 66.6,198.6 69.3,194.3 72.1,191.3 74.8,183.0 77.5,187.6 80.3,189.7 83.0,186.2 85.7,187.6 88.5,187.8 91.2,190.0 93.9,187.0 96.7,181.8 99.4,179.5 102.1,178.8 104.9,173.8 107.6,168.3 110.3,165.2 113.1,169.9 115.8,172.2 118.5,176.4 121.3,179.6 124.0,178.3 126.7,175.6 129.5,171.8 132.2,174.3 134.9,172.2 137.7,173.4 140.4,173.9 143.2,172.1 145.9,170.1 148.6,168.8 151.4,164.4 154.1,163.5 156.8,162.5 159.6,165.7 162.3,171.2 165.0,168.0 167.8,172.5 170.5,176.0 173.2,180.6 176.0,181.0 178.7,176.6 181.4,174.9 184.2,177.5 186.9,179.4 189.6,177.3 192.4,178.1 195.1,178.6 197.8,177.9 200.6,174.1 203.3,171.1 206.0,168.5 208.8,170.5 211.5,180.8 214.2,196.5 217.0,199.3 219.7,192.4 222.4,188.0 225.2,183.8 227.9,183.0 230.6,185.4 233.4,185.5 236.1,183.1 238.8,182.6 241.6,179.0 244.3,166.8 247.0,146.7 249.8,135.9 252.5,130.7 255.2,131.1 258.0,132.6 260.7,130.8 263.4,120.0 266.2,112.3 268.9,109.4 271.6,103.6 274.4,98.5 277.1,89.8 279.8,93.5 282.6,89.3 285.3,83.1 288.0,90.0 290.8,93.4 293.5,94.2 296.2,100.2 299.0,108.4 301.7,116.9 304.4,117.5 307.2,122.4 309.9,136.0 312.6,136.7 315.4,148.2 318.1,162.2 320.8,159.5 323.6,153.2 326.3,152.7 329.1,158.7 331.8,160.0 334.5,157.2 337.3,160.6 340.0,159.8 342.7,155.6 345.5,157.2 348.2,158.3 350.9,162.2 353.7,163.2 356.4,167.9 359.1,169.1 361.9,167.0 364.6,165.1 367.3,163.3 370.1,161.8 372.8,164.1 375.5,169.7 378.3,170.8 381.0,170.2 383.7,166.1 386.5,165.7 389.2,162.9 391.9,161.7 394.7,165.3 397.4,166.0 400.1,169.8 402.9,169.4 405.6,158.5 408.3,151.3 411.1,145.6 413.8,154.9 416.5,157.1 419.3,156.7 422.0,152.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,168.8 44.7,171.9 47.5,170.4 50.2,191.9 52.9,193.4 55.7,196.3 58.4,197.8 61.1,199.3 63.9,200.8 66.6,197.8 69.3,197.8 72.1,199.3 74.8,202.3 77.5,197.8 80.3,200.8 83.0,203.7 85.7,206.7 88.5,205.2 91.2,206.7 93.9,208.2 96.7,206.7 99.4,199.3 102.1,193.4 104.9,196.3 107.6,194.8 110.3,197.8 113.1,199.3 115.8,196.3 118.5,194.9 121.3,194.9 124.0,194.8 126.7,191.9 129.5,191.9 132.2,197.8 134.9,193.4 137.7,187.5 140.4,183.0 143.2,181.5 145.9,186.0 148.6,193.4 151.4,191.9 154.1,191.9 156.8,189.0 159.6,184.6 162.3,186.1 165.0,183.1 167.8,190.5 170.5,197.9 173.2,197.9 176.0,197.9 178.7,193.5 181.4,189.0 184.2,192.0 186.9,192.0 189.6,193.5 192.4,196.4 195.1,197.9 197.8,197.9 200.6,193.5 203.3,190.6 206.0,190.6 208.8,193.5 211.5,193.5 214.2,197.9 217.0,197.9 219.7,199.3 222.4,197.9 225.2,200.8 227.9,203.7 230.6,208.0 233.4,213.8 236.1,215.3 238.8,209.5 241.6,208.0 244.3,206.6 247.0,215.3 249.8,211.0 252.5,206.6 255.2,203.7 258.0,205.2 260.7,197.9 263.4,199.3 266.2,193.5 268.9,190.5 271.6,195.0 274.4,187.7 277.1,184.8 279.8,168.5 282.6,168.6 285.3,170.1 288.0,167.3 290.8,162.9 293.5,161.6 296.2,152.8 299.0,151.4 301.7,148.5 304.4,144.2 307.2,158.9 309.9,157.6 312.6,156.4 315.4,159.4 318.1,158.0 320.8,158.1 323.6,159.7 326.3,161.3 329.1,157.3 331.8,163.0 334.5,167.3 337.3,173.0 340.0,164.4 342.7,166.0 345.5,167.6 348.2,164.8 350.9,164.9 353.7,165.0 356.4,161.0 359.1,167.9 361.9,170.9 364.6,162.7 367.3,153.1 370.1,149.1 372.8,154.5 375.5,154.7 378.3,153.5 381.0,153.7 383.7,156.4 386.5,159.3 389.2,163.5 391.9,163.4 394.7,165.1 397.4,174.5 400.1,181.2 402.9,183.7 405.6,182.5 408.3,183.9 411.1,181.3 413.8,178.7 416.5,176.1 419.3,176.2 422.0,173.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,189.1 44.7,180.0 47.5,180.0 50.2,178.7 52.9,182.6 55.7,181.3 58.4,178.6 61.1,174.7 63.9,180.0 66.6,183.9 69.3,181.2 72.1,178.7 74.8,176.1 77.5,170.8 80.3,169.5 83.0,169.5 85.7,173.5 88.5,174.8 91.2,176.1 93.9,181.4 96.7,173.5 99.4,170.8 102.1,169.6 104.9,173.5 107.6,166.9 110.3,190.5 113.1,189.2 115.8,185.3 118.5,179.9 121.3,181.3 124.0,182.7 126.7,178.7 129.5,181.3 132.2,178.6 134.9,179.9 137.7,178.6 140.4,183.9 143.2,165.4 145.9,176.1 148.6,180.1 151.4,181.4 154.1,180.1 156.8,177.4 159.6,173.4 162.3,170.8 165.0,169.5 167.8,173.5 170.5,177.5 173.2,178.8 176.0,181.5 178.7,172.0 181.4,168.0 184.2,162.8 186.9,162.7 189.6,161.4 192.4,161.4 195.1,158.8 197.8,149.4 200.6,139.9 203.3,139.9 206.0,127.8 208.8,130.4 211.5,141.5 214.2,155.0 217.0,168.5 219.7,168.4 222.4,165.7 225.2,169.7 227.9,179.0 230.6,194.6 233.4,207.7 236.1,198.6 238.8,203.7 241.6,206.4 244.3,197.2 247.0,189.3 249.8,181.3 252.5,185.3 255.2,189.3 258.0,193.2 260.7,195.8 263.4,182.7 266.2,169.5 268.9,182.7 271.6,190.5 274.4,190.5 277.1,183.9 279.8,174.7 282.6,174.6 285.3,168.3 288.0,165.7 290.8,168.3 293.5,164.4 296.2,173.5 299.0,180.0 301.7,177.4 304.4,173.6 307.2,187.8 309.9,191.7 312.6,199.5 315.4,198.2 318.1,200.8 320.8,204.7 323.6,199.5 326.3,200.8 329.1,203.4 331.8,207.3 334.5,204.7 337.3,211.2 340.0,191.7 342.7,199.5 345.5,196.9 348.2,196.9 350.9,198.2 353.7,194.3 356.4,193.0 359.1,195.6 361.9,196.9 364.6,198.2 367.3,199.5 370.1,194.3 372.8,209.9 375.5,202.1 378.3,202.1 381.0,202.1 383.7,199.5 386.5,200.8 389.2,206.0 391.9,204.7 394.7,191.7 397.4,190.4 400.1,198.2 402.9,183.9 405.6,187.8 408.3,185.2 411.1,185.2 413.8,187.8 416.5,194.3 419.3,190.4 422.0,189.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,208.6 44.7,204.7 47.5,202.1 50.2,198.2 52.9,193.0 55.7,194.3 58.4,193.0 61.1,195.6 63.9,198.2 66.6,195.6 69.3,199.5 72.1,198.2 74.8,196.9 77.5,202.1 80.3,200.8 83.0,204.7 85.7,202.1 88.5,199.5 91.2,198.2 93.9,198.2 96.7,195.6 99.4,194.3 102.1,193.0 104.9,186.5 107.6,178.7 110.3,174.8 113.1,181.3 115.8,176.1 118.5,182.6 121.3,183.9 124.0,183.9 126.7,181.3 129.5,180.0 132.2,182.6 134.9,181.3 137.7,183.9 140.4,183.9 143.2,186.5 145.9,182.6 148.6,185.2 151.4,174.8 154.1,174.8 156.8,172.2 159.6,173.5 162.3,173.5 165.0,170.9 167.8,176.1 170.5,181.3 173.2,182.6 176.0,181.3 178.7,182.6 181.4,178.7 184.2,185.2 186.9,183.9 189.6,187.8 192.4,187.8 195.1,190.4 197.8,191.7 200.6,187.8 203.3,183.9 206.0,182.6 208.8,185.2 211.5,191.7 214.2,196.9 217.0,199.5 219.7,196.9 222.4,195.6 225.2,203.4 227.9,204.7 230.6,204.7 233.4,204.7 236.1,204.7 238.8,189.1 241.6,189.1 244.3,183.9 247.0,180.0 249.8,174.8 252.5,176.1 255.2,172.2 258.0,161.8 260.7,156.6 263.4,147.5 266.2,137.1 268.9,135.8 271.6,134.5 274.4,124.1 277.1,104.7 279.8,103.4 282.6,95.6 285.3,89.1 288.0,85.2 290.8,82.6 293.5,72.2 296.2,63.1 299.0,69.6 301.7,81.3 304.4,89.1 307.2,90.4 309.9,111.1 312.6,111.1 315.4,121.5 318.1,129.3 320.8,131.9 323.6,133.2 326.3,144.9 329.1,163.1 331.8,169.6 334.5,163.1 337.3,164.4 340.0,167.0 342.7,169.6 345.5,169.6 348.2,167.0 350.9,168.3 353.7,167.0 356.4,172.2 359.1,178.7 361.9,174.8 364.6,172.2 367.3,169.6 370.1,168.3 372.8,170.9 375.5,172.2 378.3,172.2 381.0,176.1 383.7,174.8 386.5,174.8 389.2,174.8 391.9,172.2 394.7,173.5 397.4,174.8 400.1,178.7 402.9,176.1 405.6,167.0 408.3,161.8 411.1,159.2 413.8,164.4 416.5,163.1 419.3,159.2 422.0,151.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,196.9 44.7,200.8 47.5,200.8 50.2,203.4 52.9,199.5 55.7,200.8 58.4,199.5 61.1,199.5 63.9,202.1 66.6,202.1 69.3,198.2 72.1,198.2 74.8,198.2 77.5,196.9 80.3,194.3 83.0,196.9 85.7,196.9 88.5,195.6 91.2,193.0 93.9,193.0 96.7,189.1 99.4,189.1 102.1,186.5 104.9,180.1 107.6,176.0 110.3,170.9 113.1,171.0 115.8,165.8 118.5,163.3 121.3,165.9 124.0,167.2 126.7,163.5 129.5,162.2 132.2,162.3 134.9,159.8 137.7,162.5 140.4,162.4 143.2,165.2 145.9,169.1 148.6,169.2 151.4,169.4 154.1,169.4 156.8,168.1 159.6,167.0 162.3,169.6 165.0,169.6 167.8,171.0 170.5,173.5 173.2,177.1 176.0,177.3 178.7,176.0 181.4,173.7 184.2,175.0 186.9,175.0 189.6,175.0 192.4,177.6 195.1,177.6 197.8,181.3 200.6,182.6 203.3,183.8 206.0,177.6 208.8,178.9 211.5,181.4 214.2,189.9 217.0,193.6 219.7,192.4 222.4,186.3 225.2,198.4 227.9,193.6 230.6,191.2 233.4,196.0 236.1,192.4 238.8,191.2 241.6,194.8 244.3,191.2 247.0,181.6 249.8,173.3 252.5,168.5 255.2,174.6 258.0,158.9 260.7,161.5 263.4,147.2 266.2,134.0 268.9,130.6 271.6,130.5 274.4,121.0 277.1,109.3 279.8,84.0 282.6,83.5 285.3,78.2 288.0,70.1 290.8,73.3 293.5,69.0 296.2,56.7 299.0,62.4 301.7,64.2 304.4,70.8 307.2,65.0 309.9,69.9 312.6,88.2 315.4,87.9 318.1,97.3 320.8,111.7 323.6,114.2 326.3,114.7 329.1,141.1 331.8,149.5 334.5,149.7 337.3,148.4 340.0,156.1 342.7,159.5 345.5,169.9 348.2,175.1 350.9,175.1 353.7,172.0 356.4,171.1 359.1,179.1 361.9,171.3 364.6,167.3 367.3,167.4 370.1,162.3 372.8,164.5 375.5,166.6 378.3,155.1 381.0,157.1 383.7,154.3 386.5,150.3 389.2,152.4 391.9,151.4 394.7,158.5 397.4,157.7 400.1,161.5 402.9,161.6 405.6,158.0 408.3,164.1 411.1,163.2 413.8,167.1 416.5,164.3 419.3,160.7 422.0,156.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">12.1 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.1 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2015-01</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026-09</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">United States</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Japan</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">China</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Euro area</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">United Kingdom</text>
</svg>
  <figcaption>Figure 5: Consumer price inflation in major economies (2015–2026). Unit: %; sample: 140 monthly observations from 2015-01 to 2026-09; Source: BIS long CPI statistics and the European Central Bank HICP, see source [12] [13]; reproducible data table: data/snapshots/2026-11-04/major-economies-cpi.json.</figcaption>
</figure>

## Exercises

1. **Concept.** Why is a stress-test scenario not a forecast?
2. **Calculation.** With probabilities of 50%, 30% and 20% for returns of +6%, -18% and -10%, what is the expected return?
3. **Applicability.** A company earns 40% of revenue in Europe and pays costs in dollars. Besides U.S. GDP, which variable matters?
4. In 100 words, state the core metric in "Macro Scenario Analysis", including its denominator and unit.
5. Write "macro scenarios" and "stress testing" as observable variables and name the time gap between them.
6. Find one rule change in "scenario assumptions" and explain how it changes sample coverage.
7. In "Macro Scenario Analysis": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Macro Scenario Analysis": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Macro Scenario Analysis": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Source check.** Return to source [1], 2026 Stress Test Scenarios, and locate one checkable fact about "macro scenarios" used in "Macro Scenario Analysis". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
11. **Transfer.** Apply the mechanism of "macro scenarios" from "Macro Scenario Analysis" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
12. **Source check (advanced).** In "Macro Scenario Analysis", which claim does registered core source [1] ("2026 Stress Test Scenarios") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Building an Investment Research Process (INV-005). Using the core concepts of "Macro Scenario Analysis", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** It is a conditional path under stated assumptions, used to test fragility, and makes no claim about true probabilities.

**2.** `0.5×6% + 0.3×(-18%) + 0.2×(-10%) = -4.4%`, the weighted value under those subjective probabilities.

**3.** The euro/dollar exchange rate and European demand; the rate affects revenue translation and relative competitiveness.

**12.** Reference answer: source [1] is Board of Governors of the Federal Reserve System, "2026 Stress Test Scenarios" (https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Building an Investment Research Process (INV-005). In light of the article's core idea: Example: For example, firm demand with moderate wage growth can lift profits, while an energy shock raises costs at the same time. Also state the boundary or counterexample: Example: For example, firm demand with moderate wage growth can lift profits, while an energy shock raises costs at the same time. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [3][4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-006-01"></div>

<div data-photo="PH-INV-006-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | The Federal Reserve's 2026 stress test scenarios, published February 4, 2026, run from Q1 2026 to Q1 2029 and include a baseline, a severely adverse scenario and a global market shock; the document states that these hypothetical scenarios are not economic forecasts. |
| [2] International Monetary Fund | IMF WEO projections rest on explicit assumptions, such as paths for real effective exchange rates, established policies and oil prices; the page describes these assumptions as working hypotheses rather than forecasts. |
| [3] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [4] CFA Institute | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Energy intensity level of primary energy (MJ/$2021 PPP GDP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Japan Government to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, WFP to Cambodia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Japan to Mozambique (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, WFP to Malawi (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] Bank for International Settlements | Used to check monthly CPI inflation for the United States, Japan, China and the United Kingdom; each series keeps its national definition. |
| [13] European Central Bank | Used to check euro-area HICP monthly inflation; the HICP basket is not item-by-item comparable with national CPIs. |

## Sources

1. Board of Governors of the Federal Reserve System. “2026 Stress Test Scenarios.” <https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm> (accessed 2026-10-30)
2. International Monetary Fund. “World Economic Outlook (WEO) Database: Assumptions and Data Conventions.” <https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions> (accessed 2026-10-30)
3. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
4. CFA Institute. *Research and standards*. CFA Institute. <https://www.cfainstitute.org/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *Energy intensity level of primary energy (MJ/$2021 PPP GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.EGY.PRIM.PP.KD> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, Japan Government to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_ETH.TOTA.AID.JPN> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, WFP to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_KHM.TOTA.AID.WFP> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, Japan to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_MOZ.TOTA.AID.JPN> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, WFP to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_MWI.TOTA.AID.WFP> (accessed 2026-12-19)
12. Bank for International Settlements. *Consumer price indices (CPIs) — BIS statistics*. Bank for International Settlements. <https://www.bis.org/statistics/cpi.htm> (accessed 2026-11-04)
13. European Central Bank. *Harmonised Index of Consumer Prices (HICP) — annual rate of change*. European Central Bank. <https://www.ecb.europa.eu/stats/macroeconomic_and_sectoral/hicp/html/index.en.html> (accessed 2026-11-04)
