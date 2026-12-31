---
lang: en
title: "Hedging: Purpose and Cost"
slug: hedging-purpose-and-cost
summary: "Use a hypothetical coffee purchase to show how futures and options lock a price, surrender part of the upside and leave basis risk, and how margin, financing, fees and basis change the effective price."
---


## Problem and output

Hedging uses an offsetting or related position to reduce a specific risk. The outputs are the hedge ratio, instrument, tenor, cost and residual basis risk. The aim is to lock an acceptable net exposure and reduce cash-flow volatility, not to remove all uncertainty or raise returns.

## Inputs and data requirements

Inputs include the physical exposure, price or duration sensitivity, contract size, expiry, margin rate, financing rate, commissions and basis history; basis must be matched by product, location and quality. The example is hypothetical: buy 100 tonnes of coffee in three months at CNY 2,000 per tonne, with futures at the same price, a 10-tonne contract, 10% margin, 3% annual financing and a CNY 50 commission.

The hedge-versus-speculation distinction follows OpenStax: a hedge is a risk-management tool that reduces exposure, while speculation is a directional bet on the future [1].

## Assumptions

Futures and spot prices are highly correlated; basis mean-reverts but is uncertain; the physical purchase quantity is not adjusted during the hedge; hedge accounting and taxes are ignored; margin can be met at any time. All numbers are teaching assumptions, not a trading recommendation.

## Steps

1. Exposure is `100×2,000 = CNY 200,000`; contract notional is `10×2,000 = CNY 20,000`; contracts are `200,000/20,000 = 10`.
2. Buy 10 futures; margin is CNY 20,000; three-month financing is `20,000×3%×0.25 = CNY 150`.
3. If both futures and spot rise to CNY 2,300: spot costs CNY 230,000, the futures gain is CNY 30,000, and net cost is CNY 200,000.
4. If both fall to CNY 1,700: spot costs CNY 170,000, the futures loss is CNY 30,000, and net cost is still CNY 200,000.
5. If futures rise to CNY 2,300 and basis is +CNY 50 per tonne (basis = spot price minus futures price here), spot cost is CNY 235,000; adding the CNY 50 commission and CNY 150 financing (CNY 200 in total), net cost is `235,000-30,000+200 = CNY 205,200`, or CNY 2,052 per tonne.
6. With an option struck at CNY 2,000, a premium of 3% of notional is CNY 6,000 and the maximum effective price is about CNY 2,060 per tonne; the buyer keeps the benefit of a price fall and faces no margin calls.
7. Record the hedge ratio, expiry and roll, and changes in basis.

The futures mechanics also follow OpenStax: the contract trades the asset in the future at a price locked in today, and the exchange requires margin and marks positions to market daily to reduce counterparty risk [2].

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-020-chain-title fig-inv-020-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-020-chain-title">INV-020: three-stage chain</title>
    <desc id="fig-inv-020-chain-desc">Measure exposure: Volume times price; Basis: Spot minus futures; Options: Premium buys protection, keeps upside</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Measure exposure</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Volume times price</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Basis</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Spot minus futures</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Options</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Premium buys protection, keeps upside</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-020 — Measure exposure → Basis → Options. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

Futures lock the price near CNY 2,000 at the cost of giving up the benefit of a fall, plus margin, financing, commissions and basis. A hedge ratio of 1.0 hedges price risk only, not quantity, quality, counterparty or liquidity risk. A basis of +CNY 50 raises the effective purchase price to CNY 2,052: the lock is the futures price plus basis, not an absolute spot price. The hedge ratio should match exposure sensitivity rather than quantity mechanically; options keep the downside benefit but cost more. Compare the cost with the risk reduction achieved.

## Failure conditions

- a wrong exposure or sensitivity estimate
- over-hedging or under-hedging
- basis widening without a buffer
- margin calls forcing liquidation
- roll costs and reduced liquidity
- missing the opportunity cost of capital tied up in margin
- counterparty default on an OTC contract [3]
- accounting and tax errors
- treating the hedge as a directional speculation
- hedging risk that diversification could remove

## Verification

Compare hedged and unhedged profit and loss; backtest basis; run ±15% price scenarios; calculate hedge effectiveness; stress margin; check liquidity, roll spreads, and the match of expiry, currency and quality between instrument and exposure.

## Reproduction

`contracts = exposure/contract notional`; `net cost = spot cost - futures P&L + fees`; `effective price = net cost/quantity`. Example: `10 = 200,000/20,000`; `205,200/100 = 2,052`.

<!-- kp-supplement:start -->
## Knowledge-point review

### risk exposures

**Definition**: Risk exposures are sensitivities to market, rates, credit, FX, commodities, liquidity and factors.

**Mechanism**: They are measured by beta, duration, credit spreads, VaR and factor regressions; explicit and hidden exposures together drive losses.

**Example**: For example, a portfolio with beta 1.2 should fall about 12 percent when the market falls 10, plus sector and FX exposure.

**Boundary**: Exposure is not one number; nonlinearity, correlation and tails deviate losses, and models can miss hidden risk.

### instrument selection

**Definition**: Risk-management instruments include cash, futures, options, swaps, ETFs and structured products for hedging, insurance or diversification.

**Mechanism**: Choice depends on risk type, horizon, liquidity, cost and basis; futures are linear, options convex and swaps customised.

**Example**: For example, index futures hedge market beta, options hedge tails and FX forwards hedge currency.

**Boundary**: More complex tools are not better; basis, counterparty, margin and terms cause hedge failure, and illiquid tools cannot be adjusted under stress.

### hedge error

**Definition**: Hedge error is residual risk or deviation from the intended hedge, arising from basis, correlation, maturity and modelling mistakes.

**Mechanism**: Hedge ratio, instrument choice and dynamic adjustment determine error; partial hedges may retain views or add new risk.

**Example**: For example, hedging a stock with a sector ETF leaves tracking error and idiosyncratic risk.

**Boundary**: Hedging is not risk elimination; basis widening, correlation breaks and counterparty default cause losses, and over-hedging adds cost and liquidity risk.

### risk scenarios

**Definition**: Risk scenarios are assumption sets for rates, growth, inflation, credit, FX or extreme events used to estimate losses and capital needs.

**Mechanism**: They can be historical, hypothetical or stress tests; correlation, feedback and liquidity shift under pressure, and tails must be covered.

**Example**: For example, a stress test combines rates up 200 basis points, home prices down 20 percent and unemployment up 5 points.

**Boundary**: Scenarios are not forecasts; assumptions are subjective, tails can be worse, models may understate feedback and liquidity, and incomplete coverage misses new risks.

### liquidity and tail risk

**Definition**: Liquidity risk is the inability to sell or fund in time, and tail risk is extreme but low-probability loss.

**Mechanism**: Liquidity deteriorates under stress, tails raise correlation and force deleveraging, and normal models such as VaR understate tails.

**Example**: For example, bond fund redemptions surge in a crisis, forcing discounted sales and losses beyond normal volatility.

**Boundary**: Liquidity is not constant; normal depth can vanish under stress, tail models can understate due to short history, and insurance and hedges carry basis and counterparty risk.
### Data and institutional check: hedging

Before using "hedging" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns basis risk.

Third, the institutional boundary. futures is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: hedging

Learning "hedging" should not stop at a definition. The real exercise is to separate it from "basis risk": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "futures" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of hedging still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind basis risk reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "hedging" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "basis risk" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: hedging

1. State the numerator, denominator and unit of "hedging" in one sentence, then explain why it is not the same metric as "basis risk".
2. Give an example where a change in "futures" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: risk exposures, instrument selection, hedge error

| Check | Question | Failure signal |
| --- | --- | --- |
| risk exposures | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| instrument selection | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| hedge error | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (INV-M12)

This module registers 5 knowledge points: risk exposures; instrument selection; hedge error; risk scenarios; liquidity and tail risk. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- risk exposures (linked articles: INV-020, INV-032, INV-041): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- instrument selection (linked articles: INV-020, INV-032, INV-041): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- hedge error (linked articles: INV-020, INV-032, INV-041): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- risk scenarios (linked articles: INV-020, INV-032, INV-041): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- liquidity and tail risk (linked articles: INV-020, INV-032, INV-041): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Hedge Ratio: Minimum Variance, Basis Risk and Tail Protection (INV-041), Hedging: Advanced Topic on "Risk Exposure" and "Instrument Choice" (INV-060), Tail Hedging Costs and Trade-Offs: Option Insurance, Trend Strategies and Cash Buffers (INV-074).
- Required prerequisite: Diversification and Common Risk (INV-017).
- Related reading: Diversification and Common Risk (INV-017), Asset Allocation and Risk Budgeting (INV-018), The Law of One Price and No-Arbitrage (FIN-014), Introduction to Asset Pricing Models (FIN-015).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Hedging: Purpose and Cost: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Hedging: Purpose and Cost — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Hedging: Purpose and Cost: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetica</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">l coffee purchase…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetic</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">al coffee</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">purchase to</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">show how futures</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> and options…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">contracts =…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">contracts =</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">exposure/contrac</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">t notional; net</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cost = spot…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Inputs include</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">the physical…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Inputs include</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the physical</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">exposure, price</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">or duration</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sensitivity…</text>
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
  <figcaption>Figure 2: Hedging: Purpose and Cost — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Hedging: Purpose and Cost: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Hedging: Purpose and Cost: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a wrong exposure or</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sensitivity estimate</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">over-hedging or under-hedgin</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">g basis widening without a…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Hedging uses an offsetting</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">or related position to</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reduce a specific risk.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Hedging: Purpose and Cost — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Hedging: Purpose and Cost: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Hedging: Purpose and Cost: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetical</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">coffee purchase to…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a wrong exposure or</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sensitivity estimate…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Hedging uses an offsetting or</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">related position to reduce a…</text>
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
  <figcaption>Figure 4: Hedging: Purpose and Cost — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Calculation.** How many futures contracts are needed?
2. **Calculation.** What is the net cost if the price falls to CNY 1,700?
3. **Judgement.** How does a basis of +CNY 50 per tonne affect the effective price?
4. In 100 words, state the core metric in "Hedging: Purpose and Cost", including its denominator and unit.
5. Write "hedging" and "basis risk" as observable variables and name the time gap between them.
6. Find one rule change in "futures" and explain how it changes sample coverage.
7. In "Hedging: Purpose and Cost": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Hedging: Purpose and Cost": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Hedging: Purpose and Cost": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Hedging: Purpose and Cost". Explain what evidence each type of claim would need to stand.
11. **Counterfactual arithmetic.** Choose one key parameter in "Hedging: Purpose and Cost", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Hedging: Purpose and Cost", which claim does registered core source [1] ("Principles of Finance, 20.1 The Importance of Risk Management") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Diversification and Common Risk (INV-017). Using the core concepts of "Hedging: Purpose and Cost", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** 10 contracts.

**2.** `170,000 + 30,000 = CNY 200,000` before fees.

**3.** The effective price rises to about CNY 2,052 per tonne, including the CNY 50 basis and CNY 2 of fees.

**12.** Reference answer: source [1] is OpenStax, Rice University, "Principles of Finance, 20.1 The Importance of Risk Management" (https://openstax.org/books/principles-finance/pages/20-1-the-importance-of-risk-management, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Diversification and Common Risk (INV-017). In light of the article's core idea: Example: For example, a portfolio with beta 1.2 should fall about 12 percent when the market falls 10, plus sector and FX exposure. Also state the boundary or counterexample: Example: For example, a portfolio with beta 1.2 should fall about 12 percent when the market falls 10, plus sector and FX exposure. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-020-01"></div>

<div data-photo="PH-INV-020-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax, Rice University | The section defines hedging as a risk-management tool that reduces risk exposure and speculation as a directional bet on a future outcome, and distinguishes the two. |
| [2] OpenStax, Rice University | The section explains that a futures contract trades an asset on a future date at a price locked in today, and that exchanges require margin and mark to market daily to reduce counterparty risk. |
| [3] OpenStax, Rice University | The section explains that a forward contract is customized between two parties and carries counterparty risk, and that an option buyer pays a premium for a right rather than an obligation and can use it to hedge price risk. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, DANIDA to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, BEI to Albania (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, AFD to Burkina Faso (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, BADEA to Côte d'Ivoire (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Julie Dahlquist and Rainford Knight. “Principles of Finance, 20.1 The Importance of Risk Management.” OpenStax. <https://openstax.org/books/principles-finance/pages/20-1-the-importance-of-risk-management> (accessed 2026-10-30)
2. Julie Dahlquist and Rainford Knight. “Principles of Finance, 20.2 Commodity Price Risk.” OpenStax. <https://openstax.org/books/principles-finance/pages/20-2-commodity-price-risk> (accessed 2026-10-30)
3. Julie Dahlquist and Rainford Knight. “Principles of Finance, 20.3 Exchange Rates and Risk.” OpenStax. <https://openstax.org/books/principles-finance/pages/20-3-exchange-rates-and-risk> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to total education, DANIDA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_AFG.TOTA.AID.DANIDA> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, BEI to Albania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_ALB.TOTA.AID.BEI> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, AFD to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_BFA.TOTA.AID.AFD> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, BADEA to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_CIV.TOTA.AID.BADEA> (accessed 2026-12-19)
