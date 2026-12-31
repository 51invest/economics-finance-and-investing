---
lang: en
title: "Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP"
slug: transaction-cost-analysis-impact-slippage-vwap-twap
summary: "Trading cost is not just a commission; it is the gap between the decision price and execution price, made of delay, spread, impact and opportunity cost."
---

## Definition

**Implementation shortfall** is the difference between the paper portfolio return at decision time and the actual portfolio return; Perold separates it into explicit commissions, the gap between execution and decision price, and the opportunity cost of unfilled quantity [3]. **Slippage** is an adverse move from a benchmark price; **market impact** is the price concession caused by the order consuming liquidity. **VWAP** is a volume-weighted average price and **TWAP** a time-sliced average; both are execution benchmarks, not investment decision benchmarks.

## Intuition

Transaction cost is like buying an airline ticket: beyond the fare there are seat selection, baggage, change fees and airport transport. An order has a decision price, arrival price, execution price and close, and each step can leak return. VWAP is the volume-weighted average market price; TWAP is the time-weighted average. They are two benchmark fares. Evaluating a large order against VWAP asks 'did I buy better than the market average?'; evaluating against arrival asks 'how much did I pay from decision to execution?' Different benchmarks can produce opposite conclusions.

## Mechanism

Larger orders, thinner liquidity and greater urgency increase impact. The spread is the cost of immediate execution; delay is exposure to price drift while waiting; opportunity cost is the move missed when a limit order does not fill. VWAP compares executions with market volume and is useful for 'did we track the market', but a large order is part of that volume and can become self-referential; TWAP controls time but ignores volume distribution. POV slices by participation rate, limiting impact but risking incomplete execution when liquidity disappears. Benchmark choice changes the definition of cost, so the objective must come first [1][2].

## Worked example

Suppose the decision price is CNY 50.00, the order is 100,000 shares, arrival price is CNY 50.20, average execution is CNY 50.50, the close is CNY 51.00, and commissions and taxes total CNY 2,000. Paper cost is CNY 5.00 million and actual cost is CNY 5.05 million, a shortfall of CNY 50,000. Delay cost is (50.20 − 50.00) × 100,000 = CNY 20,000; impact cost is (50.50 − 50.20) × 100,000 = CNY 30,000; explicit fees are CNY 2,000; total CNY 52,000. If only 80,000 shares fill, the 20,000-share opportunity cost at the close is (51.00 − 50.00) × 20,000 = CNY 20,000. Shortfall is often in basis points: 52,000 / 5,000,000 ≈ 104 bp. These are teaching assumptions.

## Second worked example: decomposing implementation shortfall

Suppose you decide to buy 10,000 shares at a decision price of CNY 100.00. At arrival the market is CNY 100.20, the period VWAP is CNY 100.50 and your average execution is CNY 100.80. Implementation shortfall = (100.80 − 100.00) × 10,000 = CNY 8,000, or 80 basis points of the decision value. Delay cost = (100.20 − 100.00) × 10,000 = CNY 2,000; impact versus arrival = (100.80 − 100.20) × 10,000 = CNY 6,000; gap versus VWAP = (100.80 − 100.50) × 10,000 = CNY 3,000. Against VWAP the cost is 30bp; against the decision price it is 80bp. Both are correct but answer different questions. These are teaching assumptions and exclude commissions, tax and opportunity cost.

## Boundary and common mistakes

First, a low VWAP does not prove good execution: if the order itself lifts volume, VWAP is influenced by the trade. Second, TWAP ignores intraday liquidity and can increase impact at the open or close. Third, low commissions do not mean low total cost; impact and opportunity cost can dominate. Fourth, short-term drawdown and trading cost must be separated; not every market fall is slippage. Fifth, set the benchmark and urgency ex ante, or the ex-post analysis can choose a convenient ruler.

## Failure modes

The first failure is the wrong benchmark: using VWAP for an urgent build-up understates delay cost; using the decision price for a passive allocation turns a market-wide rally into an execution loss. The second is too small a sample: one day or one order is noisy, and a single 10,000-share order cannot establish annual skill. The third is gaming the benchmark: a trader can push executions toward the close to flatter VWAP while raising real impact and opportunity cost. The fourth is ignoring opportunity cost: an unfilled order shows no price loss but may miss the whole move, and that cost is not in the average execution price. The fifth is looking only at explicit commissions, not bid-ask spreads, market impact, taxes and borrow cost.

## Three checks

First, what is the benchmark: decision price, arrival, VWAP or close, and what question does each answer? Second, how is cost decomposed: delay, impact, opportunity and explicit fees, and how much does each contribute? Third, is the sample sufficient and adjusted for style and market conditions? These three determine whether you are seeing execution skill or a gift from the market.

## Adjacent concepts and a counterexample

VWAP, TWAP and implementation shortfall are easily mixed. VWAP is volume-weighted and suits orders that participate by volume; TWAP is time-weighted and suits uniform execution; implementation shortfall starts at the decision price and captures the whole loss from decision to execution. The benchmarks differ and are not directly comparable. A counterexample is 'a good VWAP means good execution': a trader can concentrate orders in high-volume periods to track VWAP while delay and opportunity cost rise; if the order is not fully filled, VWAP only measures the filled part and hides the unfilled opportunity cost. Another is 'low commission means low cost': commission is only the explicit fee; spread, impact, tax and borrow cost can be larger. Compare executions with one benchmark, decomposed cost and out-of-sample tests.

## Scope and limits

This transaction-cost framework applies to orders with an identifiable decision price, recorded fills and estimable market impact. If the order is split across accounts, the decision price is unrecorded, or fills occur in a liquidity break, VWAP/TWAP and implementation shortfall are distorted. It does not apply to treating commission as the whole cost, nor to judging a trader by one execution. Align benchmark and cost definitions, then compare by order size, volatility and depth; small-order conclusions do not extrapolate to large orders.

Finally, if one order spans several days or includes dark-pool fills, the link between decision price and fills weakens; separate overnight drift as delay cost and compare across volatility regimes, since a one-day sample cannot support a long-run execution policy.

If only broker confirmations are available without exchange timestamps, delay cost is a lower bound; cross-market execution must align time zones and FX, and fills from different liquidity periods should not be averaged directly, or sample structure magnifies a single-order conclusion.

Also keep reproducible intermediate records and scripts.

## Related

- Continue with: Execution Algorithms, Market Impact and Transaction Cost Analysis (INV-085).
- INV-022 Trade Execution and Slippage: adjacent main article; read it before this supplement.
- INV-019 Position Sizing and Rebalancing: adjacent main article; read it before this supplement.
- INV-021 Performance Evaluation and Attribution: adjacent main article; read it before this supplement.
- MKT-005 Indices and Investment Benchmarks: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses U.S. Securities and Exchange Commission, U.S. Securities and Exchange Commission, The Journal of Portfolio Management to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

## Research problem

Transaction-cost analysis does not ask “was the fill price good?” but “how much more did execution cost relative to a reproducible benchmark?” The benchmark can be arrival price, VWAP, TWAP or close; different benchmarks are not directly comparable.

## Inputs

Order arrival time, side, quantity, fills, book snapshots, benchmark prices, commissions, taxes, borrow fees and opportunity cost. Without book or fill data, only an approximation is possible, not a full implementation shortfall.

## Assumptions

Order side, benchmark timing and fee conventions are consistent; later prices are not treated as information available at execution; unfilled quantity is not treated as zero cost. A benchmark containing future information systematically biases the result.

## Steps

Fix the benchmark and fee convention, decompose the total difference into delay, impact, timing and fees, group by order, size, volatility and liquidity, and recompute with the same convention.

## Interpreting results

Express cost in basis points or per-share cost, alongside absolute amount and share of ADV. Low cost is not automatically good execution: slowing down to reduce impact can raise opportunity cost.

## Failure conditions

Too few samples, irreproducible benchmark, mixed order sides, ignored unfilled quantity, commission-only cost, or comparing different dates all invalidate the conclusion.

## Reproduction and verification

Keep order timestamps, fill data, benchmark script and fee table; rerun on another sample and check whether ranking and grouping conclusions hold.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Trading cost is</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">not just a…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Trading cost is</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not just a</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">commission; it</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is the gap</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">between the…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Implementation…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Implementation</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">shortfall is</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the distinction</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">between the…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose the risk</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">price is CNY…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose the</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risk price is</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CNY 50.00, the</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">order is 100,000</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> shares, arrival…</text>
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
  <figcaption>Figure 1: Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a low VWAP does not</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prove good execution: if</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the order itself lifts</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volume, VWAP is influenced…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a low VWAP does not</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prove good execution: if</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the order itself lifts</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volume, VWAP is influenced…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Trading cost is not</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">just a commission…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a low VWAP</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">does not prove good…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a low VWAP does not</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prove good execution: if the…</text>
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
  <figcaption>Figure 3: Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-027-transaction-cost-analysis-impact-slippage-vwap-twap-example-title fig-027-transaction-cost-analysis-impact-slippage-vwap-twap-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-027-transaction-cost-analysis-impact-slippage-vwap-twap-example-title">Three-row worked example: Implementation shortfall: delay, impact and total cost</title>
    <desc id="fig-027-transaction-cost-analysis-impact-slippage-vwap-twap-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Delay cost</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">2,000 CNY</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">(100.20 − 100.00) × 10k shares</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Impact cost</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">6,000 CNY</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">(100.80 − 100.20) × 10k shares</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Implementation shortfall</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">8,000 CNY</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">80 basis points in total</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：Trading cost is not one number; split delay and impact。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: what does a VWAP benchmark measure, and what does it hide?
2. **Calculation:** Calculation: decision price 50, average execution 50.4, 100,000 shares bought. What is the price-difference cost alone?
3. **Boundary:** Boundary: why should unfilled limit-order quantity count in implementation shortfall?
4. In 100 words, state the core metric in "Transaction Cost Analysis: Impacts, Slippages &amp; VWAP/TWAP", including its denominator and unit.
5. Write "Implementation shortfall" and "Impact and slippage" as observable variables and name the time gap between them.
6. Find one rule change in "Blind spots of VWAP/TWAP" and explain how it changes sample coverage.
7. In "Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "Implementation shortfall" from "Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Source comparison.** Compare source [1], Trade Execution, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
12. **Source check (advanced).** In "Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP", which claim does registered core source [1] ("Trade Execution") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: INV-022 Trade Execution and Slippage: adjacent main article; read it before this supplement. Using the core concepts of "Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** It measures deviation from the volume-weighted market average; it hides opportunity cost, delay and the order's own effect on VWAP.

**2.** (50.4 − 50) × 100,000 = CNY 40,000.

**3.** The unfilled part never establishes the intended position and misses later price moves, which is opportunity cost; looking only at fills understates total cost.

**12.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Trade Execution" (https://www.sec.gov/investor/pubs/tradexec.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: INV-022 Trade Execution and Slippage: adjacent main article; read it before this supplement. In light of the article's core idea: Implementation shortfall is the difference between the paper portfolio return at decision time and the actual portfolio return; Perold separates it into explicit commissions, the gap betwee… Also state the boundary or counterexample: Implementation shortfall is the difference between the paper portfolio return at decision time and the actual portfolio return; Perold separates it into explicit commissions, the gap betwee… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-027-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] U.S. Securities and Exchange Commission | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] The Journal of Portfolio Management | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Transaction Cost Analysis: Impact, Slippage and VWAP/TWAP"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, CEIB to Albania (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Switzerland to Burkina Faso (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, AFD and French Embassy to Cameroun (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, AFD to Djibouti (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

<div data-photo="PH-INV-027-02"></div>

## Sources

1. U.S. Securities and Exchange Commission. *Trade Execution*. U.S. Securities and Exchange Commission. U.S. public information; copying and further distribution allowed. <https://www.sec.gov/investor/pubs/tradexec.htm> (accessed 2026-10-30)
2. U.S. Securities and Exchange Commission. *Limit Orders*. U.S. Securities and Exchange Commission. U.S. public information; copying and further distribution allowed. <https://www.sec.gov/answers/limit.htm> (accessed 2026-10-30)
3. André F. Perold. *The Implementation Shortfall: Paper vs. Reality*. The Journal of Portfolio Management. Copyrighted journal article; cite and link only, no reproduction. <https://doi.org/10.3905/jpm.1988.409150> (accessed 2026-11-23)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to total education, CEIB to Albania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_ALB.TOTA.AID.CEIB> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, Switzerland to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_BFA.TOTA.AID.CHE> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, AFD and French Embassy to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_CMR.TOTA.AID.FR> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, AFD to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_DJI.TOTA.AID.AFD> (accessed 2026-12-19)
