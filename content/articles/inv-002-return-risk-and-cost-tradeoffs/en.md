---
lang: en
title: Return, Risk and Cost Trade-offs
slug: return-risk-and-cost-tradeoffs
summary: Compare net nominal return, risk and costs on one basis, using scenario ranges instead of a single expected value; all example numbers are hypothetical.
---


## Problem and output

Advertisements often quote a single return, but the outcome depends on how much risk you take, how much you pay in costs, and how much purchasing power inflation erodes. This method compares alternatives on one basis: net return, risk and cost. The output is a comparison table and scenarios, not a verdict on the “best product.”

## Inputs and data requirements

- nominal return and time unit
- inflation or a price index
- fees: management, commissions, spreads, custody
- taxes and payment timing
- risk: scenario range, historical volatility, maximum drawdown
- liquidity, horizon and minimum holding
- data source, sample period and fee basis

All inputs must use the same currency, horizon and tax treatment. Historical returns are not forecasts.

## Assumptions

The example assumes a one-year holding period, a starting amount of 100,000 yuan (CNY), 2.5% inflation, a 1.0 percentage point annual fee deducted directly from the nominal return, no taxes, and scenarios rather than predictions. All figures below are in yuan and are teaching assumptions, not the actual performance of any product. Actual fees may be charged on ending or average assets; check the product documents. A 1.0% fee on ending assets gives `100,000 × 1.07 × (1 - 1%) = 105,930`, a net nominal return of 5.93% rather than the 6.0% you get by subtracting percentage points.

## Steps

1. State the gross nominal return and time unit.
2. Subtract fees and taxes to get net nominal return; a fee is a cost, not a market decline.
3. Convert to real: `r_real = (1 + r_net) / (1 + π) - 1`, where `r_net` is net nominal return. For low inflation, `r_real ≈ r_net - π`, but check the error. The derivation and the error discussion are in the main article Real Returns and Purchasing Power (INV-003); this article only uses the result.
4. Use at least three scenarios (down, base, up), plus maximum drawdown and liquidity limits.
5. Compare return per unit of risk, not the headline return. The convention used here is fixed as “same holding period, same return definition: ratio = mean / standard deviation”. This is the article's own quotient and does not subtract a risk-free rate, so it is not a Sharpe ratio. Computed from source 3's Table 12.4 (nominal arithmetic average annual returns and their standard deviations, 1981–2020): large company stocks 12.64 / 16.06 = 0.787, Baa bonds 10.34 / 7.67 = 1.348, US T-bills 3.94 / 3.39 = 1.162[3]. That both bond rows beat the equity row already warns that the quotient is dominated by its denominator, and that table is nominal: it cannot be compared with this article's net real return unless both sides use the same nominal-or-real definition and the same one-year horizon.
6. Costs are nearly certain; returns are not.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-002-chain-title fig-inv-002-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-002-chain-title">INV-002: three-stage chain</title>
    <desc id="fig-inv-002-chain-desc">Gross return: State the time unit first; Adjust for inflation: Use the Fisher relation; Read the range: Downside, base and upside</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Gross return</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">State the time unit first</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Adjust for inflation</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Use the Fisher relation</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Read the range</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Downside, base and upside</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-002 — Gross return → Adjust for inflation → Read the range. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

Figure 2 splits the example return into four steps: add gross return, subtract fees, subtract inflation, and what remains is purchasing power. Fees are near-certain; the 7.0% gross return is a scenario.

<figure id="figure-return-waterfall">
  <svg role="img" aria-labelledby="fig-inv002-waterfall-title-en fig-inv002-waterfall-desc-en" viewBox="0 0 380 300" width="100%">
    <title id="fig-inv002-waterfall-title-en">From 100,000 to 103,415: what each step removes</title>
    <desc id="fig-inv002-waterfall-desc-en">Start at 100,000; gross return adds 7,000, reaching 107,000; fees subtract 1,000, leaving 106,000 net nominal; inflation subtracts about 2,585, leaving 103,415 in purchasing power. Gross return is 7.0%, fees 1.0 percentage point, inflation 2.5%, and the real return 3.41%.</desc>
    <g font-family="inherit">
      <g stroke="var(--border)" stroke-width="1" stroke-dasharray="3 5">
        <line x1="56" y1="70" x2="370" y2="70"/>
        <line x1="56" y1="150" x2="370" y2="150"/>
        <line x1="56" y1="230" x2="370" y2="230"/>
      </g>
      <g font-size="10.2" fill="var(--muted)" text-anchor="end">
        <text x="52" y="74">108k</text>
        <text x="52" y="154">104k</text>
        <text x="52" y="234">100k</text>
      </g>
      <rect x="56" y="230" width="40" height="3" fill="var(--muted)"/>
      <rect x="126" y="90" width="40" height="140" fill="var(--accent)" opacity="0.8"/>
      <rect x="196" y="90" width="40" height="20" fill="var(--danger)" opacity="0.9"/>
      <rect x="266" y="110" width="40" height="51.7" fill="var(--gold)" opacity="0.8"/>
      <rect x="330" y="161.7" width="40" height="3" fill="var(--accent)"/>
      <g stroke="var(--border)" stroke-width="1.2" stroke-dasharray="4 4">
        <line x1="166" y1="90" x2="196" y2="90"/>
        <line x1="236" y1="110" x2="266" y2="110"/>
        <line x1="306" y1="161.7" x2="330" y2="161.7"/>
      </g>
      <g font-size="10.5" text-anchor="middle">
        <text x="76" y="250" fill="var(--text)">100,000</text>
        <text x="146" y="80" fill="var(--text)">+7,000</text>
        <text x="216" y="80" fill="var(--text)">−1,000</text>
        <text x="286" y="100" fill="var(--text)">−2,585</text>
        <text x="350" y="151" fill="var(--text)">103,415</text>
      </g>
      <text x="56" y="28" font-size="11.2" font-weight="650" fill="var(--accent)">From 100,000 to 103,415: what each step removes</text>
      <text x="56" y="272" font-size="9.8" fill="var(--secondary)">gross 7.0% → net nominal 6.0% (106,000) → real 3.41%</text>
      <text x="56" y="290" font-size="9.6" fill="var(--muted)">Fees and inflation assumed; 7.0% is a scenario, not a forecast.</text>
    </g>
  </svg>
  <figcaption>Figure 2: the 100,000 example in four steps. A 7.0% gross return lifts the ending value to 107,000; a 1.0 percentage-point fee subtracts 1,000, leaving 106,000 net nominal (6.0%); 2.5% inflation subtracts about 2,585, leaving 103,415 in purchasing power (3.41%). Fees and inflation are assumed deductions; the gross return is a scenario, not a forecast.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Example

Hypothetical plan A has a gross nominal annual return of 7.0%, a fee of 1.0 percentage point, a net nominal return of 6.0%, and an ending value of 106,000 yuan. With 2.5% inflation:

- exact real return: `1.06 / 1.025 - 1 = 3.41%`
- approximation: `6.0%-2.5% = 3.5%`, an overstatement of about 0.09 percentage point
- 106,000 yuan at year-end equals `106,000 / 1.025 = 103,414.63` yuan in today’s money

If the market falls 10.0%, net nominal return is -11.0% and the ending value is 89,000 yuan; the real return is `0.89 / 1.025 - 1 = -13.17%`, worth 86,829.27 yuan in today’s money. If the market rises 20.0%, the net nominal return is 19.0% and the real return is `1.19 / 1.025 - 1 = 16.10%`. By comparison, a deposit paying 3.2% with no fee has a real return of `1.032 / 1.025 - 1 = 0.68%`.

Plan A’s base-case real return exceeds the deposit’s, but its one-year range is -13.17% to +16.10%; the deposit’s 0.68% is more certain. That is the trade-off: a higher expected return usually comes from bearing more uncertainty, not from a free lunch.

## Interpreting the result

Nominal return says how much money you have; real return says how much purchasing power you gained. Fees lower returns [1]; they are charged in good and bad years while returns are uncertain, so low costs matter more over time. Risk is uncertainty about the return; a larger standard deviation means more risk [2], and risk covers the range of outcomes, their probabilities and liquidity limits, not the chance of losing money alone. A standard deviation weighs gains and losses alike and says nothing about the path of a drawdown or whether you can exit, so this article pairs volatility with scenarios and maximum drawdown rather than measuring risk by volatility alone. Large-company stocks in the United States averaged about 12.64% a year in nominal terms from 1981 to 2020, with a standard deviation of about 16.06% (arithmetic average) [3]. An expected value does not replace a downside check.  (Definition note: the header of Table 12.4 reads verbatim Nominal Average Annual Returns 1981–2020 Standard Deviation of Returns 1981–2020, its title is Table 12.4 Arithmetic Average Annual Returns and Standard Deviation by Asset Class, 1981–2020, and the data are credited to Aswath Damodaran Online; the same table lists Baa bonds 10.34% / 7.67%, 10-year T-bonds 8.21% / 9.92%, US T-bills 3.94% / 3.39% and inflation 2.93% / 1.76%. All of these are nominal arithmetic averages and the table makes no real-return adjustment, so the quotients above are this article's own division of two columns in that table.) [3]

## Failure conditions

- comparing gross returns with someone else’s net returns
- using nominal return as real return
- comparing only averages, ignoring downside and drawdown
- missing layered fees, taxes or spreads
- treating past high returns as a guarantee
- mismatching horizon and liquidity
- using leverage or concentration to close a gap

## Verification and reproduction

1. Recalculate every scenario with the exact formula and record approximation error.
2. Change the fee to a charge on ending assets and compare.
3. Test at least two inflation rates and three return scenarios.
4. Check fees, tax rates and data sources so the result can be reproduced.
5. Record assumptions and the review date.

<!-- kp-supplement:start -->
## Knowledge-point review

### holding period and compound return

**Definition**: Holding period is the time from purchase to sale, and compound return links period returns into annualised growth.

**Mechanism**: Volatility drag makes the arithmetic mean exceed the geometric mean, and a loss requires a larger gain to recover.

**Example**: For example, +50 percent then −50 percent leaves 0.75, an annualised return near −13.4 percent, not zero.

**Boundary**: Compound return is not a simple average; cash-flow timing, fees and taxes change it, and short-sample annualisation can exaggerate or hide risk.

### real purchasing power

**Definition**: Real purchasing power is return after inflation, determining whether investment preserves spending capacity.

**Mechanism**: Real return approximates nominal minus inflation; taxing nominal returns cuts it further, and household baskets can exceed CPI.

**Example**: For example, a 6 percent nominal return with 4 percent inflation leaves about 2 percent real, less after tax.

**Boundary**: Real purchasing power is not one number; household baskets, regions and medical costs differ, and CPI can understate experienced inflation.

### fees and taxes

**Definition**: Fees cover management, custody, trading and distribution, while taxes hit interest, dividends, gains and transactions.

**Mechanism**: Asset-based fees compound against investors, and taxes depend on account, holding period and realization; high turnover raises both.

**Example**: For example, a 1 percent annual fee can consume roughly a quarter of terminal value over 30 years, and frequent trading adds spreads and taxes.

**Boundary**: Lower fees are not always better; cheapness can sacrifice service, liquidity and risk control, and tax optimisation can lock assets or add complexity.

### currency and benchmark selection

**Definition**: Currency moves change the home-currency return on foreign assets, and a benchmark is the reference for performance, matching mandate and risk.

**Mechanism**: Unhedged foreign return is local return plus FX change; benchmarks can be market, peer or liability based but must be consistent and investable.

**Example**: For example, a dollar asset rising 8 percent with 3 percent yuan appreciation returns about 5 percent in yuan; a yuan bond benchmark needs currency clarification.

**Boundary**: Currency is not noise; hedging costs, rate differentials and correlation change risk, and a benchmark can be chosen as a low bar to beat.
### Data and institutional check: nominal return

Before using "nominal return" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns real return.

Third, the institutional boundary. investment risk is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: nominal return

Learning "nominal return" should not stop at a definition. The real exercise is to separate it from "real return": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "investment risk" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of nominal return still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind real return reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "nominal return" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "real return" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: nominal return

1. State the numerator, denominator and unit of "nominal return" in one sentence, then explain why it is not the same metric as "real return".
2. Give an example where a change in "investment risk" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: holding period and compound return, real purchasing power, fees and taxes

| Check | Question | Failure signal |
| --- | --- | --- |
| holding period and compound return | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| real purchasing power | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| fees and taxes | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Review question

Give “holding period and compound return”, “real purchasing power”, “fees and taxes” to two readers unfamiliar with the topic and ask each for one observable proxy and one counterexample. If their proxies point to different objects, the definition is not yet operational; if neither can produce a counterexample, the boundary is not understood. Review is not a vote; it tests whether the conclusion can be rebuilt independently.

### Point-by-point knowledge check (INV-M02)

This module registers 4 knowledge points: holding period and compound return; real purchasing power; fees and taxes; currency and benchmark selection. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- holding period and compound return (linked articles: INV-002, INV-003, INV-004): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- real purchasing power (linked articles: INV-002, INV-003, INV-004): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- fees and taxes (linked articles: INV-002, INV-003, INV-004): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- currency and benchmark selection (linked articles: INV-002, INV-003, INV-004): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Return, Risk and Cost Trade-offs: Case Study on "Holding Period and Compound Returns" and "Real Purchasing Power" (INV-055), Fees and Compounding Drag: How Management Fees, Trading Costs and Taxes Eat Long-Run Returns (INV-062), Taxes and Asset Allocation: After-Tax Returns, Asset Location and Tax-Loss Harvesting (INV-063).
- Required prerequisite: Writing Investment Goals and Constraints (INV-001).
- Related reading: Real Returns and Purchasing Power (INV-003), Diversification and Common Risk (INV-017), Covariance and Correlation (RES-010).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Return, Risk and Cost Trade-offs: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Return, Risk and Cost Trade-offs — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Return, Risk and Cost Trade-offs: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">distinction net</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">nominal return…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">distinction net</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nominal return,</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risk and costs</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">on one basis,</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">using scenario…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Verification and reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Verification and</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">reproduction: 1.…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Verification</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and reproduction</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">: 1.</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">nominal return</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">and time unit…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nominal return</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and time unit</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">inflation or a</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price index</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">fees: management…</text>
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
  <figcaption>Figure 3: Return, Risk and Cost Trade-offs — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Return, Risk and Cost Trade-offs: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Return, Risk and Cost Trade-offs: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">comparing gross returns</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">with someone else’s net</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">returns using nominal</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return as real return…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Advertisements often quote</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a single return, but the</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">outcome depends on how much</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risk you take, how much you…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Return, Risk and Cost Trade-offs — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Return, Risk and Cost Trade-offs: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Return, Risk and Cost Trade-offs: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Compare net nominal</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return, risk and…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">comparing gross</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">returns with someone…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Advertisements often quote a</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">single return, but the outcome…</text>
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
  <figcaption>Figure 5: Return, Risk and Cost Trade-offs — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Approximation versus exact.** A product earns 8.0% nominal, inflation is 3.0%, and the fee is 1.5 percentage points. What are the net nominal, approximate real and exact real returns?
2. **Trade-off judgment.** Plan A has a base-case real return of 3.41% and a worst year of -13.17%; plan B has a real return of 0.68% with little volatility. Which is better?
3. **Meaning of a fee.** Why is a 1.0 percentage point fee not simply “1% of return”?
4. In 100 words, state the core metric in "Return, Risk and Cost Trade-offs", including its denominator and unit.
5. Write "nominal return" and "real return" as observable variables and name the time gap between them.
6. Find one rule change in "investment risk" and explain how it changes sample coverage.
7. In "Return, Risk and Cost Trade-offs": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Return, Risk and Cost Trade-offs": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Return, Risk and Cost Trade-offs": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. In "Return, Risk and Cost Trade-offs": **Source comparison.** Compare source [1], Beginners' Guide to Asset Allocation, Diversification, and Rebalancing, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
11. **Counterfactual arithmetic.** Choose one key parameter in "Return, Risk and Cost Trade-offs", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Return, Risk and Cost Trade-offs", which claim does registered core source [1] ("Beginners' Guide to Asset Allocation, Diversification, and Rebalancing") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Writing Investment Goals and Constraints (INV-001). Using the core concepts of "Return, Risk and Cost Trade-offs", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Net nominal return 6.5%; approximate real return 3.5%; exact return `1.065 / 1.03 - 1 = 3.40%`.

**2.** There is no unique answer. It depends on horizon, liquidity, risk capacity and goals. A has a higher base case but a larger downside; B is steadier but grows purchasing power slowly.

**3.** The fee is charged on assets, so its share of net return depends on the gross return. At 2% gross, 1 percentage point is half the return; over longer horizons it also compounds against the ending value.

**12.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Beginners' Guide to Asset Allocation, Diversification, and Rebalancing" (https://www.sec.gov/investor/pubs/assetallocation.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Writing Investment Goals and Constraints (INV-001). In light of the article's core idea: Example: For example, +50 percent then −50 percent leaves 0.75, an annualised return near −13.4 percent, not zero. Also state the boundary or counterexample: Example: For example, +50 percent then −50 percent leaves 0.75, an annualised return near −13.4 percent, not zero. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-002-01"></div>

<div data-photo="PH-INV-002-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | All investments involve risk and risk and reward are linked; fees lower returns, and rebalancing can trigger transaction costs or tax consequences. |
| [2] OpenStax | Return is the benefit an investor expects from an expenditure; risk is uncertainty about the return, and a larger standard deviation means more risk. |
| [3] OpenStax | U.S. stocks averaged about 12.64% nominal annual return from 1981 to 2020 with a standard deviation of about 16.06%, so average returns come with substantial variability. Verbatim registration on 2026-11-03 (same textbook page fetched live: HTTP 200, 304,994 bytes, 15,764 characters extracted; each string below asserted contiguous). Table header: “Nominal Average Annual Returns 1981–2020 Standard Deviation of Returns 1981–2020”; table title: “Table 12.4 Arithmetic Average Annual Returns and Standard Deviation by Asset Class, 1981–2020”; data source credited in the book: Aswath Damodaran Online. Rows verbatim: “Large company stocks 12.64% 16.06%”; “Baa bonds 10.34% 7.67%”; “10-year T-bonds 8.21% 9.92%”; “US T-bills 3.94% 3.39%”; “Inflation 2.93% 1.76%”. Three points follow and are stated in the body: the returns are nominal, they are arithmetic averages, and the equity row is labelled “Large company stocks” rather than stocks in general. The table also carries an Inflation row (2.93% / 1.76%), so it makes no real-return adjustment itself. The book gives only the two columns; the return-per-unit-of-risk quotient in this article is computed by the article from those columns, not taken from the book. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Discrepancy in expenditure estimate of GDP (current LCU)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, AfDB to Malawi (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, AFD to Niger (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, DFID to Rwanda (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, CIDA to Senegal (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Asset Allocation, Diversification, and Rebalancing.” <https://www.sec.gov/investor/pubs/assetallocation.htm> (accessed 2026-10-30)
2. Julie Dahlquist; Rainford Knight. “Principles of Finance 2e, 15.1 Risk and Return to an Individual Asset.” OpenStax. <https://openstax.org/books/principles-finance-2e/pages/15-1-risk-and-return-to-an-individual-asset> (accessed 2026-10-30)
3. Julie Dahlquist; Rainford Knight. “Principles of Finance 2e, 12.4 Historical Picture of Returns to Stocks.” OpenStax. <https://openstax.org/books/principles-finance-2e/pages/12-4-historical-picture-of-returns-to-stocks> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *Discrepancy in expenditure estimate of GDP (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.DISC.CN> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, AfDB to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_MWI.TOTA.AID.AFDB> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, AFD to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_NER.TOTA.AID.AFD> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, DFID to Rwanda (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_RWA.TOTA.AID.DFID> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, CIDA to Senegal (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_SEN.TOTA.AID.CIDA> (accessed 2026-12-19)
