---
lang: en
title: Position Sizing and Rebalancing
slug: position-sizing-and-rebalancing
summary: >-
  Use a hypothetical CNY 1 million portfolio to size a position from a risk
  budget, trigger rebalancing at a 5 percentage point drift, and calculate the
  trade, cost and resulting exposure.
---

## Problem and output

Position sizing decides how much of a portfolio a single asset or strategy occupies; rebalancing decides when and how much to trade back to target after a drift. The outputs are target weights, risk-budgeted position sizes, trigger rules, a trade list and a cost estimate, not a one-off market forecast.

Portfolio weights determine portfolio return and risk, and portfolio volatility depends on the asset volatilities, the weights and the correlations — the OpenStax framing used here [3].

## Inputs and data requirements

Inputs include portfolio value, target weights, asset volatilities and correlations, risk budgets, trading costs, taxes, minimum trade sizes and cash flows; risk budgets must fit within total portfolio risk. The example is a hypothetical CNY 1 million portfolio with a 60/40 stock/bond target, stock volatility of 16%, bond volatility of 6% and correlation of 0.20.

The SEC guide describes rebalancing as bringing the portfolio back to its target allocation — selling the overweight, buying the underweight, or directing new contributions — and warns that trading costs and tax consequences have to be considered [1].

## Assumptions

Long-only and unlevered; costs are 0.10% of traded value on each side; taxes and minimum trade sizes are ignored; the rebalancing threshold is 5 percentage points; all numbers are teaching assumptions.

## Steps

1. Risk-based size: a satellite asset has 30% volatility and a 1.5 percentage point portfolio risk budget. Assuming low correlation, its weight is about `1.5%/30% = 5%`, or CNY 50,000.
2. Start with CNY 600,000 in stocks and CNY 400,000 in bonds.
3. Stocks rise 40% and bonds are unchanged: stocks reach CNY 840,000, bonds CNY 400,000, total CNY 1,240,000; the stock weight is `84/124 = 67.74%`, a drift of 7.74 percentage points.
4. The 5 percentage point threshold is breached, so restore 60/40: stocks target CNY 744,000 and bonds CNY 496,000.
5. Sell CNY 96,000 of stocks and buy CNY 96,000 of bonds; at 0.10% on each side, cost is `96+96 = CNY 192`, leaving CNY 1,239,808.
6. With new contributions, buy the underweight asset first to reduce sales, taxes and slippage.
7. Record the trigger date, execution prices, slippage and deviation from target.

Why drift is checked before thresholds: Vanguard’s illustration shows a 60/40 portfolio becoming roughly 65/35 after stocks rise 10% and bonds fall 10%, taking more risk than the target, with a five-percentage-point band used to return to the allocation [2].

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-019-chain-title fig-inv-019-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-019-chain-title">INV-019: three-stage chain</title>
    <desc id="fig-inv-019-chain-desc">Risk budget: Volatility times weight; Measure drift: Weights move after returns; Rebalance: Threshold, costs and tax</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Risk budget</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Volatility times weight</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Measure drift</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Weights move after returns</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Rebalance</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Threshold, costs and tax</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-019 — Risk budget → Measure drift → Rebalance. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Diagram: how 7.74 points get back to 60%

<figure id="figure-rebalance-drift">
  <svg role="img" aria-labelledby="fig-rebalance-drift-title-en fig-rebalance-drift-desc-en" viewBox="0 0 380 300" width="100%">
    <title id="fig-rebalance-drift-title-en">Stock weight drifts from 60% to 67.74%, crossing the 65% threshold</title>
    <desc id="fig-rebalance-drift-desc-en">A weight scale from fifty-five to seventy-five: target sixty on the left, threshold sixty-five in the middle, actual sixty-seven point seven four on the right. The overweight is ninety-six thousand, sold and reinvested in bonds, at a cost of one hundred ninety-two.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">How 7.74 points get back to 60%</text>
    <text x="20" y="42" font-size="9.5" fill="var(--muted)" font-family="inherit">Target 60/40 | after a 40% stock rise, stock weight 67.74%</text>
    <text x="231" y="66" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Actual 67.74%</text>
    <text x="115" y="86" font-size="9.5" fill="var(--accent)" text-anchor="middle" font-family="inherit">Target 60%</text>
    <text x="190" y="86" font-size="9.5" fill="var(--gold)" text-anchor="middle" font-family="inherit">Threshold 65%</text>
    <line x1="115" y1="96" x2="115" y2="190" stroke="var(--accent)" stroke-width="1.5"/>
    <line x1="190" y1="96" x2="190" y2="190" stroke="var(--gold)" stroke-width="1.5" stroke-dasharray="4 4"/>
    <line x1="231" y1="80" x2="231" y2="190" stroke="var(--text)" stroke-width="1.2"/>
    <line x1="115" y1="110" x2="231" y2="110" stroke="var(--border)" stroke-width="1"/>
    <line x1="115" y1="106" x2="115" y2="114" stroke="var(--border)" stroke-width="1"/>
    <line x1="231" y1="106" x2="231" y2="114" stroke="var(--border)" stroke-width="1"/>
    <text x="173" y="126" font-size="10" font-weight="600" fill="var(--gold)" text-anchor="middle" font-family="inherit">+7.74 percentage points</text>
    <rect x="115" y="145" width="116" height="22" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="173" y="160" font-size="9.2" fill="var(--secondary)" text-anchor="middle" font-family="inherit">Overweight 96k</text>
    <line x1="40" y1="190" x2="340" y2="190" stroke="var(--border)" stroke-width="1.5"/>
    <g fill="var(--muted)" font-size="9" text-anchor="middle" font-family="inherit">
      <text x="40" y="208">55%</text>
      <text x="115" y="208">60%</text>
      <text x="190" y="208">65%</text>
      <text x="265" y="208">70%</text>
      <text x="340" y="208">75%</text>
    </g>
    <line x1="231" y1="230" x2="123" y2="230" stroke="var(--gold)" stroke-width="1.5"/>
    <path d="M127 226 L121 230 L127 234" fill="none" stroke="var(--gold)" stroke-width="1.5"/>
    <text x="177" y="248" font-size="9.5" fill="var(--text)" text-anchor="middle" font-family="inherit">Sell 96k stock → buy 96k bonds</text>
    <text x="177" y="266" font-size="9.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">0.10% each, CNY 192 total</text>
    <text x="20" y="290" font-size="9.2" fill="var(--muted)" font-family="inherit">5-point threshold: 60% → 65%; actual 67.74% crossed it, so rebalance.</text>
  </svg>
  <figcaption>Figure 2: after a 40% stock rise, a 60/40 portfolio becomes 840k in stocks and 400k in bonds, total 1.24m, so the stock weight is 67.74%, 7.74 points above target and past the 65% threshold. Restoring 60/40 means selling 96k of stocks and buying 96k of bonds; at 0.10% each the cost is CNY 192. Teaching assumptions, before taxes and slippage.</figcaption>
</figure>

## Interpreting the result

The 5 percentage point threshold pulls a 7.74 percentage point drift back to target at a cost of CNY 192; frequent trading would accumulate costs. Position size should follow the risk budget and volatility, not confidence or recent performance. Rebalancing is not a return-enhancement guarantee: it controls exposure and discipline and may lag buy-and-hold in a one-way trend. Calendar, threshold and combined rules are the three common choices; the choice belongs in the investment policy and should fit portfolio size, cash flows and taxes.

## Failure conditions

- a threshold so narrow that trading and costs explode
- ignoring taxes, minimum trade sizes and liquidity
- using leverage without a margin buffer
- being unable to trade, or facing wider slippage, in extreme volatility
- treating rebalancing as market timing
- changing the rule after the fact instead of writing it into policy
- target weights that no longer fit the goal or horizon

## Verification

Compare thresholds and frequencies; include costs, taxes and slippage; observe drift, turnover and risk; run liquidity stress tests; check whether post-trade weights are close to target.

## Reproduction

`drift = actual weight - target weight`; `trade value = target value - actual value`; `cost = trade value × fee rate × 2`. Example: `67.74%-60% = 7.74%`; `840,000 - 744,000 = CNY 96,000`; `96,000×0.10%×2 = CNY 192`.

## Reading checklist

A final check is the liquidity of the rebalancing trade: the assets used to adjust may be illiquid precisely when risk is high. Set a liquidity buffer and a maximum trade size; a rule that works only in calm markets is not a risk control.


### Decision sheet: position sizing, rebalancing and risk budget on one table

This portfolio sheet starts with constraints, not views. For “Position Sizing and Rebalancing”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “position sizing” and “rebalancing” are compared. This is a method article: write the inputs, steps and failure conditions in full.

First, the scope of position sizing: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between rebalancing and risk budget: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-019: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-019: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of position sizing survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-019: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-019: If only one line can survive, keep the rebalancing rule for risk budget: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-019: This sheet is not a one-off exercise. Whenever a new number appears, return to the position sizing or risk budget cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-019: When archiving the sheet for “Position Sizing and Rebalancing”, write the position sizing and risk budget headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-019: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Boundary case: After a 40% stock rally, 60/40 becomes 67.7/32.3

A portfolio starts with 600,000 of stocks and 400,000 of bonds, worth 1,000,000. Stocks rise 40% to 840,000 while bonds stay at 400,000, so the total is 1,240,000 and the stock weight is 840,000 ÷ 1,240,000 = 67.74%, a 7.74-point drift. With a five-point threshold, restore 60/40: stock target 744,000, bond target 496,000, sell 96,000 of stocks and buy 96,000 of bonds. At 0.10% each way, cost is 192 yuan and the total becomes 1,239,808.

With a ten-point threshold, the current 7.74-point drift does not trigger and the portfolio keeps drifting; another 10% stock gain lifts the weight to about 70.7% and more risk. The conclusion reverses when new money is available: buying bonds with contributions avoids selling stocks and cuts taxes and slippage. The boundary is that rebalancing is a risk-budget tool, not a forecast. A wider threshold means fewer trades but more risk drift.

All numbers are teaching assumptions, not portfolio records.

Rebalancing must also consider taxes, minimum trade sizes and cash-flow timing. Selling in a retirement account may trigger tax, and a taxable account may realise capital gains; using contributions or dividend reinvestment can lower trading costs. Threshold rules should be designed with account type, tax and cash-flow schedule.

## Related

- Required prerequisite: Asset Allocation and Risk Budgeting (INV-018).
- Related reading: Asset Allocation and Risk Budgeting (INV-018), Hedging: Purpose and Cost (INV-020), Covariance and Correlation (RES-010), Indices and Investment Benchmarks (MKT-005).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Position sizing and rebalancing are not calendar trading; they turn a risk budget into weights. Set a maximum single-asset weight, a portfolio drawdown limit and a liquidity floor, then allocate by risk contribution. When a rally pushes weights past a threshold, rebalancing trims the winner and buys the laggard, controlling concentration and buying low. Trading costs eat the benefit, so the band cannot be too narrow; rebalancing inside tax-advantaged accounts is cheaper. Leverage must include financing cost and margin-call risk, not target volatility alone. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Position Sizing and Rebalancing: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Position Sizing and Rebalancing — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Position Sizing and Rebalancing: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetica</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">l CNY 1 million…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetic</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">al CNY 1 million</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> portfolio to</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">size a position</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">from a risk…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">drift = actual…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">drift = actual</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">weight - target</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">weight; trade</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value = target…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Inputs include</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">portfolio value…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Inputs include</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">portfolio</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value, target</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">weights, asset</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volatilities…</text>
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
  <figcaption>Figure 3: Position Sizing and Rebalancing — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Position Sizing and Rebalancing: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Position Sizing and Rebalancing: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a threshold so narrow that</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">trading and costs explode</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ignoring taxes, minimum</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">trade sizes and liquidity…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Position sizing decides how</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">much of a portfolio a</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">single asset or strategy</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">occupies; rebalancing…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Position Sizing and Rebalancing — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Position Sizing and Rebalancing: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Position Sizing and Rebalancing: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetical</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CNY 1 million…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a threshold so</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">narrow that trading…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Position sizing decides how</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">much of a portfolio a single…</text>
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
  <figcaption>Figure 5: Position Sizing and Rebalancing — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Calculation.** What is the stock weight after a 40% rise?
2. **Judgement.** Does the 5 percentage point threshold trigger, and how much should be traded?
3. **Reasoning.** Why is a 1.5% risk budget with 30% volatility about a 5% position?
4. Explain the causal chain between “position sizing” and “rebalancing” with the article's framework, and name one observable indicator.
5. In "Position Sizing and Rebalancing": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. In "Position Sizing and Rebalancing": **Source comparison.** Compare source [1], Beginners' Guide to Asset Allocation, Diversification, and Rebalancing, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
7. **Source check.** Return to source [1], Beginners' Guide to Asset Allocation, Diversification, and Rebalancing, and locate one checkable fact about "position sizing" used in "Position Sizing and Rebalancing". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
8. **Source check (advanced).** In "Position Sizing and Rebalancing", which claim does registered core source [1] ("Beginners' Guide to Asset Allocation, Diversification, and Rebalancing") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Asset Allocation and Risk Budgeting (INV-018). Using the core concepts of "Position Sizing and Rebalancing", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Position Sizing and Rebalancing" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Position Sizing and Rebalancing": INV-019: three-stage chain. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** `84/124 = 67.74%`.

**2.** Yes; the drift is 7.74 percentage points; sell CNY 96,000 of stocks and buy bonds.

**3.** `5% = 1.5%/30%`, assuming the asset's risk contribution is approximately weight times volatility.

**8.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Beginners' Guide to Asset Allocation, Diversification, and Rebalancing" (https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Asset Allocation and Risk Budgeting (INV-018). In light of the article's core idea: Use a hypothetical CNY 1 million portfolio to size a position from a risk budget, trigger rebalancing at a 5 percentage point drift, and calculate the trade, cost and resulting exposure. Also state the boundary or counterexample: Use a hypothetical CNY 1 million portfolio to size a position from a risk budget, trigger rebalancing at a 5 percentage point drift, and calculate the trade, cost and resulting exposure. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Use a hypothetical CNY 1 million portfolio to size a position from a risk budget, trigger rebalancing at a 5 percentage point drift, and calculate the trade, cost and resulting exposure.

**11.** Reference answer — Figure 1, "INV-019: three-stage chain". Caption: Figure 1: a three-stage chain in INV-019 — Risk budget → Measure drift → Rebalance. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.

</details>

## Learning objectives and review path

The registered learning objectives for this entry are collected below so that review can check each one against the text, figures and sources. Every objective should have a corresponding explanation, example or data point in the body rather than a vocabulary definition alone.

- Size positions from a risk budget and decide when a five-percentage-point band triggers rebalancing
- Compute the traded amount and cost of rebalancing and state how far drifted exposure sits from target

For review, tick each objective against its paragraph and supporting figure or source in order; if an objective cannot be matched, tighten the claim or add the missing explanation.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | The guide explains that rebalancing brings a portfolio back to its original asset allocation, can be done by selling overweight assets, buying underweight assets or directing new contributions, and requires attention to transaction fees and tax consequences. |
| [2] Vanguard | The article illustrates that a 60/40 portfolio may become 65/35 after stocks rise 10% and bonds fall 10%, making it riskier than intended, and states that a drift of more than 5 percentage points triggers a rebalance back to target. |
| [3] OpenStax, Rice University | The section explains that portfolio weights determine portfolio return and risk, and that portfolio volatility depends on each asset's volatility, weight and correlation. |
| [4] OpenStax | Used to check the public definition or institutional background for “position sizing” and “rebalancing”; all worked numbers remain teaching assumptions. |
| [5] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Expenditure on secondary education (% of government expenditure on education)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Prevalence of underweight, weight for age, female (% of children under 5)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Prevalence of underweight, weight for age, male (% of children under 5)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Prevalence of underweight, weight for age (% of children under 5)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Prevalence of overweight, weight for height, female (% of children under 5)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-019-01"></div>

## Sources

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Asset Allocation, Diversification, and Rebalancing.” <https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm> (accessed 2026-10-30)
2. James Norton. “What is portfolio rebalancing and why is it important?” Vanguard. <https://www.vanguardinvestor.co.uk/articles/latest-thoughts/investing-success/what-is-rebalancing-and-why-is-it-important> (accessed 2026-10-30)
3. Julie Dahlquist and Rainford Knight. “Principles of Finance, 15.2 Risk and Return to Multiple Assets.” OpenStax. <https://openstax.org/books/principles-finance/pages/15-2-risk-and-return-to-multiple-assets> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
7. World Bank. *Expenditure on secondary education (% of government expenditure on education) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SE.XPD.SECO.ZS> (accessed 2026-12-19)
8. World Bank. *Prevalence of underweight, weight for age, female (% of children under 5) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.STA.MALN.FE.ZS> (accessed 2026-12-19)
9. World Bank. *Prevalence of underweight, weight for age, male (% of children under 5) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.STA.MALN.MA.ZS> (accessed 2026-12-19)
10. World Bank. *Prevalence of underweight, weight for age (% of children under 5) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.STA.MALN.ZS> (accessed 2026-12-19)
11. World Bank. *Prevalence of overweight, weight for height, female (% of children under 5) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.STA.OWGH.FE.ZS> (accessed 2026-12-19)
