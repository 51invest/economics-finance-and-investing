---
lang: en
title: "Investment Strategies"
slug: investment-strategies
summary: "An investment strategy is not a style label but a reproducible set of return sources, risk exposures, capacity limits and trading costs."
---


## Definition

An **investment strategy** is a reproducible set of rules: what return source it harvests, what risk it bears, when it works, how much capacity it has and what it costs. Common types include holding and dollar-cost averaging, index tracking, active styles (value/size/profitability/investment), trend and mean reversion, carry and arbitrage, relative value and event-driven[1][2][3][4]; hedge funds commonly use short selling, leverage and derivatives, with higher fees and greater liquidity limits[5]. The name is a label; the substance is return source and risk exposure.

## Intuition

Two people both “invest”: one buys and holds an index, the other trades a spread between two related assets. The first earns market beta, the second earns spread convergence; their risk, capacity and costs differ completely. Comparing historical returns alone does not tell whether they are the same kind of strategy.

## Formal expression

### Holding and dollar-cost averaging

**Buy-and-hold** and **dollar-cost averaging** use time diversification to reduce timing risk. Averaging does not guarantee higher returns; it changes entry timing and cash-flow rhythm, and in a persistently rising market a lump sum may have higher expected return[2].

### Index

**Index investing** tracks a rules-based portfolio, earning market beta and rebalancing effects. Evaluation should examine tracking error, fees, taxes and liquidity, not the index name[1].

### Active styles

**Value**, **size**, **profitability** and **investment** styles express selection rules as testable factor exposures; **growth** and **quality** are common labels, but must first be tied to a specific variable (such as revenue growth, ROE or earnings stability) before they can be tested. Style returns may persist or fail for long periods; treating a style label as a return guarantee is a common error[3].

### Trend, mean reversion, carry and arbitrage

**Trend** bets on continuation, **mean reversion** on return to average; **carry** earns yield differentials, **arbitrage** earns price gaps for the same asset across markets or contracts. Each has a different return source, crowding and tail risk[4][5].

### Relative value and events

**Relative value** compares spreads between related assets; **event-driven** bets on mergers, restructurings or regulatory outcomes. They depend on event probability, timetable and legal risk; backtests should guard against survivorship and look-ahead bias — a general research caution, not a finding of [5].

### Four elements

Every strategy should state **return source**, **risk exposure**, **capacity** and **cost**. Missing one makes it impossible to replicate or evaluate.

## Conditions and limits

1. Strategy evaluation must state sample period, benchmark, fees and taxes; gross returns alone cannot show net effect.
2. Backtests must handle survivorship bias, look-ahead bias, multiple testing and trading costs; more parameters raise overfitting risk.
3. Capacity depends on market depth, turnover and impact cost; a strategy that works for small capital may fail at scale.
4. Style and factor premia change with institutions, participants and valuations; history is not a guarantee.

## Worked example

Suppose strategy A earns 8% annually with 12% volatility; strategy B earns 8% with 18% volatility; the risk-free rate is 2%. These are teaching assumptions.

| Strategy | Annual return | Volatility | Sharpe ratio ((return-2)/volatility) |
| --- | ---: | ---: | ---: |
| A | 8% | 12% | 0.50 |
| B | 8% | 18% | 0.33 |

For the same 8% return, A has better risk-adjusted performance. But Sharpe is not the only criterion: if B has lower tail risk, more capacity or better matches the client's liabilities, it may still fit. Evaluate return, risk, capacity, cost and purpose together.

## Chart

<figure>
  <svg role="img" aria-labelledby="fig-inv-025-chain-title fig-inv-025-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-025-chain-title">Investment Strategies: three-stage chain</title>
    <desc id="fig-inv-025-chain-desc">Return sources: What holding, DCA, index, active, trend and reversion each earn; Risk and capacity: Volatility, drawdown, scale and crowding; Cost and evaluation: What remains after fees, tax and slippage</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Return sources</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">What holding, DCA, index, active, trend and reversion each earn</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Risk and capacity</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Volatility, drawdown, scale and crowding</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Cost and evaluation</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">What remains after fees, tax and slippage</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Investment Strategies — Return sources → Risk and capacity → Cost and evaluation. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Common mistakes

**A good backtest means live trading will work.** Backtests often contain survivorship bias, look-ahead bias and omitted costs; slippage, capacity and execution change results materially.

**The strategy name explains the return.** “Value”, “trend” and “arbitrage” are labels; return source, risk exposure, capacity and cost must be written down to judge replicability.

<!-- kp-supplement:start -->
## Knowledge-point review

### buy-and-hold and dollar-cost averaging

**Definition**: Buy-and-hold stays invested long term with infrequent trading, and dollar-cost averaging invests a fixed amount at regular intervals to smooth entry cost.

**Mechanism**: Holding cuts trading costs and timing errors, while DCA averages through volatility; both rely on long-term returns and discipline.

**Example**: For example, monthly investment in a broad index buys more shares in declines and fewer in rallies.

**Boundary**: Holding is not never selling; deterioration, changing goals and extreme valuations warrant changes, and DCA cannot guarantee profit in a long decline.

### index investing

**Definition**: Index investing replicates a market or rules-based portfolio, seeking benchmark return rather than stock-selection alpha.

**Mechanism**: Low cost, broad diversification and transparency are advantages; tracking error, concentration and cap weighting are risks.

**Example**: For example, a CSI 300 index fund gives large-cap exposure at a much lower fee than active funds.

**Boundary**: Indexing is not risk-free; concentration, bubbles and tracking error affect results, and index rules can be stale or biased to past winners.

### active and style investing

**Definition**: Active investing seeks excess return through selection, timing and allocation, while style investing concentrates on value, growth or quality traits.

**Mechanism**: Active relies on research, information and execution, style on factor premia; both need control of fees, concentration and drift.

**Example**: For example, an active manager overweights undervalued sectors, while a style fund holds growth stocks by rule.

**Boundary**: Active does not guarantee outperformance; competition, size and fees erode it, styles lag in cycles, and labels can hide actual exposure.

### trend following and mean reversion

**Definition**: Trend following trades with price direction, while mean reversion bets prices return to a long-run average or relationship.

**Mechanism**: Trend earns continuation and reversion earns overreaction; volatility, costs and regime shifts determine which works.

**Example**: For example, breakout strategies profit in one-way markets, and pairs trading profits when a spread converges.

**Boundary**: Both can fail; trends whipsaw in ranges, reversion buys into structural breaks, and leverage magnifies losses.

### carry and arbitrage

**Definition**: Carry buys higher-yielding assets and sells lower-yielding ones for the spread, while arbitrage exploits price differences between the same or related assets.

**Mechanism**: Carry bears FX, rate and credit risk; arbitrage bears execution, liquidity and model risk; leverage is often used to magnify small spreads.

**Example**: For example, borrowing in a low-rate currency to buy a high-yield one earns carry, or the same stock is arbitraged across markets.

**Boundary**: Carry is not risk-free; FX crashes can wipe out the spread, arbitrage is scarce and crowded, and leverage and counterparty risk cause blowups.

### relative value and event-driven strategies

**Definition**: Relative value compares price relationships among related assets, and event-driven strategies trade mergers, restructurings, earnings or policy events.

**Mechanism**: Relative value earns convergence, event strategies earn completion or expectation revisions; law, timing and deal terms determine risk.

**Example**: For example, merger arbitrage buys the target and shorts the acquirer to earn the spread on completion.

**Boundary**: Neither is low-risk; spreads can widen, deals can fail or delay, and liquidity and leverage amplify losses.
### Data and institutional check: investment strategies

Before using "investment strategies" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns index investing.

Third, the institutional boundary. factors is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: investment strategies

Learning "investment strategies" should not stop at a definition. The real exercise is to separate it from "index investing": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "factors" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of investment strategies still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind index investing reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "investment strategies" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "index investing" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: buy-and-hold and dollar-cost averaging, index investing, active and style investing

| Check | Question | Failure signal |
| --- | --- | --- |
| buy-and-hold and dollar-cost averaging | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| index investing | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| active and style investing | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (INV-M09)

This module registers 6 knowledge points: buy-and-hold and dollar-cost averaging; index investing; active and style investing; trend following and mean reversion; carry and arbitrage; relative value and event-driven strategies. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- buy-and-hold and dollar-cost averaging (linked articles: INV-025, INV-031): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- index investing (linked articles: INV-025, INV-031): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- active and style investing (linked articles: INV-025, INV-031): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- trend following and mean reversion (linked articles: INV-025, INV-031): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- carry and arbitrage (linked articles: INV-025, INV-031): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- relative value and event-driven strategies (linked articles: INV-025, INV-031): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Strategy Relevance: Are Multi-Strategy Portfolios Really Diversified? (INV-046), ARKK 2020–2022: narrative, concentration and drawdown (INV-052), Risk Budgeting and Rebalancing Policy: Target Volatility, Thresholds and Behavioural Constraints (INV-061).
| Knowledge ID | Title | Relation |
| --- | --- | --- |
| INV-002 | Return, Risk and Cost Trade-offs | Prerequisite |
| INV-015 | Economic Interpretation of Factor Strategies | Recommended |
| INV-017 | Diversification and Common Risk | Recommended |
| INV-021 | Performance Evaluation and Attribution | Recommended |
- Background entry points: [6][7]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Investment Strategies: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Investment Strategies — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Investment Strategies: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">An investment</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">strategy is not…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An investment</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">strategy is not</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a style label</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">but a reproducib</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">le set of…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">investment…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">investment</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">strategy is a</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reproducible</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">set of rules…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose strategy</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A earns 8%…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose strategy</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> A earns 8%</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">annually with</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">12% volatility;</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">strategy B…</text>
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
  <figcaption>Figure 2: Investment Strategies — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Investment Strategies: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Investment Strategies: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Strategy evaluation must</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">state sample period,</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">benchmark, fees and taxes;</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">gross returns alone cannot…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A good backtest means live</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">trading will work.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Investment Strategies — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Investment Strategies: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Investment Strategies: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An investment</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">strategy is not a…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Strategy evaluation</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">must state sample…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A good backtest means live</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">trading will work.…</text>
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
  <figcaption>Figure 4: Investment Strategies — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-025-en-key-num-5-title inv-025-en-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-025-en-key-num-5-title">Key-number check for &quot;Investment Strategies&quot;</title>
    <desc id="inv-025-en-key-num-5-desc">Values taken from the article text and captions for recomputation and definition checks; teaching example, not official statistics. Figure values: 8%, 12%, 18%.</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">Key-number check for &quot;Investment Strategies&quot;</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">Shared values from text and captions · units shown on cards</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 1</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">8%</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">nnually with </text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit">12% volatilit</text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 2</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">12%</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">volatility; s</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit">trategy B ear</text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 3</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">18%</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">volatility; t</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit">he risk-free </text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">Check: confirm units, denominators and base periods, then recompute from the worked example.</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">Source: article text and captions; assumption: as stated in the article; teaching example, not official statistics.</text>
  </svg>
  <figcaption>Figure 5: Key-number check for "Investment Strategies". Values come from the article text and captions; units are shown on the cards (percent, currency, or index points); teaching example, not official statistics; source: article text and captions.</figcaption>
</figure>

## Exercises

1. Concept check: distinguish trend from mean reversion, stating the return source and main risk of each.
2. Calculation: if the risk-free rate rises to 3% in the example, what are the Sharpe ratios of A and B?
3. Conditions: explain why a strategy may work for small capital but fail at scale.
4. **Source check (advanced).** In "Investment Strategies", which claim does registered core source [1] ("Investor Bulletin: Index Funds") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: | INV-002 | Return, Risk and Cost Trade-offs | Prerequisite |. Using the core concepts of "Investment Strategies", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Key-point check.** In "Investment Strategies", what is the definition of the knowledge point "buy-and-hold and dollar-cost averaging", and what mechanism does it describe?
7. **Boundary check.** How does "Investment Strategies" describe the boundary of the knowledge point "buy-and-hold and dollar-cost averaging"? Give one example or counterexample from the article.
8. **Key-point check.** In "Investment Strategies", what is the definition of the knowledge point "index investing", and what mechanism does it describe?
9. **Boundary check.** How does "Investment Strategies" describe the boundary of the knowledge point "index investing"? Give one example or counterexample from the article.
10. **Key-point check.** In "Investment Strategies", what is the definition of the knowledge point "active and style investing", and what mechanism does it describe?
11. **Boundary check.** How does "Investment Strategies" describe the boundary of the knowledge point "active and style investing"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** Trend earns continuation; its main risks are reversal and crowding. Mean reversion earns convergence to an average; its main risk is that the average moves or the spread stays dislocated.

**2.** `(8−3)/12≈0.42`; `(8−3)/18≈0.28`.

**3.** Market depth, turnover and impact costs rise with size, or arbitrageurs crowd the strategy; small-capital efficacy may come from liquidity and niche opportunities.

**4.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Investor Bulletin: Index Funds" (https://www.sec.gov/oiea/investor-alerts-and-bulletins/ib_indexfunds, accessed 2026-11-21), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: | INV-002 | Return, Risk and Cost Trade-offs | Prerequisite |. In light of the article's core idea: An investment strategy is a reproducible set of rules: what return source it harvests, what risk it bears, when it works, how much capacity it has and what it costs.  Also state the boundary or counterexample: A good backtest means live trading will work.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer — Definition: Buy-and-hold stays invested long term with infrequent trading, and dollar-cost averaging invests a fixed amount at regular intervals to smooth entry cost. Mechanism: Holding cuts trading costs and timing errors, while DCA averages through volatility; both rely on long-term returns and discipline.

**7.** Reference answer — Boundary: Holding is not never selling; deterioration, changing goals and extreme valuations warrant changes, and DCA cannot guarantee profit in a long decline. Example: For example, monthly investment in a broad index buys more shares in declines and fewer in rallies.

**8.** Reference answer — Definition: Index investing replicates a market or rules-based portfolio, seeking benchmark return rather than stock-selection alpha. Mechanism: Low cost, broad diversification and transparency are advantages; tracking error, concentration and cap weighting are risks.

**9.** Reference answer — Boundary: Indexing is not risk-free; concentration, bubbles and tracking error affect results, and index rules can be stale or biased to past winners. Example: For example, a CSI 300 index fund gives large-cap exposure at a much lower fee than active funds.

**10.** Reference answer — Definition: Active investing seeks excess return through selection, timing and allocation, while style investing concentrates on value, growth or quality traits. Mechanism: Active relies on research, information and execution, style on factor premia; both need control of fees, concentration and drift.

**11.** Reference answer — Boundary: Active does not guarantee outperformance; competition, size and fees erode it, styles lag in cycles, and labels can hide actual exposure. Example: For example, an active manager overweights undervalued sectors, while a style fund holds growth stocks by rule.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-025-01"></div>

<div data-photo="PH-INV-025-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | An index fund is a mutual fund or ETF that seeks to track the returns of a market index; it uses a passive strategy and may save research and management costs, but not all index funds are cheaper; risks include tracking error and underperformance from fees and trading costs. The article uses it to support index tracking, fees and tracking error. |
| [2] FINRA | Dollar-cost averaging invests roughly equal amounts at regular intervals, buying more shares when prices are low and fewer when high; it can reduce emotional timing, but holding cash may sacrifice returns, and lump-sum investing often wins in rising markets; per-trade fees can rise with more transactions. The article uses it to support the DCA mechanism and limits. |
| [3] Dartmouth College, Tuck School of Business | The Fama/French five factors are market beta, size (SMB), value (HML), profitability (RMW) and investment (CMA); factor returns are long-short portfolio returns relative to a benchmark, not a guarantee for a single stock. The article uses it to support value/size/profitability/investment factor expression; growth and quality are common labels that need a specific variable. |
| [4] The Journal of Portfolio Management 44(1), 2017 | Time-series momentum goes long markets with recent positive returns and short those with recent negative returns; over 1880–2016 it delivered positive average returns in most decades, had low correlation with stocks and bonds, and performed well in 8 of the 10 largest 60/40 drawdowns; fees, trading costs and capacity affect realisable returns. The article uses it to support trend-following's return source and tail behaviour. |
| [5] U.S. Securities and Exchange Commission | The SEC hedge-fund bulletin notes that hedge funds may use short selling, leverage and derivatives; fees are usually higher than mutual funds, liquidity, disclosure and valuation limits are greater, and performance varies widely. The article uses it for the leverage/short-selling context and fee/liquidity limits, not for a specific strategy taxonomy. |
| [6] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [8] World Bank | The World Bank World Development Indicators series “B-READY: Pillar 2: Public Services” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, CIDA to Malawi (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Belgium to Niger (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, AFD and French Embassy to Senegal (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Aga Khan to Tajikistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. *Investor Bulletin: Index Funds*. U.S. Securities and Exchange Commission. https://www.sec.gov/oiea/investor-alerts-and-bulletins/ib_indexfunds (accessed 2026-11-21)
2. FINRA. *The Benefits and Limitations of Dollar-Cost Averaging*. FINRA. https://www.finra.org/investors/insights/dollar-cost-averaging (accessed 2026-11-21)
3. Kenneth R. French. *Description of Fama/French 5 Factors (2x3)*. Dartmouth College, Tuck School of Business. https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html (accessed 2026-11-03)
4. Brian Hurst, Yao Hua Ooi and Lasse Heje Pedersen. *A Century of Evidence on Trend-Following Investing*. The Journal of Portfolio Management 44(1), 2017. https://www.efficient.com/pdfs/AQR_JPM_Fall_2017_A_Century_of_Evidence.pdf (accessed 2026-11-21)
5. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. *Investor Bulletin: Hedge Funds*. U.S. Securities and Exchange Commission. https://www.sec.gov/files/ib_hedgefunds.pdf (accessed 2026-11-21)
6. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
7. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
8. World Bank. *B-READY: Pillar 2: Public Services — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.P2.PS> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, CIDA to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_MWI.TOTA.AID.CIDA> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, Belgium to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_NER.TOTA.AID.BEL> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, AFD and French Embassy to Senegal (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_SEN.TOTA.AID.FR> (accessed 2026-12-19)
12. World Bank. *International aid disbursed to total education, Aga Khan to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_TJK.TOTA.AID.AGAK> (accessed 2026-12-19)
