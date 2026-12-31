---
lang: en
title: "Trade Execution and Slippage"
slug: trade-execution-and-slippage
summary: "Use a hypothetical 20,000-share buy to compare a CNY 50.00 decision price with a CNY 50.18 average fill, splitting 36 basis points of slippage, 3 basis points of commission and a 39 basis point implementation shortfall, and show the fill risk of a limit order."
---


> By the end of this article, you can split the gap from decision price to average fill into spread, impact, and commission, and judge whether the slippage a limit order avoids is worth the fill it gives up.

## Problem and output

Trade execution turns an intention to buy or sell into fills; slippage measures the gap between the fill and the decision price. The outputs are average fill price, slippage in basis points, commissions and taxes, implementation shortfall, fill rate and the opportunity cost of unfilled quantity, used to judge whether costs consume the strategy's return.

## Inputs and data requirements

Inputs include the decision time and price, side, quantity, order type, individual fills, bid-ask spread, commission rate, taxes, volume and volatility. The example is a hypothetical purchase of 20,000 shares: decision price CNY 50.00, daily volume 500,000 shares (the order is 4% of volume); fills of 12,000 shares at CNY 50.10 and 8,000 shares at CNY 50.30; commission 0.03%; ask price at decision time CNY 50.05.

The limits of a quote follow the SEC: a quote applies to a specific number of shares, prices can change quickly, and there is no legal requirement that an order be filled within a set time [1].

## Assumptions

Long-only and unlevered; commission is 0.03% of traded value and taxes are ignored; the decision price is the midpoint at decision time; the spread is unchanged during execution; all numbers are teaching assumptions.

## Steps

1. Average fill `(12,000×50.10 + 8,000×50.30)/20,000 = CNY 50.18`.
2. Slippage `(50.18-50.00)×20,000 = CNY 3,600`, or `0.36%` of the CNY 1,000,000 decision notional, which is `36` basis points.
3. Commission `50.18×20,000×0.03% = CNY 301`, about `3` basis points.
4. Implementation shortfall `3,600+301 = CNY 3,901`, about `39` basis points.
5. Split: spread cost `(50.05-50.00)×20,000 = CNY 1,000` (`10` basis points); impact cost `(50.18-50.05)×20,000 = CNY 2,600` (`26` basis points); together `36` basis points.
6. Limit-order case: at a CNY 50.10 limit, only `12,000` shares fill; the remaining `8,000` shares are still unfilled when the price reaches CNY 50.60, an opportunity cost of `(50.60-50.10)×8,000 = CNY 4,000`. Had those `8,000` shares filled at the original CNY 50.18 average, their slippage would have been only `(50.18-50.00)×8,000 = CNY 1,440`; the unfilled cost is higher on a like-for-like quantity.

The nature of a limit order also comes from the SEC: it specifies a price, so it controls the execution price but cannot guarantee execution — it fills only if the market reaches that price [2].

More generally, Perold's implementation shortfall compares the return on a paper portfolio with the return on the real portfolio and includes the opportunity cost of unexecuted quantity[3]. The 39 basis points calculated above cover only filled quantity—slippage, commission and taxes. The CNY 4,000 opportunity cost of the unfilled shares in the limit example must be added separately; omitting it and then calling the limit order cheaper would be wrong.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-022-chain-title fig-inv-022-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-022-chain-title">INV-022: three-stage chain</title>
    <desc id="fig-inv-022-chain-desc">Decision price: The price you intended to pay; Decompose slippage: Spread plus market impact; Limit-order risk: Opportunity cost when unfilled</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Decision price</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">The price you intended to pay</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Decompose slippage</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Spread plus market impact</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Limit-order risk</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Opportunity cost when unfilled</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-022 — Decision price → Decompose slippage → Limit-order risk. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

Whether 36 basis points is unusual depends on volatility, the spread and the order's share of volume; the cost compounds with turnover: the same cost once a month is about `4.3%` a year before compounding. A market order prioritizes execution, while a limit order locks in price but carries non-execution risk; the choice depends on the strategy's edge, urgency and liquidity. Smaller orders, slicing and avoiding the open, the close and major announcements are usually more controllable than one large order; slicing also adds exposure time and monitoring cost. Only when commissions and taxes are included does the 39 basis point implementation shortfall become a cost directly comparable with the strategy's return.

## Failure conditions

- recording the decision price too late and mistaking a market rally for slippage
- reversing the sign for buys and sells
- counting only filled quantity and ignoring unfilled opportunity cost
- ignoring commissions, taxes, transfer fees and financing costs
- substituting the closing price for the real decision price
- sizing from historical volume when liquidity has fallen
- mixing strategy alpha with execution cost
- reviewing single trades instead of monthly or annual totals

## Verification

Reconcile shares and cash against broker confirms; recompute against at least two benchmarks such as VWAP, TWAP and arrival price; test decision-price sensitivity of plus or minus 5 basis points; include partial fills and cancellations; report by strategy and by trader; check cash and position reconciliation.

## Reproduction

`average fill=Σ(price×quantity)/Σquantity`; `slippage=side×(average fill-decision price)×quantity`, with `+1` for a buy; `implementation shortfall on filled quantity=slippage+commission+taxes`; a complete implementation shortfall also includes the opportunity cost of unfilled quantity[3]; `cost in bp=cost/decision notional×10,000`. Example: `CNY 50.18`; `CNY 3,600`; `CNY 3,901`; `39` basis points.

## Figures in plain language

The three figures take apart the article's 20,000-share example: the 39bp cost stack, the limit order's trade-off between saved slippage and missed fills, and the cumulative drag of repeating the same per-trade cost.

<figure>
  <svg role="img" aria-labelledby="fig-cost-stack-title-en fig-cost-stack-desc-en" viewBox="0 0 440 240" width="100%">
    <title id="fig-cost-stack-title-en">The 39 basis-point cost stack</title>
    <desc id="fig-cost-stack-desc-en">With a decision price of 50.00, 12,000 shares fill at 50.10 and 8,000 at 50.30 for a 50.18 average. Total slippage of 3,600 yuan (36bp) is 1,000 of spread (10bp) plus 2,600 of impact (26bp); adding 301 of commission (3bp) gives 3,901, or 39bp.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">About 3,901 yuan of cost per 1 million of decision value</text>
    <text x="20" y="58" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Split by basis points (39bp total)</text>
    <rect x="60" y="70" width="84.6" height="26" fill="var(--accent)" opacity="0.8"/>
    <rect x="144.6" y="70" width="219.9" height="26" fill="var(--gold)" opacity="0.7"/>
    <rect x="364.5" y="70" width="25.4" height="26" fill="var(--muted)" opacity="0.55"/>
    <g font-family="inherit" font-size="9" fill="var(--text)" text-anchor="middle">
      <text x="102" y="87">Spread 10</text><text x="254" y="87">Impact 26</text><text x="377" y="87">Commission 3</text>
    </g>
    <text x="20" y="124" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Amounts: 1,000 spread + 2,600 impact + 301 commission</text>
    <text x="20" y="158" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Price path (yuan per share)</text>
    <g font-family="inherit" font-size="9" fill="var(--text)">
      <text x="40" y="186">Decision 50.00</text><text x="180" y="186">Average fill 50.18</text><text x="420" y="186" text-anchor="end">After costs ≈50.195</text>
      <line x1="40" y1="198" x2="400" y2="198" stroke="var(--border)" stroke-width="1.2"/>
      <circle cx="40" cy="198" r="4" fill="var(--muted)"/><circle cx="235" cy="198" r="4" fill="var(--accent)"/><circle cx="400" cy="198" r="4" fill="var(--gold)"/>
    </g>
    <text x="20" y="230" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: yuan and bp; 20,000 shares and 50.00 decision price are illustrative.</text>
  </svg>
  <figcaption>Figure 2: With 20,000 shares and a 50.00 decision price, 12,000 fill at 50.10 and 8,000 at 50.30, for a 50.18 average. Of the 36bp slippage, 10bp is spread and 26bp impact; adding 3bp commission gives 39bp, or 3,901 yuan. Unit: yuan, basis points; figures are illustrative.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-limit-tradeoff-title-en fig-limit-tradeoff-desc-en" viewBox="0 0 440 270" width="100%">
    <title id="fig-limit-tradeoff-title-en">Market order versus a 50.10 limit order</title>
    <desc id="fig-limit-tradeoff-desc-en">A market order fills all 20,000 shares at a 50.18 average, with 3,600 yuan of slippage. A 50.10 limit fills only 12,000, with 1,200 of slippage; the remaining 8,000 are unfilled at 50.60, an opportunity cost of 4,000, above the 1,440 slippage of filling all at 50.18.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The limit saves 2,400 of slippage but can cost 4,000 in missed fills</text>
    <rect x="20" y="48" width="190" height="82" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="115" y="70" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">Market order: full fill</text>
    <text x="115" y="92" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">20,000 shares at 50.18</text>
    <text x="115" y="112" font-size="10" text-anchor="middle" fill="var(--accent)" font-family="inherit">Slippage 3,600 (36bp)</text>
    <rect x="230" y="48" width="190" height="82" rx="7" fill="var(--surface)" stroke="var(--border)"/>
    <text x="325" y="70" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">Limit 50.10: partial fill</text>
    <text x="325" y="92" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">12,000 filled, 8,000 missed</text>
    <text x="325" y="112" font-size="10" text-anchor="middle" fill="var(--gold)" font-family="inherit">Opportunity cost 4,000</text>
    <g font-family="inherit" font-size="9" fill="var(--muted)">
      <text x="20" y="158" text-anchor="start">Filled part: 50.10 − 50.00 = 0.10 × 12,000 = 1,200 yuan</text>
      <text x="20" y="180" text-anchor="start">Missed part: 50.60 − 50.00 = 0.60 × 8,000 = 4,000 yuan</text>
      <text x="20" y="202" text-anchor="start">If the 8,000 filled at 50.18, slippage would be 0.18 × 8,000 = 1,440 yuan</text>
    </g>
    <text x="20" y="232" font-size="9" font-weight="600" fill="var(--text)" font-family="inherit" text-anchor="start">Bottom line: a limit order trades fill certainty for price certainty.</text>
    <text x="20" y="254" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: yuan, yuan per share; 50.00, 50.10, and 50.60 are illustrative.</text>
  </svg>
  <figcaption>Figure 3: A comparison of a market order and a 50.10 limit: the market order fills all 20,000 shares at a 50.18 average for 3,600 of slippage; the limit fills 12,000 with 1,200 of slippage and leaves 8,000 unfilled at 50.60, an opportunity cost of 4,000, above the 1,440 slippage of filling all at 50.18. Unit: yuan, yuan per share; figures are illustrative.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-repeat-drag-title-en fig-repeat-drag-desc-en" viewBox="0 0 440 230" width="100%">
    <title id="fig-repeat-drag-title-en">39bp per trade, repeated 1, 5, 10, and 20 times</title>
    <desc id="fig-repeat-drag-desc-en">A single implementation shortfall is 39bp. Repeating the same cost 1, 5, 10, and 20 times adds to 0.39%, 1.95%, 3.90%, and 7.80%. This is simple addition, not compounding, and does not mean trading that often every year; it shows the scale of repeated unit costs.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">0.39% per trade looks small; 20 repeats add to 7.80%</text>
    <line x1="60" y1="180" x2="400" y2="180" stroke="var(--border)" stroke-width="1.5"/>
    <g fill="var(--accent)" opacity="0.75">
      <rect x="80" y="164" width="50" height="16"/><rect x="160" y="130" width="50" height="50"/><rect x="240" y="80" width="50" height="100"/><rect x="320" y="20" width="50" height="160"/>
    </g>
    <g font-family="inherit" font-size="9.5" fill="var(--text)" text-anchor="middle">
      <text x="105" y="200">1 trade</text><text x="185" y="200">5 trades</text><text x="265" y="200">10 trades</text><text x="345" y="200">20 trades</text>
      <text x="105" y="156">0.39%</text><text x="185" y="122">1.95%</text><text x="265" y="72">3.90%</text><text x="345" y="14">7.80%</text>
    </g>
    <text x="20" y="224" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: % of decision value; simple addition, not compounding; 39bp comes from the 20,000-share example.</text>
  </svg>
  <figcaption>Figure 4: A single implementation shortfall is 39bp; repeating the same cost 1, 5, 10, and 20 times adds to 0.39%, 1.95%, 3.90%, and 7.80%. This is simple addition, not compounding, and does not mean trading that often every year; it shows the scale of repeated unit costs. Unit: % of decision value; figures are illustrative arithmetic.</figcaption>
</figure>

<!-- kp-supplement:start -->
## Knowledge-point review

### order types

**Definition**: Orders are buy or sell instructions, including market, limit, stop, stop-limit and algorithmic orders, differing in price certainty and fill probability.

**Mechanism**: Market orders prioritise execution but not price, limits control price but may not fill, stops become market orders on trigger, and algorithms slice large orders to cut impact.

**Example**: For example, an illiquid stock uses limit orders to avoid slippage, while an urgent hedge uses market orders to ensure execution.

**Boundary**: More complex orders are not better; stops can be triggered by wicks, limits can miss trends, and algorithms fail in extreme conditions.

### bid-ask spread

**Definition**: The bid-ask spread is the difference between the best bid and ask, an implicit cost of immediate execution.

**Mechanism**: It reflects liquidity, volatility, information and dealer inventory; small caps, crises and news widen it.

**Example**: For example, a 0.5 yuan spread means an immediate round-trip cost of about 0.5 yuan.

**Boundary**: The spread is not fixed; liquidity, volatility and order size change it, quoted spreads may differ from fills, and large orders face more impact.

### market impact

**Definition**: Market impact is the price change caused by a large trade, making fills deviate from the initial price.

**Mechanism**: Impact rises with order size, illiquidity, volatility and speed; slicing, algorithms and dark pools reduce it but add delay and exposure.

**Example**: For example, a large buy in a thin market pushes prices up, so the average cost exceeds the initial quote.

**Boundary**: Impact is not linear; nonlinearity, information leakage and crowding exceed estimates, and backtests ignoring impact overstate capacity.

### slippage

**Definition**: Slippage is the difference between the executed price and the expected or benchmark price, positive or negative.

**Mechanism**: It comes from spreads, impact, delay and volatility; speed, order type and depth determine size.

**Example**: For example, expecting to buy at 10 yuan but filling at 10.05 means 0.05 of slippage.

**Boundary**: Slippage is not only a trader issue; volatility, liquidity gaps and system delays cause it, and backtests should use real fills rather than closes.

### financing

**Definition**: Financing borrows to buy assets or maintain positions, including margin loans, repo and derivative funding.

**Mechanism**: Funding cost, haircuts, maturity and margin calls determine sustainability; higher rates and collateral discounts add pressure.

**Example**: For example, buying stocks on margin requires top-ups in a decline or forced liquidation.

**Boundary**: Financing is not free leverage; costs, runs and forced sales occur at the worst time, and short funding of long assets worsens mismatch.

### securities lending

**Definition**: Securities lending borrows stocks or bonds for shorting, settlement or hedging; lenders earn fees and bear recall and counterparty risk.

**Mechanism**: Borrow fee, availability, recall terms and substitutes determine shorting cost; squeezes make borrow scarce and expensive.

**Example**: For example, a short seller borrows shares to sell and must buy back if the lender recalls.

**Boundary**: Lending is not stable income; counterparty default, recalls and regulation cause losses, and shorts face unlimited loss and squeezes.

### execution discipline

**Definition**: Execution discipline selects timing, orders and size by predetermined rules, records fills and controls cost and information leakage.

**Mechanism**: It includes benchmarks, participation rates, time slicing, limits and review; execution should match thesis and liquidity.

**Example**: For example, a large order is worked as a share of volume to avoid one-shot impact, with implementation shortfall recorded.

**Boundary**: Execution is not mechanical; over-slicing adds delay and leakage, minimizing impact can miss opportunity, and algorithms need stress tests.
### Data and institutional check: trade execution

Before using "trade execution" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns slippage.

Third, the institutional boundary. bid-ask spread is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: trade execution

Learning "trade execution" should not stop at a definition. The real exercise is to separate it from "slippage": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "bid-ask spread" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of trade execution still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind slippage reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "trade execution" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "slippage" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: order types, bid-ask spread, market impact

| Check | Question | Failure signal |
| --- | --- | --- |
| order types | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| bid-ask spread | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| market impact | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (INV-M10)

This module registers 7 knowledge points: order types; bid-ask spread; market impact; slippage; financing; securities lending; execution discipline. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- order types (linked articles: INV-022, INV-027): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- bid-ask spread (linked articles: INV-022, INV-027): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- market impact (linked articles: INV-022, INV-027): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- slippage (linked articles: INV-022, INV-027): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- financing (linked articles: INV-022, INV-027): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- securities lending (linked articles: INV-022, INV-027): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- execution discipline (linked articles: INV-022, INV-027): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Opening/closing auctions: Liquidity, shocks, and execution options (INV-047), GameStop 2021: Order Flow, Short Interest and Settlement (INV-051), Execution Costs and Implementation Shortfall: Spreads, Market Impact and Timing (INV-072).
- Required prerequisite: Return, Risk and Cost Trade-offs (INV-002).
- Related reading: Position Sizing and Rebalancing (INV-019), Performance Evaluation and Attribution (INV-021), Indices and Investment Benchmarks (MKT-005).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. **Calculation.** What are the average fill and slippage?
2. **Split.** What are the spread and impact costs?
3. **Judgement.** Is a CNY 50.10 limit order always cheaper?
4. In 100 words, state the core metric in "Trade Execution and Slippage", including its denominator and unit.
5. Write "trade execution" and "slippage" as observable variables and name the time gap between them.
6. Find one rule change in "bid-ask spread" and explain how it changes sample coverage.
7. In "Trade Execution and Slippage": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Trade Execution and Slippage": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Trade Execution and Slippage": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Source check.** Return to source [1], Trade Execution, and locate one checkable fact about "trade execution" used in "Trade Execution and Slippage". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
11. **Three-sentence explanation.** Explain the central conclusion of "Trade Execution and Slippage" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
12. **Source check (advanced).** In "Trade Execution and Slippage", which claim does registered core source [1] ("Trade Execution") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Return, Risk and Cost Trade-offs (INV-002). Using the core concepts of "Trade Execution and Slippage", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** `CNY 50.18`; `CNY 3,600`, or `36` basis points.

**2.** Spread `CNY 1,000` (`10` basis points), impact `CNY 2,600` (`26` basis points).

**3.** No; the unfilled `8,000` shares cost `CNY 4,000` in opportunity cost when the price reaches CNY 50.60, while the same `8,000` shares filled at the original average would have incurred only `CNY 1,440` of slippage.

**12.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Trade Execution" (https://www.sec.gov/investor/pubs/tradexec.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Return, Risk and Cost Trade-offs (INV-002). In light of the article's core idea: Example: For example, an illiquid stock uses limit orders to avoid slippage, while an urgent hedge uses market orders to ensure execution. Also state the boundary or counterexample: Example: For example, an illiquid stock uses limit orders to avoid slippage, while an urgent hedge uses market orders to ensure execution. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-022-01"></div>

<div data-photo="PH-INV-022-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | The page states that quotes apply to specific share amounts, prices can change quickly and no rule requires a trade to execute within a set time; market orders may receive price improvement and brokers must disclose order-routing practices. |
| [2] U.S. Securities and Exchange Commission | The page explains that a limit order sets a specific price, limits the price paid or received but does not guarantee execution, and fills only if the market reaches the limit. |
| [3] The Journal of Portfolio Management | The paper introduces the implementation shortfall as the return gap between a paper portfolio and the real portfolio, including the opportunity cost of unexecuted quantity; this article uses it only to define the concept boundary and does not reproduce the text. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Expenditure on tertiary education (% of government expenditure on education)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, FSD to Djibouti (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Belgium (VLIR USO) to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, UNICEF to Georgia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, AfDB to Guinea (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission. “Trade Execution.” <https://www.sec.gov/investor/pubs/tradexec.htm> (accessed 2026-10-30)
2. U.S. Securities and Exchange Commission. “Limit Orders.” <https://www.sec.gov/answers/limit.htm> (accessed 2026-10-30)
3. Perold, André F. “The Implementation Shortfall: Paper vs. Reality.” *The Journal of Portfolio Management* 14(3), 1988, pp. 4–9. <https://doi.org/10.3905/jpm.1988.409150> (accessed 2026-11-23)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *Expenditure on tertiary education (% of government expenditure on education) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SE.XPD.TERT.ZS> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, FSD to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_DJI.TOTA.AID.FSD> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, Belgium (VLIR USO) to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_ETH.TOTA.AID.BEL> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, UNICEF to Georgia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_GEO.TOTA.AID.UNICEF> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, AfDB to Guinea (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_GIN.TOTA.AID.ADPP.AFDB> (accessed 2026-12-19)
